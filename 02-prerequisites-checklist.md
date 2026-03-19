# Dual-ISP HA Gateway — Pre-requisites Check Document

**Complete this checklist before beginning installation. Every item must be checked before proceeding.**

---

## Section 1: Hardware

### 1.1 Server Hardware

| # | Check | Server 1 | Server 2 | Notes |
|---|-------|----------|----------|-------|
| 1.1.1 | CPU: x86_64, 4+ cores | ☐ | ☐ | `lscpu \| grep Architecture` |
| 1.1.2 | RAM: 8 GB minimum (16 GB recommended) | ☐ | ☐ | `free -h` |
| 1.1.3 | Storage: 60 GB free on `/` | ☐ | ☐ | `df -h /` |
| 1.1.4 | NIC count: minimum 5 physical NICs | ☐ | ☐ | `ip link show` |
| 1.1.5 | NIC 1 (eth0): connects to Switch 1 | ☐ | ☐ | Label and verify physically |
| 1.1.6 | NIC 2 (eth1): connects to Switch 2 | ☐ | ☐ | Label and verify physically |
| 1.1.7 | NIC 3 (eth_sync): direct crossover to peer | ☐ | ☐ | 10.0.0.0/30 |
| 1.1.8 | NIC 4 (eth_lan): connects to LAN switch | ☐ | ☐ | Carries VIP |
| 1.1.9 | NIC 5 (eth_wifi): connects to WiFi repeater | ☐ | ☐ | 802.1Q trunk |
| 1.1.10 | BMC/IPMI accessible for out-of-band management | ☐ | ☐ | |

**Verification commands:**
```bash
# Count NICs
ip link show | grep -c '^[0-9]'

# Check RAM
free -h

# Check disk
df -h /

# CPU info
nproc && lscpu | grep 'Model name'
```

---

### 1.2 Network Switches

| # | Check | Switch 1 | Switch 2 | Notes |
|---|-------|----------|----------|-------|
| 1.2.1 | Managed switch with VLAN support | ☐ | ☐ | |
| 1.2.2 | Minimum 8 ports (5 ISPs + 2 servers + 1 spare) | ☐ | ☐ | |
| 1.2.3 | 802.1Q VLAN tagging supported | ☐ | ☐ | |
| 1.2.4 | Port mirroring supported (for troubleshooting) | ☐ | ☐ | Recommended |
| 1.2.5 | Firmware updated to latest stable | ☐ | ☐ | |
| 1.2.6 | Admin access confirmed (web UI or SSH) | ☐ | ☐ | |
| 1.2.7 | No inter-switch link — switches are independent | ☐ | ☐ | Critical — no MC-LAG |

**Recommended models (India):** TP-Link TL-SG2218 (₹10–12k) or MikroTik CSS610-8G-2S+ (₹10–13k)

---

### 1.3 WiFi Repeaters / Access Points

| # | Check | AP 1 | AP 2 | Notes |
|---|-------|------|------|-------|
| 1.3.1 | Supports WPA-Enterprise (802.1X / EAP) | ☐ | ☐ | Mandatory |
| 1.3.2 | Supports dual RADIUS server configuration | ☐ | ☐ | primary + failover |
| 1.3.3 | Supports dynamic VLAN assignment (RADIUS VLAN) | ☐ | ☐ | Tunnel-Private-Group-Id |
| 1.3.4 | Supports 802.1Q VLAN tagging on uplink port | ☐ | ☐ | Trunk to server |
| 1.3.5 | Connected to server via eth_wifi (dedicated NIC) | ☐ | ☐ | AP1→Server1, AP2→Server2 |
| 1.3.6 | Firmware updated to latest stable | ☐ | ☐ | |
| 1.3.7 | Management IP accessible | ☐ | ☐ | |

---

### 1.4 ISP Connections

| # | ISP | WAN IP | Gateway | Interface (Svr1) | Interface (Svr2) | Status |
|---|-----|--------|---------|-----------------|-----------------|--------|
| 1.4.1 | ISP 1 | | | eth_isp1 | eth_isp1 | ☐ |
| 1.4.2 | ISP 2 | | | eth_isp2 | eth_isp2 | ☐ |
| 1.4.3 | ISP 3 | | | eth_isp3 | eth_isp3 | ☐ |
| 1.4.4 | ISP 4 | | | eth_isp4 | eth_isp4 | ☐ |
| 1.4.5 | ISP 5 | | | eth_isp5 | eth_isp5 | ☐ |

**Fill in before installation:**

| Variable | Value |
|----------|-------|
| `isp1_gw` | |
| `isp2_gw` | |
| `isp3_gw` | |
| `isp4_gw` | |
| `isp5_gw` | |
| VIP (LAN) | 192.168.1.1 |
| Server 1 sync IP | 10.0.0.1 |
| Server 2 sync IP | 10.0.0.2 |
| LDAP base DN | dc=example,dc=com |

---

## Section 2: Operating System

### 2.1 OS Requirements

| # | Check | Server 1 | Server 2 | Verification Command |
|---|-------|----------|----------|---------------------|
| 2.1.1 | Ubuntu 22.04 LTS or Debian 12 | ☐ | ☐ | `lsb_release -a` |
| 2.1.2 | Kernel ≥ 5.15 (for OVS and conntrack) | ☐ | ☐ | `uname -r` |
| 2.1.3 | `root` access via SSH with key auth | ☐ | ☐ | `ssh root@<ip> id` |
| 2.1.4 | Sudo passwordless for ansible user | ☐ | ☐ | `echo 'ansible ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers.d/ansible` |
| 2.1.5 | Hostname set correctly | ☐ | ☐ | `hostnamectl set-hostname server1` |
| 2.1.6 | `/etc/hosts` has both servers and sync IPs | ☐ | ☐ | See below |
| 2.1.7 | System clock synchronised (NTP reachable) | ☐ | ☐ | `timedatectl status` |
| 2.1.8 | No conflicting firewall rules (ufw disabled or configured) | ☐ | ☐ | `ufw status` |
| 2.1.9 | SELinux/AppArmor status known | ☐ | ☐ | `aa-status` |
| 2.1.10 | `/etc/apt/sources.list` has universe repo | ☐ | ☐ | `apt-get update` |

**`/etc/hosts` required entries (both servers):**
```
10.0.0.1    server1.local server1
10.0.0.2    server2.local server2
192.168.1.1 gateway.local
192.168.1.50 syslog.local opensearch.local
```

---

## Section 3: Software Package Availability

Run this check on both servers before Ansible deployment:

```bash
#!/bin/bash
# Pre-req package check script
PACKAGES=(
    "freeradius" "freeradius-ldap" "freeradius-utils"
    "389-ds-base" "python3-ldap"
    "keepalived" "conntrackd"
    "openvswitch-switch" "openvswitch-common"
    "hostapd" "bridge-utils"
    "rsyslog" "filebeat"
    "prometheus-node-exporter"
    "iptables" "iptables-persistent" "netfilter-persistent"
    "iproute2" "ethtool" "net-tools"
    "chrony" "lldpd"
)

echo "=== Package Availability Check ==="
MISSING=0
for pkg in "${PACKAGES[@]}"; do
    if apt-cache show "$pkg" &>/dev/null; then
        echo "  [OK]  $pkg"
    else
        echo "  [MISS] $pkg"
        MISSING=$((MISSING + 1))
    fi
done
echo ""
echo "Missing: $MISSING packages"
[ $MISSING -eq 0 ] && echo "PASS" || echo "FAIL — add required repos"
```

| # | Check | Server 1 | Server 2 |
|---|-------|----------|----------|
| 3.1 | All packages available in apt | ☐ | ☐ |
| 3.2 | `apt-get update` completes without errors | ☐ | ☐ |
| 3.3 | Internet reachable from both servers (for apt) | ☐ | ☐ |
| 3.4 | Filebeat repo added (Elastic) | ☐ | ☐ |
| 3.5 | Python3 and pip available | ☐ | ☐ |
| 3.6 | `python3-ldap` available (for Ansible ldap modules) | ☐ | ☐ |

**Add Elastic (Filebeat) repo:**
```bash
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | apt-key add -
echo "deb https://artifacts.elastic.co/packages/8.x/apt stable main" \
    > /etc/apt/sources.list.d/elastic-8.x.list
apt-get update
```

---

## Section 4: Network Connectivity Pre-checks

Run before installation to verify physical cabling:

```bash
#!/bin/bash
# Network connectivity pre-check

echo "=== Sync Interface Check ==="
ping -c3 -W2 10.0.0.2 && echo "PASS: Sync interface reachable" \
    || echo "FAIL: Check eth_sync cabling"

echo ""
echo "=== ISP Gateway Reachability ==="
for i in 1 2 3 4 5; do
    GW=$(grep "isp${i}_gw" /etc/environment | cut -d= -f2)
    [ -z "$GW" ] && continue
    ping -c1 -W2 -I eth_isp${i} "$GW" \
        && echo "ISP${i} ($GW): PASS" \
        || echo "ISP${i} ($GW): FAIL"
done

echo ""
echo "=== VLAN Interface Check ==="
for vlan in 10 20 30; do
    ip link show eth_wifi.${vlan} &>/dev/null \
        && echo "VLAN ${vlan}: EXISTS" \
        || echo "VLAN ${vlan}: NOT YET (expected before deploy)"
done

echo ""
echo "=== Bond Interface Check ==="
cat /proc/net/bonding/bond0 2>/dev/null | grep -E 'Active Slave|MII Status' \
    || echo "bond0: NOT CONFIGURED (expected before deploy)"
```

| # | Check | Server 1 Result | Server 2 Result |
|---|-------|----------------|----------------|
| 4.1 | 10.0.0.1 ↔ 10.0.0.2 reachable (sync cable) | | |
| 4.2 | ISP1 gateway pingable | | |
| 4.3 | ISP2 gateway pingable | | |
| 4.4 | ISP3 gateway pingable | | |
| 4.5 | ISP4 gateway pingable | | |
| 4.6 | ISP5 gateway pingable | | |
| 4.7 | LAN switch port connected (eth_lan) | | |
| 4.8 | WiFi AP responding on eth_wifi | | |

---

## Section 5: Ansible Control Node

| # | Check | Result | Notes |
|---|-------|--------|-------|
| 5.1 | Ansible 2.14+ installed | ☐ | `ansible --version` |
| 5.2 | Python 3.9+ on control node | ☐ | `python3 --version` |
| 5.3 | `community.general` collection installed | ☐ | `ansible-galaxy collection install community.general` |
| 5.4 | SSH key copied to both servers | ☐ | `ssh-copy-id root@10.0.0.1` |
| 5.5 | Ansible ping to both servers passes | ☐ | `ansible all -i inventory.yml -m ping` |
| 5.6 | `group_vars/all.yml` filled in (gateway IPs, secrets) | ☐ | All `changeme` values replaced |
| 5.7 | Vault used for passwords (recommended) | ☐ | `ansible-vault encrypt_string` |

**Install required collections:**
```bash
ansible-galaxy collection install \
    community.general \
    ansible.posix \
    community.crypto
```

---

## Section 6: Monitoring Infrastructure

| # | Check | Status | IP/Port |
|---|-------|--------|---------|
| 6.1 | Syslog server running and reachable on UDP 514 | ☐ | |
| 6.2 | OpenSearch running and reachable on port 9200 | ☐ | |
| 6.3 | OpenSearch index template created for `gateway-logs-*` | ☐ | |
| 6.4 | Prometheus Pushgateway running on port 9091 | ☐ | |
| 6.5 | Grafana running and Prometheus datasource configured | ☐ | |
| 6.6 | Alertmanager configured (email/Slack webhook) | ☐ | |

**Quick connectivity test:**
```bash
# From both servers:
nc -zv <syslog_ip> 514    && echo "Syslog: OK"   || echo "Syslog: FAIL"
curl -s <opensearch_ip>:9200/_cluster/health | jq .status
curl -s <pushgw_ip>:9091/metrics | head -5
```

---

## Section 7: Security Pre-checks

| # | Check | Done |
|---|-------|------|
| 7.1 | All default passwords changed (LDAP admin, radius secret, VRRP auth) | ☐ |
| 7.2 | SSH root login via key only (PasswordAuthentication no) | ☐ |
| 7.3 | iptables INPUT default policy will be DROP after deploy | ☐ |
| 7.4 | RADIUS shared secret is at least 16 random characters | ☐ |
| 7.5 | LDAP admin password is at least 20 characters | ☐ |
| 7.6 | VRRP auth pass set in group_vars (not default) | ☐ |
| 7.7 | EAP TLS certificate CN matches server hostname | ☐ |
| 7.8 | 389ds replication manager account uses strong password | ☐ |

---

## Section 8: Pre-installation Sign-off

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Network Engineer | | | |
| System Administrator | | | |
| Security Reviewer | | | |
| Project Manager | | | |

**All sections must show 100% checked before Ansible deployment begins.**

---

## Appendix: Quick Hardware Check Script

Save as `precheck.sh` and run on both servers:

```bash
#!/bin/bash
set -e
PASS=0; FAIL=0

chk() {
    if eval "$2" &>/dev/null; then
        echo "[PASS] $1"; PASS=$((PASS+1))
    else
        echo "[FAIL] $1"; FAIL=$((FAIL+1))
    fi
}

echo "=== Dual-ISP HA Gateway — Pre-requisite Check ==="
echo "Server: $(hostname)  Date: $(date)"
echo ""

chk "Ubuntu/Debian OS"         "grep -qiE 'ubuntu|debian' /etc/os-release"
chk "Kernel >= 5.15"           "[ $(uname -r | cut -d. -f1) -ge 5 ]"
chk "RAM >= 8 GB"              "[ $(free -g | awk '/Mem/{print $2}') -ge 7 ]"
chk "Disk >= 60 GB free"       "[ $(df / | awk 'NR==2{print int($4/1024/1024)}') -ge 60 ]"
chk "NIC count >= 5"           "[ $(ip link show | grep -c '^[0-9]') -ge 6 ]"
chk "Python3 available"        "python3 --version"
chk "apt-get update works"     "apt-get update -qq"
chk "IPv4 forwarding enabled"  "sysctl net.ipv4.ip_forward | grep -q '= 1'"
chk "NTP sync"                 "timedatectl status | grep -q 'synchronized: yes'"

echo ""
echo "=== Result: ${PASS} passed, ${FAIL} failed ==="
[ $FAIL -eq 0 ] && echo "READY FOR DEPLOYMENT" || echo "RESOLVE FAILURES BEFORE PROCEEDING"
```
