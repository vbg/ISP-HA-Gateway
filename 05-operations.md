# Dual-ISP HA Gateway — Operations Document

**For day-to-day operations, monitoring, alerting, and ISP link reporting.**

---

## 1. Logging Architecture

### 1.1 Log Flow

```
  Server 1 / Server 2
  ┌───────────────────────────────────────────────┐
  │ Services                    Structured JSON    │
  │  freeradius  ──── rsyslog ──────────────────► Syslog Server (UDP 514)
  │  keepalived  ────    │   ──── filebeat ──────► OpenSearch :9200
  │  conntrackd  ────    │          │              (index: gateway-logs-*)
  │  hostapd     ────    │          │
  │  isp-monitor ────    ▼          ▼
  │  389ds            /var/log/   /var/log/
  │  OVS QoS         syslog      *-structured.log
  └───────────────────────────────────────────────┘
         │
         ▼ node-exporter + ovs-metrics-exporter
  Prometheus Pushgateway :9091
         │
         ▼
  Grafana Dashboards
```

### 1.2 Log Index Structure (OpenSearch)

| Index Pattern | Content | Retention |
|---|---|---|
| `gateway-logs-radius-YYYY.MM.DD` | FreeRADIUS auth/acct, session start/stop | 90 days |
| `gateway-logs-auth-YYYY.MM.DD` | SSH, PAM, system auth | 90 days |
| `gateway-logs-kernel-YYYY.MM.DD` | Kernel, conntrack, VRRP events | 30 days |
| `gateway-logs-isp_monitor-YYYY.MM.DD` | ISP up/down events, route changes | 365 days |
| `gateway-logs-vrrp-YYYY.MM.DD` | VRRP state changes, VIP migrations | 365 days |

### 1.3 Creating OpenSearch Index Templates

```bash
# Run once on the monitoring server

# RADIUS session index template
curl -s -X PUT "http://localhost:9200/_index_template/gateway-radius" \
  -H 'Content-Type: application/json' -d '{
  "index_patterns": ["gateway-logs-radius-*"],
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 0,
      "index.lifecycle.name": "90-day-policy"
    },
    "mappings": {
      "properties": {
        "timestamp":         { "type": "date" },
        "host":              { "type": "keyword" },
        "server":            { "type": "keyword" },
        "User-Name":         { "type": "keyword" },
        "Class":             { "type": "keyword" },
        "Framed-IP-Address": { "type": "ip" },
        "NAS-IP-Address":    { "type": "ip" },
        "Acct-Session-Id":   { "type": "keyword" },
        "Acct-Input-Octets": { "type": "long" },
        "Acct-Output-Octets":{ "type": "long" },
        "Acct-Session-Time": { "type": "long" },
        "event_type":        { "type": "keyword" },
        "vlan":              { "type": "integer" }
      }
    }
  }
}'

# ISP monitor index template (for link downtime and speed tracking)
curl -s -X PUT "http://localhost:9200/_index_template/gateway-isp" \
  -H 'Content-Type: application/json' -d '{
  "index_patterns": ["gateway-logs-isp_monitor-*"],
  "template": {
    "settings": { "number_of_shards": 1, "number_of_replicas": 0 },
    "mappings": {
      "properties": {
        "timestamp": { "type": "date" },
        "isp_id":    { "type": "keyword" },
        "iface":     { "type": "keyword" },
        "event":     { "type": "keyword" },
        "rx_bps":    { "type": "long" },
        "tx_bps":    { "type": "long" },
        "server":    { "type": "keyword" }
      }
    }
  }
}'
```

---

## 2. Prometheus Metrics

### 2.1 Key Metrics

| Metric | Type | Labels | Description |
|---|---|---|---|
| `ovs_vlan_tx_bytes_total` | counter | vlan, group, server | Bytes transmitted per VLAN |
| `ovs_vlan_tx_packets_total` | counter | vlan, group, server | Packets per VLAN |
| `radius_active_sessions_total` | gauge | server | Total active RADIUS sessions |
| `radius_active_sessions_by_group` | gauge | group, server | Sessions per user group |
| `isp_link_up` | gauge | isp, iface, server | 1=up, 0=down |
| `isp_rx_bytes_total` | counter | isp, iface, server | ISP received bytes |
| `isp_tx_bytes_total` | counter | isp, iface, server | ISP transmitted bytes |
| `node_network_receive_bytes_total` | counter | device | Linux NIC counters |
| `node_network_transmit_bytes_total` | counter | device | Linux NIC counters |

### 2.2 Prometheus Scrape Config

Add to `prometheus.yml` on your monitoring server:

```yaml
scrape_configs:
  - job_name: 'gateway-pushgateway'
    honor_labels: true
    static_configs:
      - targets: ['<pushgw>:9091']

  - job_name: 'gateway-node'
    static_configs:
      - targets:
          - '10.0.0.1:9100'   # server1 node-exporter
          - '10.0.0.2:9100'   # server2 node-exporter

alerting:
  alertmanagers:
    - static_configs:
        - targets: ['<alertmanager>:9093']

rule_files:
  - /etc/prometheus/rules/gateway-alerts.yml
```

### 2.3 Alerting Rules

Save as `/etc/prometheus/rules/gateway-alerts.yml`:

```yaml
groups:
  - name: gateway-ha
    rules:

      - alert: ISPLinkDown
        expr: isp_link_up == 0
        for: 30s
        labels:
          severity: warning
        annotations:
          summary: "ISP {{ $labels.isp }} down on {{ $labels.server }}"
          description: "Interface {{ $labels.iface }} has been down for 30+ seconds"

      - alert: AllISPsDown
        expr: sum by (server) (isp_link_up) == 0
        for: 10s
        labels:
          severity: critical
        annotations:
          summary: "ALL ISPs down on {{ $labels.server }}"
          description: "Complete internet outage — all 5 ISP links are down"

      - alert: VRRPFailover
        expr: changes(vrrp_state[5m]) > 0
        labels:
          severity: warning
        annotations:
          summary: "VRRP state changed on {{ $labels.server }}"
          description: "VIP may have moved — check keepalived"

      - alert: RADIUSAuthFailureSpike
        expr: >
          rate(radius_auth_failures_total[5m]) /
          rate(radius_auth_attempts_total[5m]) > 0.1
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "High RADIUS auth failure rate on {{ $labels.server }}"
          description: "More than 10% of auth attempts are failing"

      - alert: LDAPReplicationLag
        expr: ldap_replication_lag_seconds > 120
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "LDAP replication lagging on {{ $labels.server }}"
          description: "Replication lag is {{ $value }}s — check 389ds"

      - alert: ManagementBandwidthSaturation
        expr: >
          rate(ovs_vlan_tx_bytes_total{group="management"}[2m]) * 8
          > 95000000
        for: 3m
        labels:
          severity: warning
        annotations:
          summary: "Management VLAN near saturation"
          description: "Management VLAN using {{ $value | humanize }}bps of 100Mbps ceiling"

      - alert: ServerDown
        expr: up{job="gateway-node"} == 0
        for: 15s
        labels:
          severity: critical
        annotations:
          summary: "Gateway server {{ $labels.instance }} unreachable"
          description: "node-exporter not responding — server may be down"
```

### 2.4 Alertmanager Config

```yaml
# /etc/alertmanager/alertmanager.yml
global:
  resolve_timeout: 5m

route:
  group_by: ['alertname', 'server']
  group_wait: 30s
  group_interval: 5m
  repeat_interval: 4h
  receiver: 'ops-email'
  routes:
    - match:
        severity: critical
      receiver: 'ops-pagerduty'
      continue: true
    - match:
        severity: warning
      receiver: 'ops-email'

receivers:
  - name: 'ops-email'
    email_configs:
      - to: 'ops-team@example.com'
        from: 'alerts@example.com'
        smarthost: 'smtp.example.com:587'
        auth_username: 'alerts@example.com'
        auth_password: '<smtp-password>'

  - name: 'ops-pagerduty'
    pagerduty_configs:
      - routing_key: '<pagerduty-key>'
        description: '{{ range .Alerts }}{{ .Annotations.summary }}{{ end }}'
```

---

## 3. Grafana Dashboards

Import these dashboard JSON configs via Grafana UI → Dashboards → Import.

### 3.1 Dashboard 1: Connected Users & Bandwidth

**Purpose:** Real-time view of who is on the network, their group, bandwidth, and data transferred.

```json
{
  "title": "Gateway — Connected Users & Bandwidth",
  "uid": "gw-users-bw",
  "panels": [
    {
      "title": "Active Sessions by Group",
      "type": "stat",
      "gridPos": { "x": 0, "y": 0, "w": 8, "h": 4 },
      "targets": [
        {
          "expr": "sum by (group) (radius_active_sessions_by_group)",
          "legendFormat": "{{ group }}"
        }
      ],
      "options": {
        "colorMode": "background",
        "graphMode": "none"
      }
    },
    {
      "title": "Total Active Sessions",
      "type": "stat",
      "gridPos": { "x": 8, "y": 0, "w": 4, "h": 4 },
      "targets": [
        {
          "expr": "sum(radius_active_sessions_total)",
          "legendFormat": "Total"
        }
      ]
    },
    {
      "title": "Bandwidth per VLAN Group (bits/s)",
      "type": "timeseries",
      "gridPos": { "x": 0, "y": 4, "w": 24, "h": 8 },
      "targets": [
        {
          "expr": "rate(ovs_vlan_tx_bytes_total{group='management'}[1m]) * 8",
          "legendFormat": "Management (VLAN 10)"
        },
        {
          "expr": "rate(ovs_vlan_tx_bytes_total{group='staff'}[1m]) * 8",
          "legendFormat": "Staff (VLAN 20)"
        },
        {
          "expr": "rate(ovs_vlan_tx_bytes_total{group='guest'}[1m]) * 8",
          "legendFormat": "Guest/IoT (VLAN 30)"
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "bps",
          "thresholds": {
            "steps": [
              { "value": 0, "color": "green" },
              { "value": 80000000, "color": "orange" },
              { "value": 95000000, "color": "red" }
            ]
          }
        }
      }
    },
    {
      "title": "Total Data Transfer by Group (last 24h)",
      "type": "bargauge",
      "gridPos": { "x": 0, "y": 12, "w": 12, "h": 6 },
      "targets": [
        {
          "expr": "increase(ovs_vlan_tx_bytes_total[24h])",
          "legendFormat": "{{ group }}"
        }
      ],
      "fieldConfig": { "defaults": { "unit": "bytes" } }
    },
    {
      "title": "Bandwidth Gauge — Management VLAN",
      "type": "gauge",
      "gridPos": { "x": 12, "y": 12, "w": 6, "h": 6 },
      "targets": [
        {
          "expr": "rate(ovs_vlan_tx_bytes_total{group='management'}[1m]) * 8",
          "legendFormat": "Management bps"
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "bps",
          "min": 0,
          "max": 100000000,
          "thresholds": {
            "steps": [
              { "value": 0, "color": "green" },
              { "value": 50000000, "color": "yellow" },
              { "value": 90000000, "color": "red" }
            ]
          }
        }
      }
    },
    {
      "title": "User Login/Logout Timeline",
      "type": "logs",
      "gridPos": { "x": 0, "y": 18, "w": 24, "h": 8 },
      "datasource": { "type": "elasticsearch", "uid": "opensearch-ds" },
      "targets": [
        {
          "query": "log_type:radius AND (event_type:login OR event_type:logout)",
          "timeField": "timestamp",
          "metrics": [{ "type": "logs" }]
        }
      ],
      "options": {
        "displayTime": true,
        "showLabels": true,
        "showCommonLabels": false,
        "wrapLogMessage": false
      }
    }
  ]
}
```

### 3.2 Dashboard 2: ISP Link Health & Speed Report

**Purpose:** ISP link uptime, speed trends, percentile report with date-range picker.

```json
{
  "title": "Gateway — ISP Link Report",
  "uid": "gw-isp-report",
  "panels": [
    {
      "title": "ISP Link Status",
      "type": "stat",
      "gridPos": { "x": 0, "y": 0, "w": 24, "h": 4 },
      "targets": [
        {
          "expr": "isp_link_up",
          "legendFormat": "ISP {{ isp }} ({{ iface }})"
        }
      ],
      "options": {
        "colorMode": "background",
        "graphMode": "none",
        "textMode": "value_and_name"
      },
      "fieldConfig": {
        "defaults": {
          "mappings": [
            { "type": "value", "options": { "0": { "text": "DOWN", "color": "red" }, "1": { "text": "UP", "color": "green" } } }
          ]
        }
      }
    },
    {
      "title": "ISP Receive Throughput (bits/s)",
      "type": "timeseries",
      "gridPos": { "x": 0, "y": 4, "w": 12, "h": 8 },
      "targets": [
        {
          "expr": "rate(isp_rx_bytes_total[5m]) * 8",
          "legendFormat": "ISP {{ isp }} RX"
        }
      ],
      "fieldConfig": { "defaults": { "unit": "bps" } }
    },
    {
      "title": "ISP Transmit Throughput (bits/s)",
      "type": "timeseries",
      "gridPos": { "x": 12, "y": 4, "w": 12, "h": 8 },
      "targets": [
        {
          "expr": "rate(isp_tx_bytes_total[5m]) * 8",
          "legendFormat": "ISP {{ isp }} TX"
        }
      ],
      "fieldConfig": { "defaults": { "unit": "bps" } }
    },
    {
      "title": "ISP Speed Percentile Report (select date range above)",
      "type": "table",
      "gridPos": { "x": 0, "y": 12, "w": 24, "h": 10 },
      "options": { "footer": { "show": true, "reducer": ["mean"] } },
      "targets": [
        {
          "expr": "avg_over_time(rate(isp_rx_bytes_total[5m])[${__range}:5m]) * 8",
          "legendFormat": "ISP {{ isp }} — Avg RX",
          "instant": true
        },
        {
          "expr": "quantile_over_time(0.90, rate(isp_rx_bytes_total[5m])[${__range}:5m]) * 8",
          "legendFormat": "ISP {{ isp }} — P90 RX",
          "instant": true
        },
        {
          "expr": "quantile_over_time(0.95, rate(isp_rx_bytes_total[5m])[${__range}:5m]) * 8",
          "legendFormat": "ISP {{ isp }} — P95 RX",
          "instant": true
        },
        {
          "expr": "quantile_over_time(0.99, rate(isp_rx_bytes_total[5m])[${__range}:5m]) * 8",
          "legendFormat": "ISP {{ isp }} — P99 RX",
          "instant": true
        }
      ],
      "fieldConfig": {
        "defaults": { "unit": "bps" },
        "overrides": [
          {
            "matcher": { "id": "byName", "options": "ISP 1 — P99 RX" },
            "properties": [{ "id": "custom.displayMode", "value": "color-background" }]
          }
        ]
      },
      "transformations": [
        { "id": "merge", "options": {} },
        {
          "id": "organize",
          "options": {
            "renameByName": {
              "Value #A": "Avg (bps)",
              "Value #B": "P90 (bps)",
              "Value #C": "P95 (bps)",
              "Value #D": "P99 (bps)"
            }
          }
        }
      ]
    },
    {
      "title": "ISP Link Downtime Events",
      "type": "logs",
      "gridPos": { "x": 0, "y": 22, "w": 24, "h": 6 },
      "datasource": { "type": "elasticsearch", "uid": "opensearch-ds" },
      "targets": [
        {
          "query": "log_type:isp_monitor AND event:(link_down OR link_up)",
          "timeField": "timestamp",
          "metrics": [{ "type": "logs" }]
        }
      ]
    },
    {
      "title": "ISP Downtime Summary (selected range)",
      "type": "table",
      "gridPos": { "x": 0, "y": 28, "w": 24, "h": 6 },
      "datasource": { "type": "elasticsearch", "uid": "opensearch-ds" },
      "targets": [
        {
          "query": "log_type:isp_monitor AND event:link_down",
          "timeField": "timestamp",
          "metrics": [{ "type": "count", "id": "1" }],
          "bucketAggs": [
            {
              "type": "terms",
              "field": "isp_id",
              "settings": { "size": "10", "order": "asc" },
              "id": "2"
            }
          ]
        }
      ]
    }
  ],
  "templating": {
    "list": [
      {
        "name": "isp",
        "type": "query",
        "label": "ISP",
        "query": "label_values(isp_link_up, isp)",
        "multi": true,
        "includeAll": true
      },
      {
        "name": "server",
        "type": "query",
        "label": "Server",
        "query": "label_values(isp_link_up, server)",
        "multi": true,
        "includeAll": true
      }
    ]
  }
}
```

### 3.3 Dashboard 3: HA & System Health

```json
{
  "title": "Gateway — HA & System Health",
  "uid": "gw-ha-health",
  "panels": [
    {
      "title": "VRRP Master Status",
      "type": "stat",
      "gridPos": { "x": 0, "y": 0, "w": 8, "h": 4 },
      "targets": [
        {
          "expr": "keepalived_vrrp_state",
          "legendFormat": "{{ instance }}"
        }
      ],
      "fieldConfig": {
        "defaults": {
          "mappings": [
            { "type": "value", "options": {
                "2": { "text": "MASTER", "color": "green" },
                "1": { "text": "BACKUP", "color": "blue" },
                "0": { "text": "FAULT",  "color": "red" }
            }}
          ]
        }
      }
    },
    {
      "title": "conntrack Sessions",
      "type": "timeseries",
      "gridPos": { "x": 8, "y": 0, "w": 16, "h": 4 },
      "targets": [
        {
          "expr": "node_nf_conntrack_entries",
          "legendFormat": "{{ instance }}"
        }
      ]
    },
    {
      "title": "Server CPU Usage",
      "type": "timeseries",
      "gridPos": { "x": 0, "y": 4, "w": 12, "h": 6 },
      "targets": [
        {
          "expr": "100 - (avg by (instance) (rate(node_cpu_seconds_total{mode='idle'}[2m])) * 100)",
          "legendFormat": "{{ instance }}"
        }
      ],
      "fieldConfig": { "defaults": { "unit": "percent", "max": 100 } }
    },
    {
      "title": "Server Memory Usage",
      "type": "timeseries",
      "gridPos": { "x": 12, "y": 4, "w": 12, "h": 6 },
      "targets": [
        {
          "expr": "(1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) * 100",
          "legendFormat": "{{ instance }}"
        }
      ],
      "fieldConfig": { "defaults": { "unit": "percent", "max": 100 } }
    },
    {
      "title": "LDAP Replication Lag (seconds)",
      "type": "timeseries",
      "gridPos": { "x": 0, "y": 10, "w": 12, "h": 6 },
      "targets": [
        {
          "expr": "ldap_replication_lag_seconds",
          "legendFormat": "{{ instance }}"
        }
      ],
      "fieldConfig": {
        "defaults": {
          "unit": "s",
          "thresholds": {
            "steps": [
              { "value": 0,   "color": "green" },
              { "value": 60,  "color": "yellow" },
              { "value": 120, "color": "red" }
            ]
          }
        }
      }
    }
  ]
}
```

---

## 4. OpenSearch Dashboards (Kibana-compatible)

### 4.1 User Session Search Queries

**Find all sessions for a specific user:**
```json
GET gateway-logs-radius-*/_search
{
  "query": {
    "bool": {
      "must": [
        { "term": { "User-Name": "admin1" } }
      ],
      "filter": {
        "range": {
          "timestamp": {
            "gte": "now-7d",
            "lte": "now"
          }
        }
      }
    }
  },
  "sort": [{ "timestamp": "desc" }],
  "size": 50,
  "_source": ["timestamp", "User-Name", "Class", "Framed-IP-Address",
              "Acct-Session-Time", "Acct-Input-Octets", "Acct-Output-Octets",
              "event_type", "NAS-IP-Address"]
}
```

**ISP downtime report between two dates:**
```json
GET gateway-logs-isp_monitor-*/_search
{
  "query": {
    "bool": {
      "must": [{ "term": { "event": "link_down" } }],
      "filter": {
        "range": {
          "timestamp": {
            "gte": "2025-01-01T00:00:00",
            "lte": "2025-12-31T23:59:59"
          }
        }
      }
    }
  },
  "aggs": {
    "by_isp": {
      "terms": { "field": "isp_id", "size": 10 },
      "aggs": {
        "downtime_events": { "value_count": { "field": "isp_id" } }
      }
    }
  }
}
```

**Active users right now (accounting start, no stop):**
```json
GET gateway-logs-radius-*/_search
{
  "query": {
    "bool": {
      "must": [{ "term": { "event_type": "login" } }],
      "must_not": [
        {
          "has_child": {
            "type": "_doc",
            "query": { "term": { "event_type": "logout" } }
          }
        }
      ],
      "filter": { "range": { "timestamp": { "gte": "now-24h" } } }
    }
  }
}
```

---

## 5. ISP Link Speed Report

### 5.1 Prometheus Query for Percentile Report

Use these PromQL queries in Grafana with a custom date range variable `$start` and `$end`:

```promql
# Average RX speed per ISP over selected period
avg_over_time(
  rate(isp_rx_bytes_total[5m])
  [$__range:5m]
) * 8

# P90 RX speed
quantile_over_time(0.90,
  rate(isp_rx_bytes_total[5m])
  [$__range:5m]
) * 8

# P95 RX speed
quantile_over_time(0.95,
  rate(isp_rx_bytes_total[5m])
  [$__range:5m]
) * 8

# P99 RX speed
quantile_over_time(0.99,
  rate(isp_rx_bytes_total[5m])
  [$__range:5m]
) * 8

# Link availability % (fraction of time link was up)
avg_over_time(isp_link_up[$__range]) * 100
```

### 5.2 ISP Speed Report Script (CLI)

Generate a text-based report for any date range:

```bash
#!/bin/bash
# /usr/local/sbin/isp-speed-report.sh
# Usage: isp-speed-report.sh <start_epoch> <end_epoch>
# Example: isp-speed-report.sh $(date -d '2025-01-01' +%s) $(date -d '2025-12-31' +%s)

PROM="http://<prometheus>:9090"
START=${1:-$(date -d '7 days ago' +%s)}
END=${2:-$(date +%s)}
STEP="300"   # 5-minute samples

echo "========================================"
echo "ISP Link Speed Report"
echo "From: $(date -d @${START})"
echo "To:   $(date -d @${END})"
echo "========================================"

for ISP in 1 2 3 4 5; do
    echo ""
    echo "--- ISP ${ISP} ---"

    QUERY_AVG="avg_over_time(rate(isp_rx_bytes_total{isp=\"${ISP}\"}[5m])[${STEP}s:${STEP}s])*8"
    AVG=$(curl -sG "${PROM}/api/v1/query_range" \
        --data-urlencode "query=${QUERY_AVG}" \
        --data-urlencode "start=${START}" \
        --data-urlencode "end=${END}" \
        --data-urlencode "step=${STEP}" \
        | jq '[.data.result[0].values[][1]|tonumber] | add/length' 2>/dev/null)

    for PERC in 0.90 0.95 0.99; do
        PLABEL=$(echo "$PERC * 100" | bc | xargs printf "P%.0f")
        QUERY="quantile_over_time(${PERC}, rate(isp_rx_bytes_total{isp=\"${ISP}\"}[5m])[${STEP}s:${STEP}s])*8"
        VAL=$(curl -sG "${PROM}/api/v1/query_range" \
            --data-urlencode "query=${QUERY}" \
            --data-urlencode "start=${START}" \
            --data-urlencode "end=${END}" \
            --data-urlencode "step=${STEP}" \
            | jq '[.data.result[0].values[][1]|tonumber] | sort | .[-1]' 2>/dev/null)
        echo "  ${PLABEL} RX: $(echo "$VAL / 1000000" | bc -l | xargs printf "%.1f") Mbps"
    done

    echo "  Avg RX: $(echo "${AVG:-0} / 1000000" | bc -l | xargs printf "%.1f") Mbps"

    # Downtime count from OpenSearch
    DT_COUNT=$(curl -s "http://<opensearch>:9200/gateway-logs-isp_monitor-*/_count" \
        -H 'Content-Type: application/json' \
        -d "{\"query\":{\"bool\":{\"must\":[{\"term\":{\"event\":\"link_down\"}},{\"term\":{\"isp_id\":\"${ISP}\"}},{\"range\":{\"timestamp\":{\"gte\":\"${START}000\",\"lte\":\"${END}000\",\"format\":\"epoch_millis\"}}}]}}}" \
        | jq '.count' 2>/dev/null)
    echo "  Downtime events: ${DT_COUNT:-N/A}"
done

echo ""
echo "========================================"
echo "Report generated at $(date)"
```

---

## 6. Day-to-Day Operations Runbook

### 6.1 Adding a New User

```bash
# On either server (replicates to peer automatically)
ldapadd -H ldap://localhost -D "cn=Directory Manager" -W << EOF
dn: uid=newuser,ou=users,dc=example,dc=com
objectClass: inetOrgPerson
objectClass: posixAccount
uid: newuser
cn: New User
sn: User
userPassword: initialpassword
uidNumber: 1100
gidNumber: 1100
homeDirectory: /home/newuser
memberOf: cn=staff,ou=groups,dc=example,dc=com
EOF

# Add to group explicitly
ldapmodify -H ldap://localhost -D "cn=Directory Manager" -W << EOF
dn: cn=staff,ou=groups,dc=example,dc=com
changetype: modify
add: member
member: uid=newuser,ou=users,dc=example,dc=com
EOF
```

### 6.2 Changing a User's Group (VLAN)

```bash
# Move user from staff to management
ldapmodify -H ldap://localhost -D "cn=Directory Manager" -W << EOF
dn: cn=staff,ou=groups,dc=example,dc=com
changetype: modify
delete: member
member: uid=theuser,ou=users,dc=example,dc=com

dn: cn=management,ou=groups,dc=example,dc=com
changetype: modify
add: member
member: uid=theuser,ou=users,dc=example,dc=com
EOF

# User must reconnect WiFi to get new VLAN
# To force disconnection from the AP (hostapd):
hostapd_cli -i wlan0 deauthenticate <client-mac>
```

### 6.3 Forcing Manual VIP Transfer

```bash
# Transfer VIP from server1 to server2 without crashing server1
ssh server1 "systemctl stop keepalived"
sleep 3
ssh server2 "ip addr show | grep 192.168.1.1"   # Confirm VIP on server2

# After maintenance on server1:
ssh server1 "systemctl start keepalived"
# VIP stays on server2 (nopreempt) — only moves back on server2 failure
```

### 6.4 Rolling Config Update (Zero Downtime)

```bash
# Update config on BACKUP server first
ansible-playbook -i ansible/inventory.yml ansible/site.yml \
    --limit server2 -v

# Verify server2 is correct
ansible-playbook -i ansible/inventory.yml ansible/playbooks/sync-check.yml

# If server2 has VIP, transfer to server1 first:
ssh server2 "systemctl stop keepalived && sleep 3 && systemctl start keepalived"

# Now update server1
ansible-playbook -i ansible/inventory.yml ansible/site.yml \
    --limit server1 -v
```

### 6.5 Key Log Locations

| Log | Location | Purpose |
|-----|----------|---------|
| RADIUS auth | `/var/log/freeradius/radius.log` | Auth success/failure |
| RADIUS accounting | `/var/log/freeradius/radacct/` | Session start/stop |
| keepalived | `journalctl -u keepalived` | VRRP state changes |
| conntrackd | `/var/log/conntrackd.log` | Session sync |
| hostapd | `journalctl -u hostapd` | WiFi association |
| ISP monitor | `/var/log/isp-monitor.log` | ISP up/down events |
| LDAP | `journalctl -u dirsrv@localhost` | LDAP operations |
| OVS QoS | `journalctl -u ovs-qos-setup` | Queue setup |
| BW monitor | `journalctl -u mgmt-bw-monitor` | Ceiling changes |

### 6.6 Common Troubleshooting

```bash
# RADIUS not accepting auth
freeradius -X   # (stop service first) — shows exact LDAP/EAP errors

# LDAP replication stuck
dsconf localhost replication status --suffix "dc=example,dc=com"
dsconf localhost repl-agmt status --suffix "dc=example,dc=com" server1-to-server2
# If stuck: dsconf localhost repl-agmt reinit --suffix ... <agmt-name>

# OVS QoS missing after reboot
systemctl status ovs-qos-setup
/usr/local/sbin/ovs-qos-setup.sh
ovs-ofctl dump-flows br-wan

# VIP not moving on failover
journalctl -u keepalived -f
# Check VRRP auth password matches on both servers
grep auth_pass /etc/keepalived/keepalived.conf

# Client getting wrong VLAN
radtest -x <username> <password> 127.0.0.1 0 <secret> | grep Tunnel
# Check LDAP group membership:
ldapsearch -H ldap://localhost -D "cn=Directory Manager" -W \
  -b "ou=groups,dc=example,dc=com" "(member=uid=<username>,ou=users,dc=example,dc=com)" cn
```
