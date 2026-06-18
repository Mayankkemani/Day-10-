# Day 10 - Cron Jobs & Task Scheduling 🚀

## Overview

Today I learned Cron Jobs, a Linux scheduling tool used to automate repetitive tasks. I practiced creating cron jobs, understanding cron syntax, and scheduling commands to run automatically at specific times.

---

## What is Cron?

Cron is a Linux scheduler that automatically executes commands or scripts at predefined times.

Examples:
- Daily Backups
- Log Cleanup
- Server Health Checks
- Monitoring Tasks
- Automated Reports

---

## Cron Service

Check Cron Status:

```bash
systemctl status cron
```

Expected Output:

```text
active (running)
```

---

## Crontab Commands

### View Existing Cron Jobs

```bash
crontab -l
```

### Edit Cron Jobs

```bash
crontab -e
```

---

## Cron Time Format

```text
* * * * * command
│ │ │ │ │
│ │ │ │ └── Day of Week (0-7)
│ │ │ └──── Month (1-12)
│ │ └────── Day of Month (1-31)
│ └──────── Hour (0-23)
└────────── Minute (0-59)
```

---

## Common Cron Examples

### Every Minute

```bash
* * * * * echo "Hello"
```

### Every 5 Minutes

```bash
*/5 * * * * echo "Hello"
```

### Daily at 9:00 AM

```bash
0 9 * * *
```

### Daily at 10:00 PM

```bash
0 22 * * *
```

### Daily at 11:30 PM

```bash
30 23 * * *
```

### Every 2 Hours

```bash
0 */2 * * *
```

Runs at:

```text
12:00 AM
02:00 AM
04:00 AM
06:00 AM
08:00 AM
10:00 AM
...
```

### Every Monday at 8:00 AM

```bash
0 8 * * 1
```

### Every Sunday at 7:00 AM

```bash
0 7 * * 0
```

---

## First Cron Job

```bash
* * * * * echo "Cron Working" >> ~/test.log
```

This cron job runs every minute and appends text to test.log.

---

## Date Logging Cron Job

```bash
* * * * * date >> ~/cron.log
```

This cron job runs every minute and appends the current date and time to cron.log.

Example Output:

```text
Thu Jun 18 02:15:01 PM IST 2026
Thu Jun 18 02:16:01 PM IST 2026
Thu Jun 18 02:17:01 PM IST 2026
```

---

## Laptop vs EC2 Cron

### Laptop

```text
Laptop ON  → Cron Runs
Laptop OFF → Cron Stops
```

### EC2

```text
EC2 Running → Cron Runs
Laptop OFF  → Cron Still Runs
```

Cron always runs on the machine where it is configured.

---

## Commands Practiced

```bash
systemctl status cron
crontab -l
crontab -e
cat ~/test.log
cat ~/cron.log
```

---

## Key Learnings

- Cron is a Linux scheduler.
- Cron automates repetitive tasks.
- Cron jobs run automatically at scheduled times.
- Cron runs on the machine where it is configured.
- EC2 cron jobs continue running even if the laptop is turned off.
- Cron itself does not create AWS charges.

---

## Real DevOps Use Cases

- Daily Backups
- Log Cleanup
- Server Monitoring
- Health Check Scripts
- Report Generation
- Automated Maintenance Tasks

---

## Learning Summary

Today I learned Linux task scheduling using Cron Jobs. I practiced creating cron jobs, understanding cron syntax, scheduling commands, and monitoring cron execution through log files. Cron is a fundamental automation tool used by DevOps engineers to automate repetitive operational tasks.

---

## DevOps Roadmap Progress

```text
✅ Linux Commands
✅ File System
✅ Permissions
✅ Ownership
✅ Package Management
✅ Users & Groups
✅ Processes
✅ Services
✅ SSH & SCP
✅ Bash Basics
✅ Bash Conditions
✅ Bash Loops
✅ Cron Basics

✅ Python Variables
✅ Data Types
✅ Input
✅ if/else
✅ For Loop
✅ While Loop
✅ Functions

🔜 Bash Automation Projects
🔜 Git & GitHub
🔜 Networking
🔜 AWS
🔜 Docker
```

# Day 10 Complete 🚀
