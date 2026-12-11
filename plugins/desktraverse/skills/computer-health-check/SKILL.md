---
name: computer-health-check
description: Check the health of the user's own computer through DeskTraverse — disk space, the biggest folders and files, memory and CPU hogs, startup programs, pending updates, battery and uptime — and give a short scored summary with safe cleanup suggestions that run only after the user approves each one. Use this whenever the user says their PC or Mac is slow, full, hot, noisy or running out of space, asks "what is taking up space", "why is my laptop slow", "clean up my computer" or wants a checkup, even without the word "health".
---

# Computer health check

Look first, change nothing. The check itself is read-only; cleanup happens only after the user picks it.

## 1. Gather facts

Start with `get_system_info` (operating system, memory, disks, uptime). Then run read-only commands with `start_process` that fit the system. Keep each command short and give it `timeout_ms` of about 30000; large folder scans can take longer, so use `read_process_output` afterwards.

**Windows (PowerShell)**
- Disks: `Get-PSDrive -PSProvider FileSystem | Select Name,@{n='FreeGB';e={[math]::Round($_.Free/1GB,1)}},@{n='UsedGB';e={[math]::Round($_.Used/1GB,1)}}`
- Biggest folders in the profile: `Get-ChildItem $env:USERPROFILE -Directory -Force -ErrorAction SilentlyContinue | ForEach-Object { [pscustomobject]@{Folder=$_.Name; GB=[math]::Round((Get-ChildItem $_.FullName -Recurse -File -Force -ErrorAction SilentlyContinue | Measure-Object Length -Sum).Sum/1GB,2)} } | Sort GB -Desc | Select -First 10`
- Busy processes: `Get-Process | Sort-Object WorkingSet64 -Descending | Select -First 10 Name,@{n='MB';e={[math]::Round($_.WorkingSet64/1MB)}},CPU`
- Startup programs: `Get-CimInstance Win32_StartupCommand | Select Name,Command,Location`
- Temp size: `(Get-ChildItem $env:TEMP -Recurse -File -Force -ErrorAction SilentlyContinue | Measure-Object Length -Sum).Sum/1GB`
- Uptime: `(Get-Date) - (Get-CimInstance Win32_OperatingSystem).LastBootUpTime`
- Battery (laptops): `Get-CimInstance Win32_Battery | Select EstimatedChargeRemaining,BatteryStatus`

**macOS**
- `df -h /`, `du -sh ~/* 2>/dev/null | sort -h | tail -10`, `top -l 1 -o mem -n 10`, `uptime`, `pmset -g batt`, `softwareupdate -l` (can take a minute).

**Linux**
- `df -h`, `du -sh ~/* 2>/dev/null | sort -h | tail -10`, `ps aux --sort=-%mem | head -11`, `uptime`, `systemctl --failed`, `journalctl --disk-usage`.

For the biggest single files you can also use `start_search` with `searchType: "files"` in the user's folders, or a `run_code` script that walks a folder and prints the 20 largest files.

Some commands may be in `blockedCommands` or outside `allowedCommands`. Skip what is refused, note it in the report, and do not look for another way around it.

## 2. Report

Keep it to one screen:

```
Health score: 72/100
Disk C:  38 GB free of 476 GB (8%)  ⚠ low
Memory   16 GB, 11.2 GB in use; Chrome uses 3.1 GB
Uptime   19 days — a restart would help
Biggest  Downloads 41 GB, Videos 28 GB, AppData\Local\Temp 6 GB
Startup  9 programs (3 you may not need: …)
```

Score honestly. Take points off for: free disk space under 15% (a lot under 5%), uptime over 14 days, memory over 85% in use, many startup programs, failed services, a battery in poor condition. Explain each deduction in plain words.

## 3. Suggest cleanups, then wait

List concrete actions with the space or effect each gives, for example:

1. Empty the Temp folder (about 6 GB).
2. Move or delete old installers in Downloads (14 files, 9 GB; list them).
3. Turn off startup apps X and Y.
4. Restart the computer.

Do none of them until the user picks. Then, for each picked action, say exactly what will be deleted or changed, and run it. Prefer moving files to a folder such as `Downloads\_to_delete` over deleting them, so the user can check before emptying it. File changes made with DeskTraverse file tools can be reversed with `undo_session_changes`; deletions done by shell commands cannot, so say so before running them.

Never run disk repair, registry cleaners, driver tools or anything that needs administrator rights without the user asking for that specific action.
