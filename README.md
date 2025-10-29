#  System Health Check Script

# Overview
This project contains a Bash script (`healthcheck.sh`) that monitors and logs system health information such as uptime, CPU load, memory, disk usage, and service status.  
All output is saved in a timestamped log file (`healthlog.txt`).

---

# Features
- Displays system date and uptime  
- Shows CPU load and memory usage  
- Checks disk space usage  
- Lists top 5 memory-consuming processes  
- Verifies if `nginx` and `ssh` services are running  
- Logs all results to `healthlog.txt`

---

# Usage
1. **Make script executable:**
   ```bash
   chmod +x healthcheck.sh
