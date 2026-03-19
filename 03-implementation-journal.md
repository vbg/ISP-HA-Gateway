# Dual-ISP HA Gateway — Implementation Journal

**Every command executed during deployment is recorded here in sequence. Run on both servers unless marked `[server1 only]` or `[server2 only]`.**

---

## Phase 0: Control Node Setup

```bash
# On the Ansible control node

# Install Ansible
pip3 install ansible

# Install required collections
ansible-galaxy collection install \
    community.general \
    ansible.posix \
    community.crypto

# Clone / create project directory
mkdir -p ~/dual-isp-ha
cd ~/dual-isp-ha

# Generate SSH key for deployment
ssh-keygen -t ed25519 -f ~/.ssh/dual_isp_ha -N ""

# Copy to both servers
ssh-copy-id -i ~/.ssh/dual_isp_ha.pub root@10.0.0.1
ssh-copy-id -i ~/.ssh/dual_isp_ha.pub root@10.0.0.2

# Test connectivity
ansible all -i ansible/inventory.yml -m ping

# Verify variable file (fill in all values before proceeding)
cat ansible/group_vars/all.yml

# Dry-run (check mode)
ansible-playbook -i ansible/inventory.yml ansible/site.yml --check --diff
```

---

## Phase 1: Base OS Preparation

Run on **both servers** unless noted.

### 1.1 System Update

```bash
# Update and upgrade OS
apt-get update && apt-get upgrade -y

# Set correct hostname
# Server 1:
hostnamectl set-hostname server1
# Server 2:
hostnamectl set-hostname server2

# Add /etc/hosts entries
cat >> /etc/hosts << 'EOF'
10.0.0.1    server1.local server1
10.0.0.2    server2.local server2
192.168.1.1 gateway.local
192.168.1.50 syslog.local opensearch.local
EOF
```

### 1.2 NIC Naming — Verify Correct Interface Names

```bash
# List all NICs with MAC addresses
ip link show
ethtool -i eth0 | grep bus-info

# Identify and label interfaces:
# Rename if needed using udev or netplan persistent naming
# Example: create /etc/udev/rules.d/70-persistent-net.rules
cat > /etc/udev/rules.d/70-persistent-net.rules << 'EOF'
SUBSYSTEM=="net", ACTION=="add", ATTR{address}=="<MAC_of_switch1_nic>",  NAME="eth0"
SUBSYSTEM=="net", ACTION=="add", ATTR{address}=="<MAC_of_switch2_nic>",  NAME="eth1"
SUBSYSTEM=="net", ACTION=="add", ATTR{address}=="<MAC_of_sync_nic>",     NAME="eth_sync"
SUBSYSTEM=="net", ACTION=="add", ATTR{address}=="<MAC_of_lan_nic>",      NAME="eth_lan"
SUBSYSTEM=="net", ACTION=="add", ATTR{address}=="<MAC_of_wifi_nic>",     NAME="eth_wifi"
SUBSYSTEM=="net", ACTION=="add", ATTR{address}=="<MAC_of_isp1_nic>",     NAME="eth_isp1"
SUBSYSTEM=="net", ACTION=="add", ATTR{address}=="<MAC_of_isp2_nic>",     NAME="eth_isp2"
SUBSYSTEM=="net", ACTION=="add", ATTR{address}=="<MAC_of_isp3_nic>",     NAME="eth_isp3"
SUBSYSTEM=="net", ACTION=="add", ATTR{address}=="<MAC_of_isp4_nic>",     NAME="eth_isp4"
SUBSYSTEM=="net", ACTION=="add", ATTR{address}=="<MAC_of_isp5_nic>",     NAME="eth_isp5"
EOF

# Reboot to apply
reboot
```

### 1.3 Bond Interface Setup

```bash
# Install bonding tools
apt-get install -y ifenslave

# Load bonding module
modprobe bonding
echo "bonding" >> /etc/modules

# Configure bond via nmcli (NetworkManager)
nmcli con add type bond ifname bond0 bond.options "mode=active-backup,miimon=100,fail_over_mac=active"
nmcli con add type ethernet ifname eth0 master bond0
nmcli con add type ethernet ifname eth1 master bond0
nmcli con mod bond-bond0 ipv4.method disabled ipv6.method disabled

# Bring up bond
nmcli con up bond-bond0

# Verify
cat /proc/net/bonding/bond0
```

### 1.4 Sync Interface Setup

```bash
# Server 1:
nmcli con add type ethernet ifname eth_sync con-name sync-link \
    ipv4.addresses 10.0.0.1/30 ipv4.method manual
nmcli con up sync-link

# Server 2:
nmcli con add type ethernet ifname eth_sync con-name sync-link \
    ipv4.addresses 10.0.0.2/30 ipv4.method manual
nmcli con up sync-link

# Test sync connectivity from each server:
ping -c3 10.0.0.2   # from server1
ping -c3 10.0.0.1   # from server2
```

### 1.5 Kernel Parameters

```bash
cat >> /etc/sysctl.d/99-gateway.conf << 'EOF'
net.ipv4.ip_forward = 1
net.netfilter.nf_conntrack_max = 131072
net.netfilter.nf_conntrack_tcp_timeout_established = 3600
net.core.rmem_max = 16777216
net.core.wmem_max = 16777216
net.ipv4.conf.all.rp_filter = 0
net.ipv4.conf.default.rp_filter = 0
EOF

sysctl -p /etc/sysctl.d/99-gateway.conf

# Load conntrack module
modprobe nf_conntrack
echo "nf_conntrack" >> /etc/modules-load.d/conntrack.conf
```

---

## Phase 2: ISP Policy-Based Routing

### 2.1 Routing Tables

```bash
# Add table names to /etc/iproute2/rt_tables
cat >> /etc/iproute2/rt_tables << 'EOF'
101 isp1
102 isp2
103 isp3
104 isp4
105 isp5
EOF
```

### 2.2 ISP Routes and Rules

```bash
# Set up per-ISP routing tables (replace with actual IPs)
# ISP 1
ip route add default via <ISP1_GW> dev eth_isp1 table 101
ip rule add from <ISP1_IP> table 101

# ISP 2
ip route add default via <ISP2_GW> dev eth_isp2 table 102
ip rule add from <ISP2_IP> table 102

# ISP 3
ip route add default via <ISP3_GW> dev eth_isp3 table 103
ip rule add from <ISP3_IP> table 103

# ISP 4
ip route add default via <ISP4_GW> dev eth_isp4 table 104
ip rule add from <ISP4_IP> table 104

# ISP 5
ip route add default via <ISP5_GW> dev eth_isp5 table 105
ip rule add from <ISP5_IP> table 105

# ECMP default route using all ISPs
ip route add default \
    nexthop via <ISP1_GW> dev eth_isp1 weight 1 \
    nexthop via <ISP2_GW> dev eth_isp2 weight 1 \
    nexthop via <ISP3_GW> dev eth_isp3 weight 1 \
    nexthop via <ISP4_GW> dev eth_isp4 weight 1 \
    nexthop via <ISP5_GW> dev eth_isp5 weight 1
```

### 2.3 NAT (SNAT per ISP)

```bash
# SNAT for each ISP (masquerade to that ISP's IP)
iptables -t nat -A POSTROUTING -o eth_isp1 -j SNAT --to-source <ISP1_IP>
iptables -t nat -A POSTROUTING -o eth_isp2 -j SNAT --to-source <ISP2_IP>
iptables -t nat -A POSTROUTING -o eth_isp3 -j SNAT --to-source <ISP3_IP>
iptables -t nat -A POSTROUTING -o eth_isp4 -j SNAT --to-source <ISP4_IP>
iptables -t nat -A POSTROUTING -o eth_isp5 -j SNAT --to-source <ISP5_IP>

# Save rules
netfilter-persistent save
```

### 2.4 ISP Monitor Script

```bash
# Install and enable the isp-monitor service (via Ansible or manually):
cat > /usr/local/sbin/isp-monitor.sh << 'SCRIPT'
#!/bin/bash
# ISP Health Monitor — probes each ISP and updates default route
# See full template in ansible/roles/common/templates/isp-monitor.sh.j2
SCRIPT
chmod +x /usr/local/sbin/isp-monitor.sh
systemctl enable --now isp-monitor
```

---

## Phase 3: OpenVSwitch Setup

### 3.1 Install and Start OVS

```bash
apt-get install -y openvswitch-switch openvswitch-common
systemctl enable --now openvswitch-switch

# Create bridge
ovs-vsctl add-br br-wan

# Add WAN uplink
ovs-vsctl add-port br-wan eth0

# Verify
ovs-vsctl show
```

### 3.2 HTB QoS Queues

```bash
# Run QoS setup script (or via Ansible role):
/usr/local/sbin/ovs-qos-setup.sh

# Verify queues
ovs-vsctl list queue

# Verify flows
ovs-ofctl dump-flows br-wan
```

### 3.3 Management Bandwidth Monitor

```bash
systemctl enable --now mgmt-bw-monitor

# Watch it work
journalctl -u mgmt-bw-monitor -f
```

---

## Phase 4: LDAP (389ds) Setup

### 4.1 Create Instance [Server 1 first]

```bash
# Install
apt-get install -y 389-ds-base python3-ldap

# Create instance (interactive or via setup file)
dscreate interactive
# OR via Ansible: ansible-playbook site.yml --tags ldap

# Verify
systemctl status dirsrv@localhost
ldapsearch -H ldap://localhost -D "cn=Directory Manager" -W -b "" -s base namingContexts
```

### 4.2 Create OU Structure

```bash
ldapadd -H ldap://localhost -D "cn=Directory Manager" -W << 'EOF'
dn: ou=users,dc=example,dc=com
objectClass: organizationalUnit
ou: users

dn: ou=groups,dc=example,dc=com
objectClass: organizationalUnit
ou: groups

dn: ou=service,dc=example,dc=com
objectClass: organizationalUnit
ou: service
EOF
```

### 4.3 Create Groups and Service Account

```bash
ldapadd -H ldap://localhost -D "cn=Directory Manager" -W << 'EOF'
dn: cn=management,ou=groups,dc=example,dc=com
objectClass: groupOfNames
cn: management
description: Management VLAN 10
member: cn=radiusmgr,ou=service,dc=example,dc=com

dn: cn=staff,ou=groups,dc=example,dc=com
objectClass: groupOfNames
cn: staff
description: Staff VLAN 20
member: cn=radiusmgr,ou=service,dc=example,dc=com

dn: cn=guest,ou=groups,dc=example,dc=com
objectClass: groupOfNames
cn: guest
description: Guest VLAN 30
member: cn=radiusmgr,ou=service,dc=example,dc=com

dn: cn=radiusmgr,ou=service,dc=example,dc=com
objectClass: inetOrgPerson
cn: radiusmgr
sn: radiusmgr
userPassword: radius-ldap-secret
EOF
```

### 4.4 Create Test Users

```bash
ldapadd -H ldap://localhost -D "cn=Directory Manager" -W << 'EOF'
dn: uid=admin1,ou=users,dc=example,dc=com
objectClass: inetOrgPerson
objectClass: posixAccount
uid: admin1
cn: Admin User
sn: User
userPassword: adminpass
uidNumber: 1001
gidNumber: 1001
homeDirectory: /home/admin1
memberOf: cn=management,ou=groups,dc=example,dc=com

dn: uid=staff1,ou=users,dc=example,dc=com
objectClass: inetOrgPerson
objectClass: posixAccount
uid: staff1
cn: Staff User
sn: User
userPassword: staffpass
uidNumber: 1002
gidNumber: 1002
homeDirectory: /home/staff1
memberOf: cn=staff,ou=groups,dc=example,dc=com
EOF
```

### 4.5 Master-Master Replication [Server 1 first, then Server 2]

```bash
# [Server 1]
# Create replication manager
ldapadd -H ldap://localhost -D "cn=Directory Manager" -W << 'EOF'
dn: cn=replication manager,cn=config
objectClass: inetOrgPerson
objectClass: person
cn: replication manager
sn: replication manager
userPassword: repl-secret-change-me
EOF

# Enable replication on server1
dsconf localhost replication enable \
    --suffix "dc=example,dc=com" \
    --role master \
    --replica-id 1 \
    --bind-dn "cn=replication manager,cn=config" \
    --bind-passwd "repl-secret-change-me"

# Create replication agreement to server2
dsconf localhost repl-agmt create \
    --suffix "dc=example,dc=com" \
    --host 10.0.0.2 \
    --port 389 \
    --conn-protocol LDAP \
    --bind-dn "cn=replication manager,cn=config" \
    --bind-passwd "repl-secret-change-me" \
    --bind-method SIMPLE \
    --name "server1-to-server2"

# [Server 2] — do same with replica-id 2 and reversed hostnames
dsconf localhost replication enable \
    --suffix "dc=example,dc=com" \
    --role master \
    --replica-id 2 \
    --bind-dn "cn=replication manager,cn=config" \
    --bind-passwd "repl-secret-change-me"

dsconf localhost repl-agmt create \
    --suffix "dc=example,dc=com" \
    --host 10.0.0.1 \
    --port 389 \
    --conn-protocol LDAP \
    --bind-dn "cn=replication manager,cn=config" \
    --bind-passwd "repl-secret-change-me" \
    --bind-method SIMPLE \
    --name "server2-to-server1"

# [Server 1] — initialize (push full DB to server2)
dsconf localhost repl-agmt init \
    --suffix "dc=example,dc=com" \
    "server1-to-server2"

# Wait ~30 seconds, then verify
dsconf localhost replication status --suffix "dc=example,dc=com"
```

---

## Phase 5: FreeRADIUS

### 5.1 Install and Configure

```bash
apt-get install -y freeradius freeradius-ldap freeradius-utils

# Deploy configs (via Ansible or copy from templates):
# - /etc/freeradius/3.0/mods-available/ldap
# - /etc/freeradius/3.0/sites-available/default
# - /etc/freeradius/3.0/clients.conf

# Enable modules and sites
ln -sf /etc/freeradius/3.0/mods-available/ldap  /etc/freeradius/3.0/mods-enabled/ldap
ln -sf /etc/freeradius/3.0/mods-available/eap    /etc/freeradius/3.0/mods-enabled/eap

# Generate EAP TLS certificate
cd /etc/freeradius/3.0/certs
openssl req -newkey rsa:2048 -nodes \
    -keyout server.key \
    -x509 -days 3650 -out server.crt \
    -subj "/CN=server1.local/O=Example/C=IN"
chown freerad:freerad server.key server.crt
chmod 640 server.key server.crt

# Start in debug mode first
freeradius -X 2>&1 | head -50

# Enable and start
systemctl enable --now freeradius
```

### 5.2 Test RADIUS Authentication

```bash
# Test with a user in the management group:
radtest admin1 adminpass 127.0.0.1 0 <radius_secret>
# Expected: Access-Accept with Tunnel-Private-Group-Id = "10"

# Test staff user:
radtest staff1 staffpass 127.0.0.1 0 <radius_secret>
# Expected: Access-Accept with Tunnel-Private-Group-Id = "20"

# Test wrong password:
radtest admin1 wrongpass 127.0.0.1 0 <radius_secret>
# Expected: Access-Reject

# View active sessions:
radwho -n
```

---

## Phase 6: keepalived and conntrackd

### 6.1 conntrackd

```bash
apt-get install -y conntrackd

# Deploy config from template
# /etc/conntrackd/conntrackd.conf

# iptables rules for conntrackd
iptables -t raw -A PREROUTING -i eth_sync -j NOTRACK
iptables -A INPUT -p udp --dport 3780 -i eth_sync -j ACCEPT
iptables -A OUTPUT -p udp --dport 3780 -o eth_sync -j ACCEPT

netfilter-persistent save

# Deploy primary-backup.sh
cp primary-backup.sh /etc/conntrackd/
chmod +x /etc/conntrackd/primary-backup.sh

# Start conntrackd
systemctl enable --now conntrackd

# Verify
conntrackd -C /etc/conntrackd/conntrackd.conf -s
```

### 6.2 keepalived

```bash
apt-get install -y keepalived

# Deploy /etc/keepalived/keepalived.conf from template
# (Different per server: priority 110/100, state MASTER/BACKUP)

# Allow VRRP
iptables -A INPUT -p 112 -j ACCEPT
iptables -A INPUT -i eth_sync -j ACCEPT
netfilter-persistent save

systemctl enable --now keepalived

# Verify VIP on server1:
ip addr show eth_lan | grep 192.168.1.1

# Watch VRRP logs:
journalctl -u keepalived -f
```

---

## Phase 7: WiFi / hostapd

### 7.1 VLAN Bridges

```bash
# Create VLAN bridges for hostapd dynamic VLAN assignment
/usr/local/sbin/vlan-bridges.sh

# Verify:
ip link show | grep brvlan
bridge link show
```

### 7.2 hostapd

```bash
apt-get install -y hostapd

# Deploy /etc/hostapd/hostapd.conf and /etc/hostapd/vlan.conf

# Set config path
echo 'DAEMON_CONF="/etc/hostapd/hostapd.conf"' >> /etc/default/hostapd

# Unmask (hostapd is masked by default on some distros)
systemctl unmask hostapd

# Test config
hostapd -d /etc/hostapd/hostapd.conf &
sleep 3
kill %1

# Enable and start
systemctl enable --now hostapd

# Monitor:
journalctl -u hostapd -f
```

---

## Phase 8: Logging and Monitoring

### 8.1 rsyslog Forward

```bash
# Deploy /etc/rsyslog.d/50-forward.conf from template
systemctl restart rsyslog

# Test:
logger -t test "Syslog forward test from $(hostname)"
# Check on syslog server that message arrived
```

### 8.2 Filebeat

```bash
# Add Elastic repo (see prerequisites section)
apt-get install -y filebeat

# Deploy /etc/filebeat/filebeat.yml from template
filebeat test config
filebeat test output

systemctl enable --now filebeat

# Monitor shipping:
journalctl -u filebeat -f
```

### 8.3 Prometheus Metrics Exporter

```bash
# Deploy and enable ovs-metrics-exporter timer
systemctl enable --now ovs-metrics-exporter.timer

# Force immediate run:
systemctl start ovs-metrics-exporter

# Verify data in pushgateway:
curl http://<pushgw>:9091/metrics | grep ovs_vlan
```

---

## Phase 9: Full Ansible Deployment

After completing manual verification above, deploy via Ansible for idempotent, reproducible configuration:

```bash
# Full deployment (one server at a time, serial: 1)
ansible-playbook -i ansible/inventory.yml ansible/site.yml -v

# Verify sync between servers
ansible-playbook -i ansible/inventory.yml ansible/playbooks/sync-check.yml

# Run failure scenario tests
ansible-playbook -i ansible/inventory.yml \
    ansible/playbooks/test-failure-scenarios.yml \
    --tags isp_failover,server_failover,radius_failover,bw_priority
```

---

## Phase 10: Post-Deployment Verification

```bash
# On both servers — run full health check:
cat > /usr/local/sbin/health-check.sh << 'EOF'
#!/bin/bash
echo "=== Health Check: $(hostname) at $(date) ==="

services="freeradius keepalived conntrackd openvswitch-switch hostapd dirsrv@localhost isp-monitor mgmt-bw-monitor"
for svc in $services; do
    state=$(systemctl is-active $svc 2>/dev/null)
    [ "$state" = "active" ] && echo "[OK]   $svc" || echo "[FAIL] $svc: $state"
done

echo ""
echo "--- VIP Status ---"
ip addr show | grep 192.168.1.1 && echo "VIP: PRESENT (MASTER)" || echo "VIP: absent (BACKUP)"

echo ""
echo "--- Conntrack Sessions ---"
conntrack -L 2>/dev/null | wc -l

echo ""
echo "--- ISP Links ---"
for i in 1 2 3 4 5; do
    STATE=$(ip link show eth_isp${i} 2>/dev/null | grep -c 'state UP' || echo 0)
    [ "$STATE" -ge 1 ] && echo "[UP]   eth_isp${i}" || echo "[DOWN] eth_isp${i}"
done

echo ""
echo "--- LDAP Replication ---"
dsconf localhost replication status --suffix "dc=example,dc=com" 2>/dev/null | grep -E 'Status|lag'

echo ""
echo "--- OVS Queues ---"
ovs-vsctl list queue | grep -c "other-config" | xargs echo "Queue count:"
EOF
chmod +x /usr/local/sbin/health-check.sh
/usr/local/sbin/health-check.sh
```

---

## Appendix: Useful Diagnostic Commands

```bash
# RADIUS diagnostics
freeradius -X                           # Debug mode (stop service first)
radtest user pass 127.0.0.1 0 secret   # Test auth
radwho -n                              # Active sessions
radlast                                # Session history
cat /var/log/freeradius/radius.log     # RADIUS log

# LDAP diagnostics
ldapsearch -H ldap://localhost -D "cn=Directory Manager" -W \
    -b "dc=example,dc=com" "(uid=admin1)"
dsconf localhost replication status --suffix "dc=example,dc=com"
dsconf localhost repl-agmt status --suffix "dc=example,dc=com" <agmt-name>

# OVS diagnostics
ovs-vsctl show                         # Full OVS config
ovs-ofctl dump-flows br-wan           # All flow rules
ovs-vsctl list queue                   # Queue configs
ovs-ofctl dump-aggregate br-wan "dl_vlan=10"  # VLAN 10 stats

# keepalived diagnostics
journalctl -u keepalived -f
ip addr show eth_lan | grep 192.168.1.1

# conntrackd diagnostics
conntrackd -C /etc/conntrackd/conntrackd.conf -s
conntrack -L | head
conntrack -L | wc -l

# Bond diagnostics
cat /proc/net/bonding/bond0
ethtool bond0

# iptables diagnostics
iptables -L -n -v --line-numbers
iptables -t nat -L -n -v
iptables -t raw -L -n -v

# ISP routing diagnostics
ip route show
ip route show table 101
ip rule show
for i in 1 2 3 4 5; do ping -c1 -W2 -I eth_isp${i} 8.8.8.8 && echo "ISP${i}: OK" || echo "ISP${i}: FAIL"; done
```
