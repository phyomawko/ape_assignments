# Incident Report: Application Outage Due to Disk Exhaustion

## 1. Summary

A Python application (`app.py`) running on an EC2 instance became unhealthy after approximately **2.5 hours** of runtime due to **100% disk utilization**. The root cause was unbounded log output to `/var/log/storage-breaker/application.log`, which exhausted available disk space and caused the application to crash.

---

## 2. Investigation

### 2.1 Initial Alert

The application health check began failing. I connected to the instance via SSH to diagnose:

```bash
ssh -i my-key.pem ec2-user@<instance-ip>
```

### 2.2 Disk Usage Check

Ran `df` to check available disk space across all mounted filesystems:

```bash
df -h
```

**Output:**

```
Filesystem      Size  Used Avail Use% Mounted on
/dev/xvda1       30G   30G     0 100% /
devtmpfs        1.9G     0  1.9G   0% /dev
tmpfs           1.9G     0  1.9G   0% /dev/shm
```

The root partition `/` was at **100% capacity** — no space remaining.

### 2.3 Identifying Space Consumption

Used `du` to find the largest directories under `/var`:

```bash
sudo du -sh /var/* | sort -rh | head -10
```

**Output:**

```
12G     /var/log
2.1G    /var/lib
450M    /var/cache
...
```

Confirmed that `/var/log` was the primary offender. Drilled into the specific log file:

```bash
sudo du -sh /var/log/storage-breaker/application.log
```

**Output:**

```
11.8G   /var/log/storage-breaker/application.log
```

Inspected the Python source to understand why the log file grew so quickly:

```bash
grep -n "logging\|log\|\.log" /path/to/app.py
```

The application was configured to emit verbose logs on every request/operation with no rotation or size limit.

---

## 3. Root Cause

| Component                | Issue                                                   |
|--------------------------|---------------------------------------------------------|
| `app.py`                 | Writes verbose logs to `/var/log/storage-breaker/application.log` with no rotation |
| Log file                 | Grew unbounded to **~12 GB** in ~2.5 hours             |
| Disk (`/dev/xvda1`)      | 30 GB total — completely exhausted by the log file      |
| Application              | Became unhealthy when it could no longer write to disk  |

---

## 4. Resolution

### 4.1 Immediate Recovery

Rotated the log file with `gzip` and restarted the application:

```bash
sudo systemctl stop storage-breaker
sudo mv /var/log/storage-breaker/application.log{,.$(date +%Y%m%d_%H%M%S)}
sudo gzip /var/log/storage-breaker/application.log.*
sudo touch /var/log/storage-breaker/application.log
sudo systemctl start storage-breaker
```

Verified disk usage returned to normal:

```bash
df -h /
```

```
Filesystem      Size  Used Avail Use% Mounted on
/dev/xvda1       30G   18G   12G  60% /
```

### 4.2 Long-Term Fix: `logrotate` with Gzip Compression and S3 Archival

#### Step 1 — IAM role

Created an IAM role with S3 full access and attached it to the EC2 instance:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:PutObject",
      "Resource": "arn:aws:s3:::kokhantassignmentsbucket/*"
    }
  ]
}
```

#### Step 2 — S3 bucket

```bash
aws s3 mb s3://kokhantassignmentsbucket --region ap-southeast-1
```

#### Step 3 — S3 upload script for `postrotate`

Create `/usr/local/bin/upload-log.sh` — a minimal script that uploads a single rotated log to S3 and removes the local copy after a successful upload:

```bash
#!/bin/bash
#
# upload-log.sh — Upload a rotated log file to S3 and clean up.
# Called by logrotate's postrotate directive.
#

BUCKET="kokhantassignmentsbucket"
LOG_GZ="/var/log/storage-breaker/application.log.1.gz"

if [ -f "$LOG_GZ" ]; then
    aws s3 cp "$LOG_GZ" "s3://${BUCKET}/$(date +%Y-%m-%d_%H-%M-%S)_application_log.log.gz" && rm -f "$LOG_GZ"
fi
```

```bash
chmod +x /usr/local/bin/upload-log.sh
```

#### Step 4 — `logrotate` configuration

Created `/etc/logrotate.d/storage-breaker`:

```bash
/var/log/storage-breaker/application.log {
    size       100M
    rotate     3
    compress
    copytruncate
    missingok
    notifempty
    postrotate
        /usr/local/bin/upload-log.sh
    endscript
}
```

Key directives:

| Directive        | Purpose                                                                 |
|------------------|-------------------------------------------------------------------------|
| `size 100M`      | Trigger rotation as soon as the log reaches **100 MB**.                 |
| `rotate 3`       | Keep at most 3 rotated copies locally before removing the oldest.       |
| `compress`       | Use **gzip** to compress rotated logs (`application.log.1.gz`, etc.).  |
| `copytruncate`   | Copy the file contents and truncate the original — no app restart needed. |
| `postrotate`     | Run the S3 upload script after each rotation.                           |

#### Step 5 — Schedule `logrotate` to run frequently

By default, `logrotate` runs once per day via `/etc/cron.daily/logrotate`. For a log that grows at ~80 MB/min, a daily interval is too slow — the disk would fill between runs.

To overcome this, a separate cron job runs `logrotate` **every 5 minutes** specifically for the `storage-breaker` configuration. This is **not** a custom rotation script — it is the standard `logrotate` tool invoked on a tighter schedule:

```bash
crontab -e
```

```cron
*/5 * * * * /usr/sbin/logrotate /etc/logrotate.d/storage-breaker 2>/dev/null
```

This guarantees that the `size 100M` check happens every 5 minutes. Because the threshold (100 MB) is far smaller than the total disk (30 GB), the log will never exhaust available space between runs — even in the worst case, only ~500 MB of logs would accumulate (100 MB at rotation + 80 MB/min growth × 5 min).

---

## 5. Prevention Summary

| Layer | Mechanism                                  | Response Time         |
|-------|---------------------------------------------|-----------------------|
| 1     | `logrotate` with `size 100M` + `compress`   | ≤ 5 min               |
| 2     | `copytruncate` — zero-downtime rotation     | Instant               |
| 3     | S3 archival via `postrotate`                | On each rotation      |

---

## 6. Timeline

| Time (approx.) | Event                                                  |
|----------------|--------------------------------------------------------|
| T+0:00         | Application started.                                   |
| T+2:00         | Log file approaches disk capacity.                     |
| T+2:30         | Disk reaches 100%. Application becomes unhealthy.      |
| T+2:35         | SSH access gained; `df -h` confirms full disk.         |
| T+2:40         | `du` pinpoints `/var/log/storage-breaker/application.log`. |
| T+2:45         | Log rotated with gzip; service restored.               |
| T+3:00         | IAM role, S3 bucket, `logrotate` config, and cron deployed. |
