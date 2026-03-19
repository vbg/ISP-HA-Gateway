# Dual-ISP HA Gateway — Test Cases Document

**This document covers all acceptance test cases with manual procedures, expected results, and Ansible automation. Run `test-failure-scenarios.yml` for automated testing of all HA scenarios.**

---

## How to Run Tests

```bash
# All scenarios at once:
ansible-playbook -i ansible/inventory.yml \
    ansible/playbooks/test-failure-scenarios.yml -v

# Specific scenario:
ansible-playbook -i ansible/inventory.yml \
    ansible/playbooks/test-failure-scenarios.yml \
    --tags server_failover -v

# Available tags:
#   isp_failover      switch_failover    server_failover
#   radius_failover   ldap_failover      conntrack_sync
#   bw_priority       full_recovery
```

---

## Test Results Tracking Sheet

| TC | Test Case | Date | Tester | Result | Notes |
|----|-----------|------|--------|--------|-------|
| TC-001 | Multi-ISP routing normal | | | ☐ PASS / ☐ FAIL | |
| TC-002 | ISP failover | | | ☐ PASS / ☐ FAIL | |
| TC-003 | Bond NIC failover | | | ☐ PASS / ☐ FAIL | |
| TC-004 | VRRP server failover | | | ☐ PASS / ☐ FAIL | |
| TC-005 | WiFi auth — success | | | ☐ PASS / ☐ FAIL | |
| TC-006 | WiFi auth — RADIUS failover | | | ☐ PASS / ☐ FAIL | |
| TC-007 | LDAP MM replication | | | ☐ PASS / ☐ FAIL | |
| TC-008 | LDAP failover | | | ☐ PASS / ☐ FAIL | |
| TC-009 | QoS management priority | | | ☐ PASS / ☐ FAIL | |
| TC-010 | QoS survival after restart | | | ☐ PASS / ☐ FAIL | |
| TC-011 | End-to-end client journey | | | ☐ PASS / ☐ FAIL | |
| TC-012 | Ansible idempotency | | | ☐ PASS / ☐ FAIL | |
| TC-013 | Log delivery to OpenSearch | | | ☐ PASS / ☐ FAIL | |
| TC-014 | ISP speed report percentiles | | | ☐ PASS / ☐ FAIL | |

---

## TC-001: Multi-ISP Routing — Normal Operation

**Ansible tag:** (manual only)  
**Priority:** Critical

### Manual Procedure

```bash
# On server1 — verify routing tables
ip route show
ip route show | grep ecmp   # Should show nexthops for all 5 ISPs

for i in 1 2 3 4 5; do
    echo -n "ISP${i}: "
    ping -c1 -W2 -I eth_isp${i} 8.8.8.8 &>/dev/null \
        && echo "PASS" || echo "FAIL"
done

# Check all 5 tables populated
for i in 1 2 3 4 5; do
    echo "Table 10${i}:"
    ip route show table 10${i}
done
```

### Pass Criteria
- 5 routing tables (101–105) each contain a default route.
- ECMP default route present.
- All 5 ISP interfaces reach 8.8.8.8.

---

## TC-002: ISP Failover

**Ansible tag:** `isp_failover`

### Manual Procedure

```bash
# Record baseline
ip route show default > /tmp/routes_before.txt

# Simulate ISP1 failure
ip link set eth_isp1 down
echo "ISP1 brought down at $(date)"

# Wait for detection (up to 20 seconds)
sleep 20

# Verify ISP1 removed from ECMP
ip route show default
# eth_isp1 should NOT appear in nexthops

# Verify internet still reachable
ping -c5 -W5 8.8.8.8
curl -s --interface eth_isp2 https://ifconfig.me

# Restore
ip link set eth_isp1 up
echo "ISP1 restored at $(date)"
sleep 35

# Verify ISP1 back in routing
ip route show default
# eth_isp1 should reappear
```

### Automated Test Playbook

```yaml
# Inline task for reference — full version in test-failure-scenarios.yml
- name: ISP Failover Test
  hosts: server1
  become: yes
  tasks:
    - name: Take eth_isp1 down
      command: ip link set eth_isp1 down

    - name: Wait for detection
      pause:
        seconds: 20

    - name: Check default route has no eth_isp1
      command: ip route show default
      register: route_check
      failed_when: "'eth_isp1' in route_check.stdout"

    - name: Verify internet reachable
      command: ping -c3 -W5 8.8.8.8
      register: internet_check

    - name: Restore ISP1
      command: ip link set eth_isp1 up

    - name: Wait for recovery
      pause:
        seconds: 35

    - name: Verify ISP1 route restored
      command: ip route show table 101
      register: restore_check
      failed_when: restore_check.stdout == ''

    - name: Result
      debug:
        msg: "ISP failover: PASS. Internet maintained: {{ 'YES' if internet_check.rc == 0 else 'NO' }}"
```

### Pass Criteria
- Default route removes eth_isp1 within 15 s.
- Internet reachable throughout.
- ISP1 restored within 30 s of link recovery.

---

## TC-003: Bond NIC Failover

**Ansible tag:** `switch_failover`

### Manual Procedure

```bash
# Get current active slave
ACTIVE=$(cat /sys/class/net/bond0/bonding/active_slave)
echo "Current active slave: $ACTIVE"

# Record time
START=$(date +%s%N)

# Bring down active NIC
ip link set $ACTIVE down

# Check how quickly bond moves
for i in $(seq 1 10); do
    NEW_ACTIVE=$(cat /sys/class/net/bond0/bonding/active_slave 2>/dev/null)
    [ "$NEW_ACTIVE" != "$ACTIVE" ] && {
        END=$(date +%s%N)
        echo "Failover detected in $(( (END - START) / 1000000 )) ms"
        echo "New active slave: $NEW_ACTIVE"
        break
    }
    sleep 0.1
done

# Test sync reachability
ping -c3 -W2 10.0.0.2 && echo "Sync interface: REACHABLE" || echo "Sync interface: UNREACHABLE"

# Restore
ip link set $ACTIVE up
sleep 2
echo "Final active slave: $(cat /sys/class/net/bond0/bonding/active_slave)"
```

### Pass Criteria
- Bond failover completes within 300 ms.
- Sync interface (10.0.0.2) remains reachable.
- Active slave changes to the other NIC.

---

## TC-004: VRRP Server Failover

**Ansible tag:** `server_failover`

### Manual Procedure

```bash
# PRE-TEST: From a client, establish a TCP session via VIP
ssh testuser@192.168.1.1 "while true; do echo $(date); sleep 1; done" &
SSH_PID=$!

# Verify server1 holds VIP
ssh server1 "ip addr show | grep 192.168.1.1"
S1_SESSIONS=$(ssh server1 "conntrack -L 2>/dev/null | wc -l")

# Stop keepalived on server1
ssh server1 "systemctl stop keepalived"
FAILOVER_START=$(date +%s)

# Poll server2 for VIP
while true; do
    if ssh server2 "ip addr show | grep 192.168.1.1" &>/dev/null; then
        FAILOVER_END=$(date +%s)
        echo "VIP migrated to server2 in $(( FAILOVER_END - FAILOVER_START )) seconds"
        break
    fi
    sleep 0.5
done

# Check session count on server2
S2_SESSIONS=$(ssh server2 "conntrack -L 2>/dev/null | wc -l")
echo "Sessions before: $S1_SESSIONS  After on server2: $S2_SESSIONS"

# Verify SSH session is still alive (may have had 1-2s stall)
wait $SSH_PID 2>/dev/null || echo "SSH session terminated (check manually)"

# Restore server1 (should come up as BACKUP with nopreempt)
ssh server1 "systemctl start keepalived"
sleep 5
ssh server1 "ip addr show | grep 192.168.1.1" \
    && echo "FAIL: server1 reclaimed VIP (nopreempt should prevent this)" \
    || echo "PASS: server1 is BACKUP — VIP stays on server2"
```

### Pass Criteria
- VIP migrates to server2 within 3 seconds.
- conntrack sessions on server2 within 5% of server1's pre-failover count.
- Existing TCP session survives (max 2 s stall, no drop).
- After server1 restarts, VIP remains on server2 (nopreempt).

---

## TC-005: WiFi Authentication — Successful Login

**Ansible tag:** (manual only — requires physical AP)

### Manual Procedure

```bash
# Test RADIUS response with VLAN attributes
# Management user (expect VLAN 10)
radtest -x admin1 adminpass 127.0.0.1 0 <radius_secret> 2>&1 | \
    grep -E 'Access-Accept|Tunnel-Private-Group|Class'

# Staff user (expect VLAN 20)
radtest -x staff1 staffpass 127.0.0.1 0 <radius_secret> 2>&1 | \
    grep -E 'Access-Accept|Tunnel-Private-Group|Class'

# Guest user (expect VLAN 30)
radtest -x guest1 guestpass 127.0.0.1 0 <radius_secret> 2>&1 | \
    grep -E 'Access-Accept|Tunnel-Private-Group|Class'

# From the AP side — verify VLAN tag on client frame:
# (requires physical WiFi client association)
tcpdump -i brvlan10 -n host <client_ip> -c 10

# Check accounting
radlast admin1
```

### Expected RADIUS Response

```
Access-Accept
    Tunnel-Type = VLAN
    Tunnel-Medium-Type = IEEE-802
    Tunnel-Private-Group-Id = "10"
    Class = "management"
```

### Pass Criteria
- Access-Accept for valid credentials.
- Correct VLAN ID per LDAP group.
- Class attribute matches group name.
- Session appears in radlastb with login time.

---

## TC-006: RADIUS Primary Failover

**Ansible tag:** `radius_failover`

### Manual Procedure

```bash
# Stop primary RADIUS
ssh server1 "systemctl stop freeradius"
echo "FreeRADIUS stopped on server1 at $(date)"

# Test auth via server2 (simulates AP retry)
sleep 8   # Wait for AP retry timeout

radtest -x admin1 adminpass <server2_ip> 0 <radius_secret> 2>&1 | \
    grep -E 'Access-Accept|Access-Reject|Error'

# Check server2 RADIUS log
ssh server2 "tail -20 /var/log/freeradius/radius.log"

# Restore
ssh server1 "systemctl start freeradius"
echo "FreeRADIUS restored on server1 at $(date)"

# Verify both running
for srv in server1 server2; do
    ssh $srv "systemctl is-active freeradius" | xargs echo "$srv RADIUS:"
done
```

### Pass Criteria
- Auth succeeds against server2 within 10 seconds of primary failure.
- Log entry on server2 confirms auth request handled there.
- Service restores normally after primary comes back up.

---

## TC-007: LDAP Master-Master Replication

**Ansible tag:** `ldap_failover` (partial — replication check included)

### Manual Procedure

```bash
# Add user on server1
ldapadd -H ldap://10.0.0.1 -D "cn=Directory Manager" -W << 'EOF'
dn: uid=repl-test,ou=users,dc=example,dc=com
objectClass: inetOrgPerson
uid: repl-test
cn: Replication Test User
sn: Test
userPassword: testpass
EOF

echo "User created on server1 at $(date)"

# Wait for replication
sleep 15

# Verify on server2
ldapsearch -H ldap://10.0.0.2 -D "cn=Directory Manager" -W \
    -b "ou=users,dc=example,dc=com" "(uid=repl-test)" cn uid \
    | grep -E 'dn:|cn:|uid:'

# Test reverse (add on server2, verify on server1)
ldapadd -H ldap://10.0.0.2 -D "cn=Directory Manager" -W << 'EOF'
dn: uid=repl-test2,ou=users,dc=example,dc=com
objectClass: inetOrgPerson
uid: repl-test2
cn: Replication Test 2
sn: Test2
userPassword: testpass
EOF

sleep 15

ldapsearch -H ldap://10.0.0.1 -D "cn=Directory Manager" -W \
    -b "ou=users,dc=example,dc=com" "(uid=repl-test2)" dn

# Check replication status
dsconf localhost replication status --suffix "dc=example,dc=com"

# Cleanup
ldapdelete -H ldap://10.0.0.1 -D "cn=Directory Manager" -W \
    "uid=repl-test,ou=users,dc=example,dc=com"
ldapdelete -H ldap://10.0.0.2 -D "cn=Directory Manager" -W \
    "uid=repl-test2,ou=users,dc=example,dc=com"
```

### Pass Criteria
- Object created on server1 appears on server2 within 60 seconds.
- Object created on server2 appears on server1 within 60 seconds.
- Replication status shows "In Synchronization".
- Deletion propagates within 60 seconds.

---

## TC-008: LDAP Failover

**Ansible tag:** `ldap_failover`

### Manual Procedure

```bash
# Stop LDAP on server1
ssh server1 "systemctl stop dirsrv@localhost"
echo "389ds stopped on server1 at $(date)"

# Test RADIUS auth (will fail locally, AP retries server2)
radtest -x admin1 adminpass <server2_ip> 0 <radius_secret> 2>&1 | head -5

# Direct LDAP on server2 still works
ldapsearch -H ldap://10.0.0.2 -D "cn=Directory Manager" -W \
    -b "dc=example,dc=com" "(uid=admin1)" cn

# Restore
ssh server1 "systemctl start dirsrv@localhost"
echo "389ds restored on server1 at $(date)"

# Wait for replication resync
sleep 30
dsconf localhost replication status --suffix "dc=example,dc=com"
```

---

## TC-009: QoS Bandwidth Priority

**Ansible tag:** `bw_priority`

### Manual Procedure (requires iperf3 server on internet or LAN)

```bash
# Verify queue configuration
ovs-vsctl list queue | grep -E 'min-rate|max-rate|priority'

# Check mgmt-bw-monitor is running
systemctl is-active mgmt-bw-monitor

# View current OVS flows
ovs-ofctl dump-flows br-wan | grep -E 'vlan|queue'

# Simulate management traffic and watch ceiling adjustment
# (Run iperf3 from a VLAN 10 client, observe mgmt-bw-monitor log)
journalctl -u mgmt-bw-monitor -f &
MON_PID=$!

# Verify staff queue ceiling before and after management activity
CEIL_BEFORE=$(ovs-vsctl list queue | grep -A5 "priority.*2" | grep max-rate)
echo "Staff ceiling before: $CEIL_BEFORE"

# [Trigger management traffic on VLAN 10 from a test client]
sleep 10

CEIL_AFTER=$(ovs-vsctl list queue | grep -A5 "priority.*2" | grep max-rate)
echo "Staff ceiling after mgmt active: $CEIL_AFTER"

kill $MON_PID

# Expected output:
# Staff ceiling before: max-rate=80000000
# Staff ceiling after : max-rate=30000000
```

### Pass Criteria
- Management queue: min-rate=50000000, max-rate=100000000, priority=1.
- Staff ceiling drops from 80 M to 30 M within 5 seconds of management activity.
- Guest queue: max-rate=20000000 (unchanged).

---

## TC-010: QoS Persistence After Restart

**Ansible tag:** (manual only)

```bash
# Restart OVS
systemctl restart openvswitch-switch
sleep 5

# OVS state is cleared on restart — QoS setup service should re-apply
systemctl start ovs-qos-setup
sleep 3

# Verify queues restored
QUEUE_COUNT=$(ovs-vsctl list queue | grep -c "other-config")
echo "Queue count: $QUEUE_COUNT (expected 3)"

# Verify flows restored
FLOW_COUNT=$(ovs-ofctl dump-flows br-wan | grep -c "dl_vlan")
echo "VLAN flows: $FLOW_COUNT (expected 3)"

[ $QUEUE_COUNT -eq 3 ] && [ $FLOW_COUNT -eq 3 ] \
    && echo "PASS" || echo "FAIL"
```

---

## TC-011: End-to-End Client Journey

**Ansible tag:** (manual only — requires physical client)

### Procedure

1. **Association:** Connect WiFi client to `CorpNet` SSID using management user credentials (`admin1` / `adminpass`) with EAP-PEAP.

2. **VLAN check:**
   ```bash
   # On the client:
   ip addr show | grep "192.168"   # Should be in VLAN 10 subnet

   # On server:
   tcpdump -i brvlan10 -n -c 5
   ```

3. **Session visible:**
   ```bash
   radwho -n | grep admin1
   ```

4. **Bandwidth test:**
   ```bash
   # On client:
   iperf3 -c <iperf_server> -t 30
   # Throughput should be >= 45 Mbps (min-rate 50M guarantee, 90% tolerance)
   ```

5. **Disconnect client.**

6. **Session history:**
   ```bash
   radlast admin1
   # Should show: login time, logout time, duration, bytes in/out
   ```

7. **OpenSearch:**
   ```bash
   curl -s "http://<opensearch>:9200/gateway-logs-radius-*/_search" \
       -H 'Content-Type: application/json' \
       -d '{"query":{"match":{"User-Name":"admin1"}}}' | jq '.hits.hits[0]._source'
   ```

### Pass Criteria
- Client IP in correct VLAN subnet.
- Throughput ≥ 45 Mbps.
- Session in `radwho` during session.
- `radlast` shows login + logout with timestamps and byte counts.
- Event in OpenSearch within 60 seconds.

---

## TC-012: Ansible Idempotency

```bash
# First run
ansible-playbook -i ansible/inventory.yml ansible/site.yml

# Second run — must show changed=0, failed=0
ansible-playbook -i ansible/inventory.yml ansible/site.yml \
    | grep -E 'changed|failed|ok'

# Expected:
# PLAY RECAP: server1: ok=N changed=0 unreachable=0 failed=0
# PLAY RECAP: server2: ok=N changed=0 unreachable=0 failed=0
```

---

## TC-013: Log Delivery to OpenSearch

```bash
# Generate a RADIUS auth event
radtest testloguser testpass 127.0.0.1 0 <radius_secret>

# Wait for shipping (up to 60 seconds)
sleep 60

# Query OpenSearch
INDEX="gateway-logs-radius-$(date +%Y.%m.%d)"
curl -s "http://<opensearch>:9200/${INDEX}/_search?q=testloguser&size=1" \
    | jq '{
        timestamp: .hits.hits[0]._source.timestamp,
        host: .hits.hits[0]._source.host,
        user: .hits.hits[0]._source["User-Name"]
      }'

# Also verify VRRP events
curl -s "http://<opensearch>:9200/gateway-logs-kernel-*/_search?q=vrrp&size=3" \
    | jq '.hits.hits[]._source | {timestamp, host, msg}'
```

### Pass Criteria
- Auth event appears in OpenSearch within 60 s.
- Event contains `timestamp`, `host`, `server` fields.
- ISP monitor events in `gateway-logs-isp_monitor-*` index.

---

## TC-014: ISP Link Speed Report

```bash
# Check pushgateway has data
curl -s http://<pushgw>:9091/metrics | grep -E 'isp_(rx|tx)_bytes_total'

# Prometheus query to verify percentiles are computable
# (Requires 24h of data — run after 24h of operation)
# In Grafana or via API:
# p99: histogram_quantile(0.99, rate(isp_rx_bytes_total[1h]))
# p95: histogram_quantile(0.95, rate(isp_rx_bytes_total[1h]))
# p90: histogram_quantile(0.90, rate(isp_rx_bytes_total[1h]))

# Simpler gauge approach — check ISP link up/down metric:
curl -s http://<pushgw>:9091/metrics | grep isp_link_up
# Expected: 5 lines showing isp_link_up=1 for all ISPs
```

---

## Appendix: Continuous Monitoring Test (Optional)

Deploy this cron to test failover daily at 3 AM:

```bash
# /etc/cron.d/ha-selftest
0 3 * * * root /usr/local/sbin/ha-selftest.sh >> /var/log/ha-selftest.log 2>&1
```

```bash
cat > /usr/local/sbin/ha-selftest.sh << 'EOF'
#!/bin/bash
# Nightly automated HA self-test
LOG_TAG="ha-selftest"
log() { logger -t $LOG_TAG -p local0.info "$*"; }

log "Starting nightly HA self-test"

# Test 1: All ISP links up
ISPS_DOWN=0
for i in 1 2 3 4 5; do
    ip link show eth_isp${i} | grep -q 'state UP' || ISPS_DOWN=$((ISPS_DOWN+1))
done
[ $ISPS_DOWN -eq 0 ] \
    && log "PASS: All ISP links UP" \
    || log "WARN: ${ISPS_DOWN} ISP(s) DOWN"

# Test 2: RADIUS responds
radtest pinguser pingpass 127.0.0.1 0 <radius_secret> &>/dev/null \
    && log "PASS: RADIUS responding" \
    || log "FAIL: RADIUS not responding"

# Test 3: LDAP replication in sync
dsconf localhost replication status --suffix "dc=example,dc=com" 2>/dev/null \
    | grep -q "In Synchronization" \
    && log "PASS: LDAP replication in sync" \
    || log "WARN: LDAP replication may be lagging"

# Test 4: conntrackd running and syncing
conntrackd -C /etc/conntrackd/conntrackd.conf -s &>/dev/null \
    && log "PASS: conntrackd operational" \
    || log "FAIL: conntrackd not responding"

# Test 5: OVS queues present
QUEUE_COUNT=$(ovs-vsctl list queue 2>/dev/null | grep -c "other-config")
[ $QUEUE_COUNT -ge 3 ] \
    && log "PASS: OVS queues configured ($QUEUE_COUNT found)" \
    || log "FAIL: OVS queues missing ($QUEUE_COUNT found)"

log "Nightly HA self-test complete"
EOF
chmod +x /usr/local/sbin/ha-selftest.sh
```
