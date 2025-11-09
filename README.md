# 🧰 System Maintenance Suite (Linux Bash Project)

**Name:** Arman Singh  
**Registration Number:** 2241019461  
**Batch:** 4  

---

## 📘 Overview
This project is a **Bash Scripting Suite for System Maintenance** that automates key administrative tasks in a Linux environment.  
It includes features for:
- Automated system backups  
- Log monitoring for suspicious activity  
- System update and cleanup operations  
- A unified menu-driven control interface  

---

## 📁 Project Files

| File Name | Description |
|------------|-------------|
| `maintenance_suite.sh` | Main menu-driven script to access all maintenance tools. |
| `backup.sh` | Creates compressed system backups and manages old backups. |
| `update_cleanup.sh` | Updates system packages and performs cleanup of unnecessary files. |
| `log_monitor.sh` | Scans system logs for suspicious or error messages. |

---

## ⚙️ How to Use

### 1. Make Scripts Executable
```bash
chmod +x maintenance_suite.sh backup.sh update_cleanup.sh log_monitor.sh
2. Run the Main Suite
bash
Copy code
./maintenance_suite.sh
3. Follow On-Screen Menu
You will see a simple text-based interface:

markdown
Copy code
==============================================
          SYSTEM MAINTENANCE SUITE
==============================================
1. Run System Backup
2. Run System Update and Cleanup
3. Run Log Monitoring
4. Exit
----------------------------------------------
Enter your choice [1-4]:
🪶 Features Summary
✅ backup.sh
Compresses /home and /etc directories into a .tar.gz backup.

Saves backups in /var/backups/.

Automatically deletes backups older than 7 days.

✅ update_cleanup.sh
Runs apt update, apt upgrade, autoremove, and autoclean.

Logs all actions to /var/log/system_maintenance.log.

✅ log_monitor.sh
Monitors /var/log/syslog for suspicious patterns such as:

“error”

“failed”

“unauthorized”

“critical”

✅ maintenance_suite.sh
Provides a menu-based system to execute the above scripts.

Ensures smooth user experience and error handling.

🧾 Log File
All activities and errors are recorded in:

lua
Copy code
/var/log/system_maintenance.log
🧑‍💻 Author
Arman Singh
Batch 4 — Registration No: 2241019461

📅 Notes
Run scripts with sudo privileges where required.

Ensure the /var/log/ and /var/backups/ directories are accessible and writable.

yaml
Copy code

---

Would you like me to convert this README into a **PDF** or **README.md** file ready for submission?
