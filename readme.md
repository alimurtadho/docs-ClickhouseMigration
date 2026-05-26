# ClickHouse Site-to-Site Migration & LTS Upgrade

> **Proof-of-Concept**: Cross-datacenter ClickHouse replication + rolling LTS upgrade (25.3 → 25.8) with **zero full-cluster downtime**

---

## Overview

This project documents a complete ClickHouse infrastructure migration and upgrade covering three phases:

| Phase | Scope | Result |
|-------|-------|--------|
| **1 — Replication Slave** | Deploy JK3 datacenter as live replication slave of GCP source cluster | ✅ Complete |
| **2 — LTS Upgrade** | Rolling upgrade all nodes from v25.3 → v25.8.21.7 LTS | ✅ POC Validated |
| **3 — Keeper Migration** | Migrate Keeper coordination from source DC to destination DC | ✅ POC Validated |

**Tech stack**: ClickHouse 25.8 LTS · ClickHouse Keeper · ch-proxy · Docker Compose

---

## The Problem

Production ClickHouse cluster ran on **v25.3 (Feature Release)** at a single GCP datacenter — no disaster recovery, no failover. Support window ends Q3 2026.

Goals:
1. Establish a live replication slave at a second datacenter (JK3) for DR readiness
2. Upgrade the cluster to **v25.8 LTS** (12+ month support window)
3. Migrate Keeper coordination to the new DC for full DC independence
4. All of the above with **zero full-cluster downtime**

---

## Architecture

### Phase 1: Cross-Site Replication

```
┌─────────────────────────────────────────────────────────────┐
│                    GCP Site (Source)                        │
│                                                             │
│  ┌──────────────────┐  ┌──────────────────┐                │
│  │  clickhouse-01   │  │  clickhouse-02   │                │
│  │  <SOURCE_NODE1>  │  │  <SOURCE_NODE2>  │                │
│  │  TCP    :9000    │  │  TCP    :9000    │                │
│  │  IS     :9009    │  │  IS     :9009    │                │
│  │  keeper-01 :9181 │  │  keeper-02 :9181 │                │
│  └────────┬─────────┘  └────────┬─────────┘                │
│           │                     │                           │
│  ┌────────▼─────────────────────▼──────────────┐           │
│  │  keeper-03 (tiebreaker) + ch-proxy :9080     │           │
│  └─────────────────────────────────────────────┘           │
└────────────────────────┬────────────────────────────────────┘
                         │  interserver replication :9009
┌────────────────────────▼────────────────────────────────────┐
│                    JK3 Site (Destination)                   │
│                                                             │
│  ┌──────────────────┐  ┌──────────────────┐                │
│  │  clickhouse-03   │  │  clickhouse-04   │                │
│  │  <DC_NODE1>      │  │  <DC_NODE2>      │                │
│  │  TCP    :9000    │  │  TCP    :9000    │                │
│  └──────────────────┘  └──────────────────┘                │
│                                                             │
│  keeper-jk3-01/02/03 (3-node Raft quorum)                  │
│  ch-proxy :9080                                            │
│                                                             │
│  cluster_1S_2R: 1 shard, 4 replicas (2 GCP + 2 JK3)       │
└─────────────────────────────────────────────────────────────┘
```

### Phase 2: Rolling LTS Upgrade Strategy

```
Phase A — CH Keeper (rolling, zero downtime):
  [follower-1] → verify quorum → [follower-2] → verify → [leader/tiebreaker]
  Raft majority (2/3) maintained throughout

Phase B — CH Server (rolling, ~20s per node):
  [clickhouse-04] → verify ping + replication → [clickhouse-03]
  ch-proxy health-checks every 5s, routes around the restarting node
```

### Phase 3: Keeper Migration (Direct Cutover)

```
Before:  CH-03/04 → GCP keeper quorum (source DC)
After:   CH-03/04 → JK3 keeper quorum (destination DC)

New quorum: keeper-04 + keeper-05 + keeper-06 (tiebreaker)
Downtime:   ~30s per CH node (force-recreate)
```

---

## POC Environment

All scenarios were validated on an isolated 6-VM test environment before any production touch:

```
Source VMs (simulating GCP):
  <POC_SOURCE_CH01>   →  clickhouse-01 + keeper-01
  <POC_SOURCE_CH02>   →  clickhouse-02 + keeper-02 + ch-proxy
  <POC_SOURCE_KPR3>   →  keeper-03 (tiebreaker)

Target VMs (simulating JK3):
  <POC_TARGET_CH03>   →  clickhouse-03 + keeper-04
  <POC_TARGET_CH04>   →  clickhouse-04 + keeper-05
  <POC_TARGET_PROXY>  →  keeper-06 (tiebreaker) + ch-proxy
```

> IP addresses and credentials are redacted. See internal documentation for deployment specifics.

---

## Step-by-Step: Phase 1 — Replication Slave Setup

### Pre-flight Checks

```bash
# From destination VMs — verify connectivity to source
for ip in <SOURCE_NODE1> <SOURCE_NODE2> <SOURCE_KEEPER3>; do
  echo -n "$ip → "
  ping -c1 -W2 $ip > /dev/null 2>&1 && echo "REACHABLE" || echo "UNREACHABLE"
done

# Keeper health
for hp in <SOURCE_NODE1>:9181 <SOURCE_NODE2>:9181 <SOURCE_KEEPER3>:9181; do
  h=${hp%%:*}; p=${hp##*:}
  echo -n "keeper $hp → "
  bash -c "echo ruok | timeout 3 nc $h $p 2>/dev/null || echo UNREACHABLE"
done
# Expected: all "imok"

# Interserver port reachable
nc -zv <SOURCE_NODE1> 9009
nc -zv <SOURCE_NODE2> 9009
```

### Update Source Cluster Config

Add destination nodes to `cluster.xml` on all source nodes:

```xml
<clickhouse>
  <remote_servers>
    <cluster_1S_2R>
      <shard>
        <replica>
          <host>clickhouse-01</host><port>9000</port>
        </replica>
        <replica>
          <host>clickhouse-02</host><port>9000</port>
        </replica>
        <!-- Phase 1: Add destination replicas -->
        <replica>
          <host>clickhouse-03</host><port>9000</port>
        </replica>
        <replica>
          <host>clickhouse-04</host><port>9000</port>
        </replica>
      </shard>
    </cluster_1S_2R>
  </remote_servers>
</clickhouse>
```

Reload without restart:
```sql
SYSTEM RELOAD CONFIG;
```

### Deploy Destination Nodes

```bash
# On each destination VM
docker compose up -d clickhouse-03   # or clickhouse-04

# Restore replica metadata
clickhouse-client -q "
  SELECT 'SYSTEM RESTORE REPLICA ' || database || '.' || name
  FROM system.tables
  WHERE engine LIKE 'Replicated%'
  FORMAT TSV
" | while read q; do clickhouse-client -q "$q"; done
```

### Verify Replication

```sql
-- Should show 4 replicas, queue_size = 0
SELECT table, active_replicas, total_replicas, queue_size
FROM system.replicas
WHERE queue_size > 0;
-- Expected: empty result
```

---

## Step-by-Step: Phase 2 — Rolling LTS Upgrade

### Pre-upgrade Validation

```sql
-- 1. No replication lag
SELECT table, queue_size FROM system.replicas WHERE queue_size > 0;

-- 2. All replicas active
SELECT table, active_replicas, total_replicas FROM system.replicas
WHERE active_replicas < total_replicas;

-- 3. Keeper quorum healthy
-- Run on keeper node:
echo mntr | nc 127.0.0.1 9181 | grep -E "zk_server_state|zk_synced_followers"
-- Expected: zk_synced_followers 2
```

### Upgrade Keeper Node (repeat per node)

```bash
cd /opt/clickhouse-keeper-XX

# Backup
cp docker-compose.yml docker-compose.yml.bak.$(date +%Y%m%d)

# Apply LTS compose (pre-prepared with image: clickhouse/clickhouse-keeper:25.8.21.7-alpine)
cp docker-compose-lts.yml docker-compose.yml
docker compose pull
docker compose up -d --force-recreate

# Verify — wait 15s for rejoin
sleep 15
docker exec clickhouse-keeper-XX sh -c "echo mntr | nc 127.0.0.1 9181" \
  | grep -E "zk_server_state|zk_synced_followers"
# zk_server_state     follower   ← or leader if last node
# zk_synced_followers 2          ← must be 2
```

### Upgrade CH Server Node (repeat per node)

```bash
cd /opt/clickhouse-XX

# Backup
cp docker-compose.yml docker-compose.yml.bak.$(date +%Y%m%d)

# Apply LTS compose (pre-prepared with image: clickhouse/clickhouse-server:25.8.21.7-alpine)
cp docker-compose-lts.yml docker-compose.yml
docker compose pull
docker compose up -d --force-recreate clickhouse-XX

# Verify (restart typically takes 14-20s)
sleep 20
curl -s http://<NODE_IP>:8123/ping             # → Ok.
docker exec clickhouse-XX clickhouse-client -q "SELECT version()"  # → 25.8.21.7

# Verify replication caught up
clickhouse-client -q "SELECT table, queue_size FROM system.replicas WHERE queue_size > 0"
# Expected: empty
```

### Rollback (if needed)

```bash
cd /opt/clickhouse-XX
cp docker-compose.yml.bak.YYYYMMDD docker-compose.yml
docker compose up -d --force-recreate clickhouse-XX
# Back to 25.3 in < 60 seconds. Data on disk is untouched.
```

---

## Step-by-Step: Phase 3 — Keeper Migration (Direct Cutover)

### Deploy New Keeper Quorum

```bash
# Step 1: keeper-06 (tiebreaker VM)
docker compose -f /opt/clickhouse-keeper-06/docker-compose.yml up -d

# Step 2: keeper-04 (co-located with clickhouse-03)
docker compose -f /opt/clickhouse-keeper-04/docker-compose.yml up -d

# Step 3: keeper-05 (co-located with clickhouse-04)
docker compose -f /opt/clickhouse-keeper-05/docker-compose.yml up -d

# Step 4: Verify 3-node quorum
echo mntr | nc <DC_KEEPER_LEADER_IP> 9181 | grep -E "zk_server_state|zk_synced_followers"
# Expected: zk_synced_followers 2
```

### Keeper Config (destination-only quorum)

```xml
<keeper_server>
  <server_id>4</server_id>
  <raft_configuration>
    <server>
      <id>4</id><hostname><DC_NODE1></hostname><port>9235</port>
    </server>
    <server>
      <id>5</id><hostname><DC_NODE2></hostname><port>9234</port>
    </server>
    <server>
      <id>6</id><hostname><DC_PROXY></hostname><port>9234</port>
    </server>
  </raft_configuration>
</keeper_server>
```

### Cutover CH Nodes

```bash
# VM clickhouse-03
cd /opt/clickhouse-03
cp docker-compose.yml docker-compose.yml.bak
cp docker-compose-phase3.yml docker-compose.yml
docker compose up -d --force-recreate clickhouse-03

# VM clickhouse-04
cd /opt/clickhouse-04
cp docker-compose.yml docker-compose.yml.bak
cp docker-compose-phase3.yml docker-compose.yml
docker compose up -d --force-recreate clickhouse-04
```

### Post-cutover Restore & Validate

```bash
# Restore replica metadata on both CH nodes
clickhouse-client -q "
  SELECT 'SYSTEM RESTORE REPLICA ' || database || '.' || name
  FROM system.tables WHERE engine LIKE 'Replicated%' FORMAT TSV
" | while read q; do clickhouse-client -q "$q"; done

# Validate
echo mntr | nc <DC_NODE2> 9181 | grep zk_synced_followers   # → 2
curl -s http://<DC_NODE1>:8123/ping                          # → Ok.
curl -s http://<DC_NODE2>:8123/ping                          # → Ok.

# ch-proxy load balancing
curl -s "http://<DC_PROXY>:9080/?query=SELECT+hostName()" \
  -H "X-ClickHouse-User: default" -H "X-ClickHouse-Key: <PASSWORD>"
# → clickhouse-03 or clickhouse-04 (round-robin)

# Replication health
clickhouse-client -q "SELECT table, active_replicas, queue_size FROM system.replicas WHERE queue_size > 0"
# Expected: empty
```

---

## Critical Findings & Lessons Learned

### 1. Docker Hub Tag Format for ClickHouse LTS

**Wrong** (tag does not exist):
```
clickhouse/clickhouse-server:25.8.18.1-lts-alpine
```

**Correct** (no `-lts` suffix):
```
clickhouse/clickhouse-server:25.8.21.7-alpine
```

ClickHouse uses "LTS" as a **release series label**, not a Docker image tag suffix. Always verify available tags before planning:

```bash
curl -s "https://hub.docker.com/v2/repositories/clickhouse/clickhouse-server/tags/?name=25.8&page_size=20" \
  | grep -oP '"name":"[^"]*"' | sort
```

### 2. `--force-recreate` Is Safe for Volume-Mounted Data

Only the container is recreated. Named Docker volumes are untouched. Data on disk survives in both upgrade and rollback directions.

### 3. Rolling Upgrade Order Matters

Upgrade Keeper (coordination layer) **before** CH Server (compute layer). CH 25.8 can connect to Keeper 25.3 (backward compatible), but having Keeper already at 25.8 avoids protocol edge cases.

### 4. NuRaft Follower Connects Outbound to Leader

Raft followers establish connections **to** the leader, not the other way around. If inbound firewall to a follower's raft port is blocked, quorum can still function as long as the follower can reach the leader outbound.

### 5. ch-proxy Volume Mount Path

Image `tacyuuhon/clickhouse-chproxy` reads config from `/opt/config.yml`, not `/config.yml`. Mount path must match, otherwise the container enters a crash loop.

### 6. Syntax Change in ClickHouse 25.x

```sql
-- Old (ClickHouse < 25.x)
SYSTEM STOP REPLICATION;

-- New (ClickHouse 25.x+)
SYSTEM STOP REPLICATION QUEUES;
```

### 7. Direct Cutover vs 6-Node Expansion

| Approach | Pros | Cons |
|----------|------|------|
| **Direct Cutover** ✅ | Simple, fast, predictable downtime | Brief CH restart needed |
| 6-Node Expansion | Zero-downtime Keeper migration | 4× more config changes, more failure points |

For most workloads, direct cutover is the right choice.

---

## Results

| Metric | Value |
|--------|-------|
| Full cluster downtime (LTS upgrade) | **0** |
| Data loss | **0** |
| POC execution time | ~40 minutes |
| Rollback time | < 60 seconds |
| Critical issues found pre-production | 1 (wrong Docker Hub tag) |
| Keeper migration POC result | **PASSED** |

---

## What Didn't Change

| Component | Status |
|-----------|--------|
| MergeTree data parts on disk | ✅ Untouched (25.3 ↔ 25.8 compatible) |
| XML config files | ✅ No changes needed (backward compatible) |
| Client ports (:8123, :9000) | ✅ Unchanged |
| Interserver replication port (:9009) | ✅ Unchanged |
| Docker named volumes | ✅ Survived `--force-recreate` |

---

## Repository Structure

```
.
├── ch-migration-slave02/          # POC environment configs & docs
│   ├── poc-migration.md           # POC deployment guide
│   ├── poc-validation-report.md   # Test results (PASSED)
│   ├── hard-cutover.md            # Direct cutover strategy
│   ├── keeper-migration-plan.md   # Keeper migration plan
│   ├── vm_<DC_NODE1>/             # clickhouse-03 configs (all phases)
│   ├── vm_<DC_NODE2>/             # clickhouse-04 configs (all phases)
│   ├── vm_<DC_PROXY>/             # keeper-06 + ch-proxy configs
│   └── source_update/             # Updated configs for source nodes
│
└── ch_migration_prod/CH_JK3/      # Production migration docs & configs
    ├── step.md                    # Phase 1: replication slave setup
    ├── step-upgrade-lts.md        # Phase 2: production upgrade runbook
    ├── PRD-upgrade-25.3-to-25.8-lts.md
    ├── upgrade-to-lts.sh          # Automated upgrade script
    ├── jk3_<DC_NODE1>/            # clickhouse-03 prod configs
    └── jk3_<DC_NODE2>/            # clickhouse-04 prod configs
```

---

## Skills Demonstrated

- **ClickHouse internals**: Keeper Raft consensus, ReplicatedMergeTree replication, interserver protocol
- **Zero-downtime operations**: Rolling upgrade sequencing, proxy-based traffic management
- **Infrastructure as code**: Docker Compose, XML config management across multi-phase deployments
- **POC methodology**: Isolated test environment → validated findings → production runbook
- **Incident prevention**: Caught critical Docker Hub tag error pre-production

---

*Ali Murtadho — Infrastructure / Data Engineer*  
*Tags: `ClickHouse` `Docker` `DataEngineering` `Infrastructure` `Replication` `LTS` `Keeper`*
