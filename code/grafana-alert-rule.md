# Grafana Alert Rule — High Disk Usage

**Rule name:** High Disk Usage Alert
**Folder:** nas-lab-alerts
**Evaluation group:** nas-lab-group (every 1m)
**Pending period:** 0s (fires immediately for demo purposes — in production a
few minutes is recommended to avoid alerting on brief spikes)

**Query (Prometheus, data source `prometheus`):**
```
100 - ((node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100)
```

**Alert condition:** `IS ABOVE 80`

**Dashboard panel queries (same Prometheus data source):**

Disk Usage %:
```
100 - ((node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) * 100)
```

Disk I/O (Read/Write):
```
rate(node_disk_read_bytes_total[1m])
rate(node_disk_written_bytes_total[1m])
```

Available Disk Space:
```
node_filesystem_avail_bytes{mountpoint="/"}
```
