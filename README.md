<p align="left">
    <img src="images/reclaim-logo.png" alt="RECLAIM Logo" width="200">
</p>

# RECLAIM

### Intelligent Windows Memory Management

**Reclaim memory. Preserve performance.**

![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-blue)
![Language](https://img.shields.io/badge/Built%20with-Rust-orange)
![License](https://img.shields.io/badge/License-Proprietary%20Freeware-green)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow)

How frustrating is it when you have 16/32/64GB of memory, you're running Windows, and the OS is constantly stealing all that memory and you're left with like 2GB of available RAM.  I got pretty sick of that.  A trick I learned is using RamMem from SysInternals to Empty Working Sets, which basically returns all the memory back to me.  Only problem is, it doesn't last because as soon as you start using apps that were just sitting in the background, that memory gets snatched away again.  So I came up with RECLAIM.  It does what RamMap does, but it's monitoring what background apps are actually doing.  If they're doing anything, it snatches back that working set memory automatically.  It runs as a tooltray item, and you set how aggresively it tackles the problem.  I keep it on maximum and it seems to keep the memory hovering around 70% for me most of the time.  So it's doing it's job, and that's what I designed it to do.  I've got builds for both x64 and ARM64 but I don't have any ARM64 hardware so I haven't been able to test that part.  Hopefully someone reading this has the hardware and can verify things for me.  

*Oh, and before you ask, by default it's in **"Observation Only Mode"**, which means it just watches and reports to the logs what it sees, without touching anything.  Uncheck this setting and it'll start cleaning things up for you when you're satisfied it's doing what I said it would do.*

Enjoy. -=TED=-

RECLAIM is a lightweight Windows system tray utility developed by **Sooke Software** to intelligently manage physical memory while minimizing its own CPU and memory consumption.

Rather than indiscriminately clearing application working sets, RECLAIM is designed to continuously monitor system memory pressure and process activity, prioritizing the least active eligible processes when memory reclamation becomes necessary.

RECLAIM is written in Rust using native Windows APIs, without heavyweight application frameworks, external runtimes or kernel drivers.

## Download

Public releases will be available through the [GitHub Releases page](https://github.com/boxcar-teddy/reclaim/releases).

Planned distribution formats include standalone executables and Windows installers for x64 and ARM64 systems.

## Key Features

The following features define the planned application scope:

- Continuous physical memory monitoring.
- Activity-aware process ranking and working set reclamation.
- Configurable memory trigger and target thresholds.
- Automatic optimization of the least active eligible processes first.
- Protection for foreground applications, active workloads and critical Windows processes.
- Configurable process exclusions and optimization cooldowns.
- Automatic startup when the user signs into Windows.
- Native system tray interface with memory pressure indicators.
- Manual optimization and observation-only mode.
- Persistent application and optimization logs.
- Built-in log viewer accessible directly from the system tray.
- Optimization statistics and resource usage reporting.
- Adaptive monitoring intervals and low-priority background execution.
- No advertisements, telemetry, subscriptions or internet connection required.

## How It Works

RECLAIM monitors available physical memory and maintains lightweight activity records for running processes. Activity is assessed using signals such as CPU utilization, I/O activity, foreground usage, inactivity duration and recent working set behavior.

When sustained memory utilization exceeds the configured trigger threshold, RECLAIM:

1. Identifies eligible processes and applies safety rules and exclusions.
2. Ranks eligible processes from least active to most active.
3. Revalidates and trims the working set of the least active eligible process.
4. Rechecks available physical memory after a stabilization interval.
5. Repeats the operation as necessary until the target is reached or a safety limit prevents further optimization.
6. Records the results in the persistent optimization log.

RECLAIM does not terminate, suspend or restart applications. It does not indiscriminately purge Windows system caches.

### Proposed Default Settings

| Setting | Default |
|---|---:|
| Memory utilization trigger | 75% |
| Memory utilization target | 65% |
| Sustained memory pressure | 30 seconds |
| Minimum process inactivity | 5 minutes |
| Minimum working set size | 100 MB |
| Per-process optimization cooldown | 15 minutes |
| Optimization cycle cooldown | 5 minutes |
| Automatic Windows startup | Enabled |
| Foreground application protection | Enabled |
| Critical process protection | Enabled |

Automatic working set trimming will remain opt-in until sufficiently validated. Default settings may change during development.

## System Tray Integration

RECLAIM is designed to run quietly in the Windows notification area. The tray icon provides an at-a-glance indication of memory pressure, with a tooltip showing current memory utilization and application status.

| Icon state | Meaning |
|---|---|
| Green | Normal memory utilization |
| Yellow | Elevated memory utilization |
| Red | High memory utilization |
| Blue | Optimization in progress |
| Grey | Monitoring paused |

The planned right-click menu provides access to:

- Optimize Now
- Process Activity
- View Log
- Optimization Statistics
- Process Exclusions
- Settings
- Pause / Resume Monitoring
- Start with Windows
- About RECLAIM
- Exit

Closing an application window will return RECLAIM to background operation without keeping unnecessary interface resources allocated.

## Persistent Logging

RECLAIM is designed to maintain a persistent local log of monitoring and optimization activity, accessible by right-clicking the system tray icon and selecting **View Log**.

Logs will record memory pressure events, optimization cycles, selected processes, activity scores, working set sizes before and after trimming, observed changes in available system memory, skipped processes, errors and safety conditions.

The planned log viewer supports searching, filtering, copying and exporting entries, as well as viewing historical logs.

Log files will be stored locally under:

```text
%LOCALAPPDATA%\Sooke Software\RECLAIM\logs\
```

Log rotation and retention limits will prevent uncontrolled disk usage. Logs will never be uploaded by RECLAIM.

## Designed to Stay Out of the Way

A memory management utility should not become another resource-intensive background application.

RECLAIM prioritizes minimal resource consumption through:

- Native Rust and Win32 development.
- Below-normal process scheduling priority.
- Low-priority background workers.
- Adaptive monitoring and event-driven notifications where practical.
- Bounded activity histories and reusable buffers.
- Minimal thread count and external dependencies.
- User interface resources allocated only when needed.
- Buffered, rotating local logs.
- No browser engine, external runtime or network activity.

### Engineering Performance Targets

| Resource | Target |
|---|---:|
| Idle private working set | Under 5 MB |
| Idle total working set | Under 10 MB |
| Stretch target for idle total working set | Under 5 MB |
| Average background CPU utilization | Under 0.05% |
| Process priority | Below normal |
| Background network usage | None |
| Kernel drivers | None |

These are engineering targets, not verified benchmark results. Actual resource consumption will be measured and reported as development progresses.

## System Requirements

| Requirement | Planned support |
|---|---|
| Operating system | Windows 10 and Windows 11 |
| Processor architecture | x64 and ARM64 |
| Administrator privileges | Optional; some processes require additional access permissions |
| External runtimes | None |
| Internet connection | Not required for operation |

## Important Considerations

Windows already manages physical memory automatically. Working set trimming removes resident pages from a process's working set but does not release its committed virtual memory or repair memory leaks. Pages may need to be brought back into memory when an application becomes active again.

RECLAIM is designed to supplement Windows memory management under sustained pressure, not replace it. Its effectiveness will depend on the system, workload and configuration. Lower memory utilization does not necessarily mean improved performance.

Working set reductions and observed increases in available system memory are measured separately. Safety limits, activity tracking and cooldowns are intended to reduce unnecessary paging and repeated trimming.

## Privacy

RECLAIM is designed to operate entirely on the local computer.

- No telemetry or analytics.
- No advertisements or tracking.
- No cloud services or account requirements.
- No automatic upload of process information or logs.
- No subscription or activation requirements.

## Development Status

RECLAIM is currently under development. Features, default settings, compatibility and performance targets may change before the first public release.

This GitHub repository is dedicated to public releases, documentation and release notes. The application source code and internal development history are maintained in a private Bitbucket repository.

## Feedback and Issues

Bug reports, feature requests and general feedback are welcome through [GitHub Issues](https://github.com/boxcar-teddy/reclaim/issues).

When reporting a problem, please include the RECLAIM version, Windows version, processor architecture, steps to reproduce the issue and relevant log entries. Review logs for sensitive information before sharing them publicly.

## License

RECLAIM is proprietary freeware developed by Sooke Software. It is intended to be available free of charge. The source code is not publicly distributed.

Use of released binaries is subject to the license terms supplied with the release.

Copyright © 2026 Sooke Software. All rights reserved.

## About Sooke Software

RECLAIM is developed by Ted Neustaedter of Sooke Software, based on Vancouver Island, British Columbia, Canada.

- [Developer website and portfolio](https://tedneustaedter.com)
- [GitHub](https://github.com/boxcar-teddy)

---

**RECLAIM — Reclaim memory. Preserve performance.**

*Free. Lightweight. Native Rust. Built for Windows.*
