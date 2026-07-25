# NAS Storage Simulation with Performance Monitoring Dashboard

Companion project to my [iSCSI SAN Simulation Lab](https://github.com/Somgit001/iscsi-san-lab).
Where that project covered block-level storage (SAN), this one covers
**file-level storage (NAS)** plus a full monitoring and alerting layer — the
remaining Storage Administrator JD skills not demonstrated in Project 1.

## Objective

Simulate a NAS environment using two Linux VMs on AWS EC2 (free tier),
export and mount an NFS share, generate real workload against it, and build
a Prometheus + Grafana monitoring stack on top — covering NAS
Administration, Storage Performance Tuning, Capacity Monitoring, and
Alerting.

## Architecture

Two-VM setup mirroring the client/server split used in the SAN lab:

- **nas-server** — Ubuntu 22.04 EC2 instance. Hosts the NFS export, Node
  Exporter, Prometheus, and Grafana.
- **nas-client** — Ubuntu 22.04 EC2 instance. Mounts the NFS share and
  generates read/write load against it.

Both instances sit in the same VPC/subnet, communicating over private IPs,
with a shared security group (`nas-lab-sg`) restricting SSH to my IP and
NFS/monitoring ports to the VPC CIDR.

```
 ┌─────────────────┐        NFS (2049)        ┌─────────────────┐
 │   nas-client     │ ───────────────────────► │   nas-server     │
 │  (load gen: fio) │ ◄─────────────────────── │  /srv/nas_share  │
 └─────────────────┘                           │                  │
                                                │  Node Exporter   │
                                                │  Prometheus      │
                                                │  Grafana         │
                                                └─────────────────┘
```

## Tools / Stack

- **OS:** Ubuntu 22.04 LTS, AWS EC2 (t3.micro, free tier)
- **NAS protocol:** NFS (`nfs-kernel-server` / `nfs-common`)
- **Monitoring:** Node Exporter → Prometheus → Grafana
- **Load generation:** `fio`
- **Diagnostics:** `iostat` (sysstat)

## Steps

### 1. Provision Infrastructure
Launched two `t3.micro` Ubuntu instances (`nas-server`, `nas-client`) in the
same VPC/subnet, sharing a security group with SSH restricted to my IP and
NFS (2049), Samba (445/139), Node Exporter (9100), Prometheus (9090), and
Grafana (3000) ports opened for the lab.

### 2. NAS Export (Server side)
Installed `nfs-kernel-server`, created `/srv/nas_share`, and exported it
scoped to the VPC CIDR (`172.31.0.0/16`) — the NAS equivalent of LUN
masking used in the SAN lab:
```
/srv/nas_share 172.31.0.0/16(rw,sync,no_subtree_check)
```
See [`code/exports`](code/exports).

### 3. Mount on Client
Installed `nfs-common` on `nas-client`, mounted the share at `/mnt/nas`,
and verified read/write worked end-to-end — a file written from the client
was confirmed present on the server's actual filesystem.

### 4. Load Testing
Ran `fio` against the mounted share to get real performance numbers:

| Test | IOPS | Bandwidth | Avg Latency |
|---|---|---|---|
| Write | 293 | 1175 KiB/s (1.2 MB/s) | 3.4 ms |
| Read | 1657 | 6629 KiB/s (6.8 MB/s) | 0.6 ms |

Reads significantly outperform writes here — expected behavior over NFS
with the `sync` export option, since every write waits for a server-side
commit before returning. Captured `iostat -x 2 5` on the server during the
write load to confirm the I/O hitting the physical disk (`nvme0n1`).

### 5. Monitoring Stack
- **Node Exporter** on `nas-server`, exposing system/disk metrics on port
  9100.
- **Prometheus**, scraping Node Exporter every 15s
  ([`code/prometheus.yml`](code/prometheus.yml)).
- **Grafana**, connected to Prometheus as a data source, with a 3-panel
  dashboard:
  - **Disk Usage %** — gauge, current filesystem usage
  - **Disk I/O (Read/Write)** — time series, `rate()` of read/write bytes
  - **Available Disk Space** — time series, available bytes over time

### 6. Alerting
Configured a Grafana-managed alert rule, **High Disk Usage Alert**, firing
when disk usage crosses 80%. Evaluated every 1 minute. See
[`code/grafana-alert-rule.md`](code/grafana-alert-rule.md) for the exact
query and threshold.

## Skills Demonstrated

| JD Skill | Where it's proven |
|---|---|
| NAS Administration | NFS export config + client mount ([`code/exports`](code/exports), screenshots 02–03) |
| Storage Performance Tuning | `fio` IOPS/latency/throughput benchmarks, `iostat` disk activity (screenshot 03, README §4) |
| Storage Capacity Monitoring | Grafana "Available Disk Space" panel + "Disk Usage %" gauge (screenshot 06) |
| Monitoring & Alerting | Prometheus scrape target + Grafana alert rule at 80% threshold (screenshots 04, 07) |
| Linux Disk Management | `df -h`, mount configuration, filesystem metrics via Node Exporter |
| Basic Shell Scripting | Command-line export/mount/verification workflow throughout |
| AWS EC2 | Two-VM provisioning, security groups, VPC networking (screenshot 01) |

## Limitations / Simplifications

- Single-node Prometheus and Grafana instance — no HA setup, no long-term
  storage/remote-write configured (a production deployment would run
  Prometheus in HA pairs or use remote storage like Thanos/Mimir).
- Security group opens NFS/Samba/Node Exporter ports to the whole VPC CIDR
  rather than scoping the source to the specific security-group ID, for
  simplicity with only two VMs sharing one SG.
- Alert rule's **pending period** is set to `0s` for immediate demo
  firing; production alerting would typically use a few minutes to avoid
  noise from brief usage spikes.
- No notification channel (email/Slack) wired to the alert — this is where
  Alertmanager or a Grafana contact point would be configured in a real
  deployment.
- Only NFS was configured end-to-end; Samba/CIFS was scoped in the original
  plan but not implemented in this pass.

## Screenshots

All screenshots are in [`docs/screenshots/`](docs/screenshots/):

1. EC2 instances running (`nas-server`, `nas-client`)
2. NFS export configuration and `exportfs -v` verification
3. NFS mount + read/write test, confirmed on both client and server
4. Prometheus target showing `node_exporter` UP
5. Grafana Prometheus data source configuration
6. Live Grafana dashboard — all 3 panels with real data
7. Alert rule configured and evaluating (Normal state at 66.9%, threshold 80%)

## Repo Structure

```
nas-monitoring-lab/
├── README.md
├── code/
│   ├── exports                  # NFS export config
│   ├── prometheus.yml           # Prometheus scrape config
│   ├── node_exporter.service    # systemd unit
│   ├── prometheus.service       # systemd unit
│   └── grafana-alert-rule.md    # alert rule + dashboard queries
└── docs/
    └── screenshots/
        ├── 01-ec2-instances-running.png
        ├── 02-nfs-export-config.png
        ├── 03-nfs-mount-readwrite-test.png
        ├── 04-prometheus-target-up.png
        ├── 05-grafana-datasource-config.png
        ├── 06-grafana-dashboard-live.png
        └── 07-alert-rule-configured.png
```

## Cleanup

After testing, unmounted the NFS share on the client, stopped
Prometheus/Grafana/Node Exporter services, and terminated both EC2
instances to avoid ongoing charges.
