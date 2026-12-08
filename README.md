# Linux System Administration Capstone

A hands-on beginner project exploring the day-to-day work of a Linux system administrator: organizing a server, managing users and access, inspecting system activity, working with logs and files, and automating a daily report.

**Environment:** Fedora Workstation 45 on bare metal  
**Project type:** Personal learning project

![Infographic showing the project layout and learning goals](linux-project-overview.png)

## Project overview

The project sets up a shared workspace for a small team, with separate folders for developers and a manager. It then explores how Linux controls access, how to inspect and process text files, and how to monitor and automate routine system tasks.

```text
/project/
├── dev/       # Developer work
├── manager/   # Manager work
└── shared/    # Files available to all local users
```

## What I worked on

### Users, groups, and access

- Created the `developers` group with users `alice` and `bob`.
- Created the `managers` group with user `charlie`.
- Created `/project/dev`, `/project/manager`, and `/project/shared`.
- Set developer and manager folder access to mode `770` so the owning group can read, edit, and enter its folder.
- Practiced Linux ACLs by granting Charlie read and directory traversal access to the developer folder without changing its group.
- Set and inspected password aging rules with `chage`.

The shared folder was set to mode `777` for this learning exercise. That lets every local account create, change, and delete files there. It is intentionally open for practice and should not be used for real or sensitive data; a shared group with narrower permissions is safer.

### Linux navigation and system information

Practiced navigating with absolute and relative paths and explored common locations such as `/etc`, `/var/log`, `/home`, `/tmp`, and `/usr/bin`. Used commands including `uname`, `hostname`, `id`, `uptime`, `free`, `df`, and `lsblk` to inspect the operating system and machine.

### Files, text processing, and archives

Created sample team and server log files, then practiced searching and transforming their contents with `grep`, `awk`, `sort`, `wc`, `uniq`, and `sed`. Combined commands with pipes and created and extracted `.gz` and `.tar.gz` archives.

### Process and service management

Inspected running processes with `ps`, `pgrep`, and `top`. Practiced checking and controlling the Apache HTTP server (`httpd`) with `systemctl`, including starting, stopping, checking status, and enabling the service.

### Daily system report

[`daily_report.sh`](daily_report.sh) collects a snapshot of the hostname, uptime, disk and memory usage, busiest processes, and logged-in users. It writes a dated report to:

```text
/var/log/daily_report_YYYYMMDD.txt
```

Run it manually from this repository with administrator privileges:

```bash
sudo ./daily_report.sh
```

To schedule it for 6:00 AM each day in the administrator's crontab, add:

```cron
0 6 * * * /usr/local/bin/daily_report.sh
```

The schedule assumes the script has been copied to `/usr/local/bin/daily_report.sh` and made executable. The report path is under `/var/log`, so the scheduled task needs permission to write there.

## Repository contents

- `Linux-Capstone-Project-1-Dipanshu.docx` — project notes and command walkthrough.
- `daily_report.sh` — daily system report script.
- `linux-project-overview.png` — beginner-friendly project infographic.

## Learning goals

This project helped me practice Linux file-system navigation, user and group administration, file permissions and ACLs, process and service management, text processing, archiving, system information commands, pipes and filters, and basic cron automation.
