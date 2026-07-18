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

![Screenshot: du -sh showing application.log consuming 11.8 GB](https://via.placeholder.com/800x60?text=du+-sh+Output+-+application.log+11.8+GB)

### 2.4 Understanding the Log Generation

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

Cleared the log file to restore service:

```bash
sudo truncate -s 0 /var/log/storage-breaker/application.log
sudo systemctl restart app   # or equivalent
```

Verified disk usage returned to normal:

```bash
df -h /
```

```
Filesystem      Size  Used Avail Use% Mounted on
/dev/xvda1       30G   18G   12G  60% /
```

### 4.2 Long-Term Fix: Log Archival to S3

**Step 1 — Create an IAM role with Amazon S3 full access and attach it to the EC2 instance.**

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:*",
      "Resource": "*"
    }
  ]
}
```

**Step 2 — Create a dedicated S3 bucket for log archival.**

```bash
aws s3 mb s3://kokhantassignmentsbucket --region ap-southeast-1
```

**Step 3 — Write a shell script to archive and truncate logs.**

Saved as `/root/rest_log.sh`:

```bash
#!/bin/bash
#
# rest_log.sh — Archive application logs to S3 and truncate the local file.
#

LOG_FILE="/var/log/storage-breaker/application.log"
BUCKET="kokhantassignmentsbucket"
TIMESTAMP=$(date +%Y-%m-%d_%H-%M-%S)
S3_KEY="${TIMESTAMP}_application_log.log"

# Upload current log to S3 for retention
aws s3 cp "${LOG_FILE}" "s3://${BUCKET}/${S3_KEY}"

# Clear the local log file to reclaim disk space
truncate -s 0 "${LOG_FILE}"
```

Made the script executable:

```bash
chmod +x /root/rest_log.sh
```

**Step 4 — Schedule the script via cron to run every 30 minutes.**

```bash
crontab -e
```

Added the following line:

```cron
*/30 * * * * /root/rest_log.sh
```

This ensures the log file is uploaded to S3 and truncated every 30 minutes, capping local disk usage at a maximum of ~1-2 GB.

---

## 5. Prevention

- **Log Rotation**: Deploy `logrotate` as an additional safety net to rotate and compress logs if the cron job ever fails.
- **Monitoring**: Set up CloudWatch alarms on `disk_used_percent` to trigger at 80% and 90% thresholds.
- **Application Changes**: Modify the Python application to use structured logging with size-based rotation via `RotatingFileHandler`.

---

## 6. Timeline

| Time (approx.) | Event                                                  |
|----------------|--------------------------------------------------------|
| T+0:00         | Application started.                                   |
| T+2:00         | Log file approaches disk capacity.                     |
| T+2:30         | Disk reaches 100%. Application becomes unhealthy.      |
| T+2:35         | SSH access gained; `df -h` confirms full disk.         |
| T+2:40         | `du` pinpoints `/var/log/storage-breaker/application.log`. |
| T+2:45         | Log truncated; service restored.                       |
| T+3:00         | IAM role, S3 bucket, script, and cron job deployed.    |
