[Disk Usage Monitoring](https://github.com/SeshadriRC/python-for-devops/wiki/Python%E2%80%90Scripting#disk-usage-monitoring)


# Disk Usage Monitoring

## Objective

Monitor Linux disk usage and print a warning if any filesystem exceeds 80% usage.

## Python Script

```python
import shutil

threshold = 80

disk = shutil.disk_usage("/")

total = disk.total / (1024 ** 3)
used = disk.used / (1024 ** 3)
free = disk.free / (1024 ** 3)

usage_percent = (disk.used / disk.total) * 100

print(f"Total Disk: {total:.2f} GB")
print(f"Used Disk: {used:.2f} GB")
print(f"Free Disk: {free:.2f} GB")
print(f"Usage: {usage_percent:.2f}%")

if usage_percent >= threshold:
    print("WARNING: Disk usage is above the threshold!")
else:
    print("OK: Disk usage is normal.")
```

## Sample Output

```text
Total Disk: 50.00 GB
Used Disk: 30.00 GB
Free Disk: 20.00 GB
Usage: 60.00%
OK: Disk usage is normal.
```

*Note: The output above is illustrative; actual values depend on your system.*

## How It Works

| Code | Explanation |
|---|---|
| `import shutil` | Imports utilities for filesystem operations |
| `shutil.disk_usage("/")` | Retrieves disk usage for the root filesystem |
| `disk.total` | Total filesystem capacity in bytes |
| `disk.used` | Used space in bytes |
| `disk.free` | Free space in bytes |
| `1024 ** 3` | Converts bytes to GiB |
| `if usage_percent >= threshold` | Checks whether usage reaches the warning threshold |

## Real DevOps Use Case

- Monitor disk usage on Linux servers.
- Detect disks approaching capacity.
- Integrate the script into a cron job.
- Extend it to send alerts through email or Slack.

## Interview Answer

"I use Python's `shutil` module to monitor disk usage on Linux servers. The script calculates the percentage of used disk space and compares it with a configured threshold. If usage exceeds the threshold, it raises a warning. This helps identify disk capacity issues before they affect applications."
