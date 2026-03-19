# Dual-ISP HA Gateway — Project Requirements & Final Test Cases

**Project:** Dual-ISP High-Availability Network Gateway with WiFi, RADIUS/LDAP Authentication and QoS  
**Version:** 1.0  
**Status:** Final

---

## 1. System Overview

This project delivers a fully redundant multi-ISP internet gateway serving wired and wireless clients. All components operate in active-active or active-backup pairs. No single failure — hardware, ISP, or software — shall cause an unrecoverable outage or require manual intervention to restore service.

```
┌─────────────────────────────────────────────────────────────────────┐
│                        5 × ISP Links                                │
│          ISP1   ISP2   ISP3   ISP4   ISP5                           │
│           │      │      │      │      │                             │
│    ┌──────┴──────┴──┐  ┌┴──────┴──────┴──┐                         │
│    │   Switch 1     │  │    Switch 2      │                         │
│    └────────┬───────┘  └────────┬─────────┘                        │
│          NIC1│                NIC2│  (both NICs on each server)      │
│    ┌─────────┴────────────────────┴──────────┐                      │
│    │         bond0 (active-backup)           │                      │
│    │   ┌─────────────┐   ┌─────────────┐    │                      │
│    │   │  Server 1   │   │  Server 2   │    │                      │
│    │   │ VRRP MASTER │◄──►│ VRRP BACKUP│    │                      │
│    │   │ (VIP holder)│eth │             │    │                      │
│    │   │             │sync│             │    │                      │
│    │   └──────┬──────┘    └──────┬──────┘   │                      │
│    │        eth_wifi           eth_wifi      │                      │
│    │   ┌──────┴──────┐   ┌──────┴──────┐   │                      │
│    │   │ WiFi AP 1   │   │ WiFi AP 2   │   │                      │
│    │   └─────────────┘   └─────────────┘   │                      │
│    │           └───────────────┘            │                      │
│    │               WiFi Clients             │                      │
│    │          (VLAN 10/20/30 per group)     │                      │
│    └─────────────────────────────────────────┘                     │
└─────────────────────────────────────────────────────────────────────┘
```

### Architecture Diagrams

#### Authentication and VLAN Assignment Flow

```
  Client                 WiFi AP            FreeRADIUS           389ds LDAP
    │                      │                    │                    │
    │── EAP-Start ─────────►                    │                    │
    │                      │── Access-Request ──►                    │
    │                      │                    │── LDAP bind ───────►
    │                      │                    │◄── group result ───│
    │                      │◄── Access-Accept ──│                    │
    │                      │  (VLAN=10, Class=management)            │
    │◄── VLAN tag applied ─│                    │                    │
    │                      │                    │                    │
    │══ VLAN-tagged data ══►──────────► OVS br-wan ──► HTB queue 0   │
    │                                    (management: 50Mbps guaranteed)
```

#### OVS HTB Queue Priority

```
    WAN pipe (100 Mbps total)
    │
    ├── Queue 0: Management VLAN 10  [guaranteed 50M │ ceiling 100M │ prio 1]
    ├── Queue 1: Staff VLAN 20       [guaranteed 20M │ ceiling 80M  │ prio 2]
    │                                (clamped to 30M when mgmt active)
    └── Queue 2: Guest/IoT VLAN 30  [guaranteed  5M │ ceiling 20M  │ prio 3]
```

#### Server Sync Interfaces (eth_sync: 10.0.0.0/30)

```
    Server 1 (10.0.0.1)          Server 2 (10.0.0.2)
    ┌─────────────────┐          ┌─────────────────┐
    │ keepalived VRRP │◄────────►│ keepalived VRRP │  VRRP adverts
    │ conntrackd FTFW │◄── UDP ─►│ conntrackd FTFW │  port 3780
    │ 389ds MM repl   │◄── TCP ─►│ 389ds MM repl   │  port 389
    └─────────────────┘          └─────────────────┘
```

---

## 2. Functional Requirements

### FR-01: Multi-ISP Load Balancing and Failover
- The system shall support 5 simultaneous ISP connections.
- All ISPs shall be used via ECMP-based policy routing when healthy.
- Any single ISP failure shall be detected within 15 seconds.
- Traffic shall automatically re-route to healthy ISPs with no manual intervention.
- ISP recovery shall be detected within 30 seconds and the link restored to the default route.

### FR-02: Server High Availability (VRRP)
- Two servers shall operate in active-backup VRRP configuration.
- A single Virtual IP (192.168.1.1) shall be held by the VRRP master.
- On master failure the VIP shall be assumed by the backup within 3 seconds.
- Existing TCP sessions shall survive failover via conntrackd session replication.
- The `nopreempt` flag shall prevent VIP thrash on master recovery.

### FR-03: Network Interface Redundancy
- Each server shall bond its two NICs in active-backup mode (bond0).
- Loss of any single NIC or the upstream switch it connects to shall not cause an outage.
- Bond failover shall complete within 300 ms (miimon interval).

### FR-04: WiFi Authentication
- All wireless clients shall authenticate via WPA-Enterprise (IEEE 802.1X / EAP).
- Authentication shall use FreeRADIUS with 389ds LDAP as the user/group backend.
- Each WiFi AP shall be configured with both RADIUS servers; failover between them shall be transparent to the end user.
- Failed authentication attempts shall be logged to syslog and shipped to OpenSearch.

### FR-05: VLAN-based Access Segmentation
- Upon successful authentication, FreeRADIUS shall return a VLAN ID derived from the user's LDAP group membership.
- Three VLANs shall be defined: Management (VLAN 10), Staff (VLAN 20), Guest/IoT (VLAN 30).
- The WiFi AP shall dynamically tag client frames with the assigned VLAN.

### FR-06: Bandwidth Priority via OVS QoS
- OVS shall enforce HTB (Hierarchical Token Bucket) queuing on the WAN uplink.
- Management VLAN shall receive a guaranteed minimum of 50 Mbps and burst to 100 Mbps.
- When management VLAN traffic is active, Staff VLAN ceiling shall be clamped to 30 Mbps.
- Guest/IoT VLAN shall be hard-capped at 20 Mbps at all times.
- The `mgmt-bw-monitor` service shall detect management activity within 5 seconds and apply ceiling changes dynamically.

### FR-07: LDAP Replication
- 389ds shall be configured in Master-Master replication mode.
- All user and group changes made on either server shall replicate to the peer within 60 seconds.
- Replication status shall be monitored and logged every 5 minutes.

### FR-08: Logging and Observability
- All services shall log to local syslog, which shall forward to a central syslog server.
- Structured JSON logs shall be shipped to OpenSearch via Filebeat.
- Prometheus metrics (per-VLAN bytes, ISP link state, active sessions) shall be pushed to a Pushgateway every 60 seconds.
- A Grafana dashboard shall display: connected users, per-group bandwidth, login/logout times, ISP link health, and percentile link speeds.

### FR-09: Alerting
- Alerts shall fire on: ISP link down, VRRP failover, LDAP replication lag > 120s, RADIUS auth failure rate > 10%, management VLAN bandwidth saturation.

---

## 3. Non-Functional Requirements

| ID | Requirement | Target |
|----|------------|--------|
| NFR-01 | ISP failover time | < 15 seconds |
| NFR-02 | VRRP failover time | < 3 seconds |
| NFR-03 | Bond NIC failover | < 300 ms |
| NFR-04 | Session loss on server failover | 0 (conntrackd) |
| NFR-05 | RADIUS auth failover (user impact) | 1 authentication retry |
| NFR-06 | LDAP replication lag | < 60 seconds steady-state |
| NFR-07 | QoS ceiling change on mgmt active | < 5 seconds |
| NFR-08 | Log delivery latency to OpenSearch | < 30 seconds |
| NFR-09 | Metric scrape interval | 60 seconds |
| NFR-10 | Configuration drift detection | Ansible sync-check.yml |

---

## 4. Final Acceptance Test Cases

All tests must pass before the project is declared successfully deployed.

---

### TC-001: Multi-ISP Routing — Normal Operation

**Objective:** Verify all 5 ISPs are active and routes exist.

**Procedure:**
```bash
# On either server:
ip route show
for i in 1 2 3 4 5; do
  ip route show table 10${i}
  ping -c1 -W2 -I eth_isp${i} 8.8.8.8 && echo "ISP${i}: OK" || echo "ISP${i}: FAIL"
done
```

**Pass criteria:**
- Five separate routing tables (101–105) each contain a default route.
- A global ECMP default route exists using all healthy ISP gateways.
- Each ISP interface successfully reaches 8.8.8.8.

**Expected result:** `ISP1: OK` through `ISP5: OK`

---

### TC-002: ISP Failover

**Objective:** Verify that loss of one ISP is detected and traffic reroutes.

**Procedure:**
```bash
# On server1 — bring down ISP1
ip link set eth_isp1 down
# Wait 20 seconds, then:
ip route show default
ping -c5 -W5 8.8.8.8
# Restore:
ip link set eth_isp1 up
sleep 35
ip route show table 101   # Should be restored
```

**Pass criteria:**
- Default route removes eth_isp1 within 15 seconds of link going down.
- Internet remains reachable through remaining ISPs.
- ISP1 route is restored to the default ECMP set within 30 seconds of link recovery.

---

### TC-003: Bond NIC Failover

**Objective:** Verify loss of one NIC fails over to the second NIC.

**Procedure:**
```bash
# On server1:
cat /proc/net/bonding/bond0  # Note active slave
ACTIVE=$(cat /sys/class/net/bond0/bonding/active_slave)
ip link set ${ACTIVE} down
sleep 1
cat /proc/net/bonding/bond0  # Active slave should have changed
ping -c3 -W5 10.0.0.2        # Sync interface should still be reachable
ip link set ${ACTIVE} up
```

**Pass criteria:**
- Active slave changes within 300 ms (miimon=100, 3 missed polls).
- Sync interface (10.0.0.2) remains reachable through the secondary NIC.

---

### TC-004: VRRP Failover — VIP Migration

**Objective:** Verify the VIP moves to server2 when server1 fails, and sessions survive.

**Procedure:**
```bash
# From a client, start a long-running TCP session:
#   ssh user@192.168.1.1  (via VIP)
# Or: iperf3 -c 192.168.1.1 -t 60

# On server1:
ip addr show | grep 192.168.1.1    # VIP should be here
systemctl stop keepalived
sleep 3

# On server2:
ip addr show | grep 192.168.1.1    # VIP should now be here
conntrack -L | wc -l               # Session count should be non-zero

# On the client:
#   TCP session should survive with at most a 2–3 second stall

# Restore:
# On server1:
systemctl start keepalived
sleep 5
ip addr show | grep 192.168.1.1    # VIP should NOT return (nopreempt)
```

**Pass criteria:**
- VIP migrates to server2 within 3 seconds.
- conntrack session count on server2 matches (within 5%) the count that was on server1.
- Existing TCP sessions survive (may stall 1–2 s, must not drop).
- After server1 restarts, VIP remains on server2 (nopreempt confirmed).

---

### TC-005: WiFi Authentication — Successful Login

**Objective:** Verify a valid user authenticates and receives correct VLAN.

**Procedure:**
```bash
# Simulate 802.1X auth from AP's perspective:
radtest management_user password 127.0.0.1 0 <radius_secret>

# Check response includes:
#   Tunnel-Type = VLAN
#   Tunnel-Private-Group-Id = "10"
#   Class = "management"

# Also test staff user:
radtest staff_user password 127.0.0.1 0 <radius_secret>
# Expect: Tunnel-Private-Group-Id = "20", Class = "staff"
```

**Pass criteria:**
- Access-Accept received for valid credentials.
- Tunnel-Private-Group-Id matches the user's LDAP group mapping.
- Class attribute matches the group name.

---

### TC-006: WiFi Authentication — RADIUS Failover

**Objective:** Verify authentication works when primary RADIUS is unavailable.

**Procedure:**
```bash
# Stop RADIUS on server1:
systemctl stop freeradius

# Attempt auth (AP will retry to server2 after ~5s):
radtest testuser testpass <server2_ip> 0 <radius_secret>

# Restore:
systemctl start freeradius
```

**Pass criteria:**
- Authentication succeeds against server2 RADIUS.
- Log entry appears on server2 FreeRADIUS showing the auth request.
- Auth completes within 10 seconds (retry window).

---

### TC-007: LDAP Master-Master Replication

**Objective:** Verify that a change made on one LDAP server propagates to the other.

**Procedure:**
```bash
# On server1 — add a test user:
ldapadd -H ldap://localhost -D "cn=Directory Manager" -W <<EOF
dn: uid=testrepuser,ou=users,dc=example,dc=com
objectClass: inetOrgPerson
uid: testrepuser
cn: Test Replication User
sn: User
userPassword: testpass
memberOf: cn=staff,ou=groups,dc=example,dc=com
EOF

sleep 10

# On server2 — verify user exists:
ldapsearch -H ldap://localhost -D "cn=Directory Manager" -W \
  -b "ou=users,dc=example,dc=com" "(uid=testrepuser)" cn

# Clean up:
ldapdelete -H ldap://localhost -D "cn=Directory Manager" -W \
  "uid=testrepuser,ou=users,dc=example,dc=com"
```

**Pass criteria:**
- User created on server1 appears on server2 within 60 seconds.
- Deletion on server1 propagates to server2 within 60 seconds.
- `dsconf localhost replication status` shows "In Synchronization".

---

### TC-008: LDAP Failover (RADIUS continues authenticating)

**Objective:** Verify FreeRADIUS falls back to peer LDAP when local LDAP is down.

**Note:** FreeRADIUS is configured to query `127.0.0.1` only. For true LDAP failover, configure FreeRADIUS with two `server =` entries or use a virtual IP for LDAP. Alternatively, this test verifies that the peer RADIUS server (with its own live LDAP) handles auth during AP failover.

**Procedure:**
```bash
# Stop 389ds on server1:
systemctl stop dirsrv@localhost

# Auth request will fail on server1 RADIUS (LDAP unavailable)
# AP retries to server2 RADIUS (which has its own live LDAP):
radtest staff_user password <server2_ip> 0 <radius_secret>
# Should succeed

# Restore:
systemctl start dirsrv@localhost
sleep 15
dsconf localhost replication status --suffix "dc=example,dc=com"
```

**Pass criteria:**
- Auth succeeds via server2 RADIUS + server2 LDAP.
- After server1 LDAP restarts, replication re-synchronises within 60 seconds.

---

### TC-009: QoS — Management VLAN Priority

**Objective:** Verify management VLAN gets guaranteed bandwidth and staff ceiling is reduced.

**Procedure:**
```bash
# Check queue configuration:
ovs-vsctl list queue

# Verify management queue min-rate:
ovs-vsctl list queue | grep -A5 "priority.*=.*\"1\""

# Run iperf3 from a management VLAN client while staff VLAN is also transmitting
# Management client: iperf3 -c <iperf_server> -b 80M -t 30
# Staff client:      iperf3 -c <iperf_server> -b 80M -t 30

# Check mgmt-bw-monitor detects activity:
journalctl -u mgmt-bw-monitor -f
# Should see: "Management user active — clamping staff ceiling"
```

**Pass criteria:**
- Management VLAN achieves minimum 45 Mbps (≥90% of 50 Mbps guaranteed rate) under contention.
- Staff VLAN ceiling drops from 80 Mbps to 30 Mbps within 5 seconds of management traffic being detected.
- Guest/IoT VLAN never exceeds 20 Mbps.

---

### TC-010: OVS QoS Restoration After Service Restart

**Objective:** Verify QoS rules survive an OVS or server restart.

**Procedure:**
```bash
# Restart OVS:
systemctl restart openvswitch-switch
sleep 5
systemctl start ovs-qos-setup

# Verify flows and queues are restored:
ovs-ofctl dump-flows br-wan
ovs-vsctl list queue
```

**Pass criteria:**
- All three VLAN→queue flow rules present after restart.
- Queue min-rate and max-rate values match the configured values.

---

### TC-011: Full Stack — End-to-End Client Journey

**Objective:** Verify a complete client cycle from WiFi association to internet access with correct bandwidth.

**Procedure:**
1. Connect a WiFi client to the SSID using 802.1X credentials for a management user.
2. Verify the client receives an IP in the correct VLAN subnet.
3. Verify `radwho` shows the session on both servers (via accounting).
4. Run `iperf3` or `speedtest-cli` — verify throughput matches management queue guarantee.
5. Disconnect the client.
6. Verify the session appears in FreeRADIUS `radlastb` with login and logout timestamps.
7. Verify the session appears in OpenSearch under index `gateway-logs-radius-*`.

**Pass criteria:**
- Client gets IP in management VLAN subnet.
- Bandwidth ≥ 45 Mbps.
- Session logged with login time, logout time, bytes transferred.
- Log visible in OpenSearch within 60 seconds.

---

### TC-012: Ansible Idempotency

**Objective:** Verify running the Ansible playbook twice produces no changes on the second run.

**Procedure:**
```bash
ansible-playbook -i inventory.yml site.yml
ansible-playbook -i inventory.yml site.yml
# Second run must report 0 changed, 0 failed
```

**Pass criteria:**
- Second run: `changed=0`, `failed=0` for all tasks on both servers.

---

### TC-013: Log Delivery to OpenSearch

**Objective:** Verify logs from all services reach OpenSearch.

**Procedure:**
```bash
# Trigger a RADIUS auth:
radtest testuser testpass 127.0.0.1 0 <radius_secret>

# Query OpenSearch (within 60 seconds):
curl -s "http://<opensearch>:9200/gateway-logs-radius-*/_search?q=testuser&size=1" | jq .
```

**Pass criteria:**
- Auth event appears in OpenSearch index `gateway-logs-radius-YYYY.MM.DD`.
- Event contains: `timestamp`, `host`, `User-Name`, `Class`, `NAS-IP-Address`.

---

### TC-014: ISP Link Speed Report (percentile metrics)

**Objective:** Verify Prometheus has ISP throughput data and Grafana can generate percentile reports.

**Procedure:**
```bash
# Check Prometheus pushgateway has data:
curl http://<pushgw>:9091/metrics | grep isp_rx_bytes_total

# In Grafana: open the ISP Link Report panel
# Set date range to last 24 hours
# Verify avg, p90, p95, p99 columns are populated for each ISP
```

**Pass criteria:**
- `isp_rx_bytes_total` and `isp_tx_bytes_total` present for all 5 ISPs.
- `isp_link_up` gauge shows 1 for healthy links, 0 for down links.
- Grafana ISP report panel renders without error and shows data for all selected ISPs.

---

## 5. Test Completion Criteria

The project is accepted when:

- All 14 test cases pass.
- Both servers pass the Ansible idempotency test (TC-012).
- Zero unresolved critical or high severity defects.
- OpenSearch contains at least 24 hours of continuous log data from both servers.
- Grafana dashboards display live data with no "No data" panels.
- The sync-check playbook reports no configuration drift between servers.
