# Supported Artifacts

AIFT uses the [Dissect](https://docs.dissect.tools/en/stable/) forensic framework to parse Windows disk image artifacts. Each artifact maps to a specific Dissect function that extracts structured data from the evidence file.

When you select artifacts in the UI, only artifacts actually present in the disk image are available for selection — unavailable artifacts are grayed out. This is determined automatically by probing the evidence file with Dissect.

---

## Parse Modes

Each artifact can be set to one of two modes:

| Mode | What it does |
|------|-------------|
| **Parse + AI** (`parse_and_ai`) | Parses the artifact to CSV, then sends a filtered/sampled data feed to the AI for forensic analysis. The AI produces findings with confidence ratings, cited evidence, and investigative recommendations. |
| **Parse Only** (`parse_only`) | Parses the artifact to CSV but skips AI analysis. Useful for large artifacts (MFT, USN Journal) where you want the raw data for manual review without consuming AI tokens. |

---

## Artifact Profiles

AIFT includes a built-in **Recommended** profile that pre-selects artifacts well-suited for most investigations. You can also create and save custom profiles.

The Recommended profile includes all artifacts **except**:

- **MFT** — Can produce millions of records; best parsed separately or in Parse Only mode
- **USN Journal** — Similarly massive; high volume of change journal entries
- **Windows Event Logs (EVTX)** — Auto-splits into many channel-specific CSVs; can be very large
- **Defender Logs** — Subset of EVTX; excluded from the default set for the same reason

These artifacts are still fully supported — they're just excluded from the default profile because of their size and processing time. You can add them to any custom profile or select them individually.

---

## Artifacts by Category

### Persistence

Artifacts that reveal how programs maintain execution across reboots or logons.

| Artifact | Dissect Function | Description |
|----------|-----------------|-------------|
| **Run/RunOnce Keys** | `runkeys` | Registry autorun entries that launch programs at user logon or system boot. Commonly stores malware persistence command lines and loader stubs. Look for entries launching from user-writable paths like AppData, Temp, or Public. |
| **Scheduled Tasks** | `tasks` | Windows Task Scheduler definitions including triggers, actions, principals, and timing. Adversaries frequently use tasks for periodic execution and delayed payload launch. Look for newly created tasks with hidden settings or unusual run accounts. |
| **Services** | `services` | Windows service configuration and startup metadata, including image paths and service accounts. Malicious services can provide boot persistence and privilege escalation. Investigate auto-start services with suspicious image paths. |
| **WMI Persistence** | `cim` | WMI repository data such as event filters, consumers, and bindings used for event-driven execution. A common stealth persistence mechanism in fileless intrusions. Focus on suspicious EventFilter and CommandLineEventConsumer objects. |

### Execution

Artifacts that provide evidence of program execution on the system.

| Artifact | Dissect Function | Description |
|----------|-----------------|-------------|
| **Shimcache** | `shimcache` | Application Compatibility Cache entries containing executable paths and file metadata observed by the OS. Entries provide execution context but do not independently prove a successful run. Use to surface suspicious paths, then confirm with Prefetch or Amcache. |
| **Amcache** | `amcache` | Application and file inventory from Amcache.hve, often including path, hash, compile info, and first-seen data. Useful for identifying executed or installed binaries and their provenance. Prioritize recently introduced executables with unknown publishers. |
| **Prefetch** | `prefetch` | Windows Prefetch artifacts recording executable run metadata such as run counts, last run times, and referenced files. High-value evidence for userland execution on supported systems. Hunt for recently first-run utilities and script hosts. |
| **BAM/DAM** | `bam` | Background Activity Moderator and Desktop Activity Moderator execution tracking tied to user SIDs. Helps attribute process activity to specific user contexts. Correlate timestamps with logons and process events. |
| **UserAssist** | `userassist` | Per-user Explorer-driven program execution traces stored in ROT13-encoded registry values. Includes run counts and last execution times for GUI-launched applications. Review rarely used programs and renamed binaries. |

### Event Logs

Windows event channel records — the backbone for timeline and intrusion reconstruction.

| Artifact | Dissect Function | Description |
|----------|-----------------|-------------|
| **Windows Event Logs** | `evtx` | All Windows event channel records covering authentication, process creation, services, policy changes, and system health. **Special handling:** EVTX is automatically split into separate CSVs per event channel (Security, System, Application, etc.), which can result in many files. Pivot on high-signal event IDs for logon, process creation, service installs, and log clearing. |
| **Defender Logs** | `defender.evtx` | Microsoft Defender event logs describing detections, remediation actions, exclusions, and protection state changes. Shows what malware was seen and how Defender responded — whether threats were blocked, quarantined, or allowed. |

### File System

Artifacts from the NTFS file system that reveal file creation, modification, and deletion activity.

| Artifact | Dissect Function | Description |
|----------|-----------------|-------------|
| **MFT** | `mft` | Master File Table metadata for NTFS files and directories, including timestamps, attributes, and record references. Helps reconstruct file lifecycle and artifact provenance at scale. **Warning:** Can yield millions of records. Focus on executable/script creation in user profile, temp, and startup paths near incident time. |
| **USN Journal** | `usnjrnl` | NTFS change journal entries capturing create, modify, rename, and delete operations over time. Valuable for short-lived files that no longer exist on disk. **Warning:** Can yield millions of records. Track rapid create-delete or rename chains involving scripts, archives, and binaries. |
| **Recycle Bin** | `recyclebin` | Deleted-item metadata including original paths, deletion times, and owning user context. Useful for identifying post-activity cleanup and attempted evidence removal. Prioritize deleted tools, scripts, archives, and credential files. |

### User Activity

Artifacts reflecting user behavior, browsing, downloads, and command history.

| Artifact | Dissect Function | Description |
|----------|-----------------|-------------|
| **Browser History** | `browser.history` | Visited URL records with titles and timestamps from supported web browsers. Reveals user browsing intent, reconnaissance, and web-based attack paths. Look for phishing domains, file-sharing links, and admin portals. |
| **Browser Downloads** | `browser.downloads` | Browser download records linking source URLs to local file paths and timing. Key for tracing initial payload ingress and user-acquired tools. Flag executable, script, and archive downloads from untrusted domains. |
| **PowerShell History** | `powershell_history` | PSReadLine command history capturing interactive PowerShell commands entered by users. Often exposes attacker tradecraft such as reconnaissance, staging, and C2 setup. Hunt for encoded commands, download cradles, and credential access cmdlets. |
| **Activities Cache** | `activitiescache` | Windows Timeline activity records reflecting user interactions with apps, documents, and URLs. Provides broader behavioral context across applications and time. Use to build user intent timelines around suspicious periods. |

### Network

System Resource Usage Monitor (SRUM) telemetry showing application-level network and resource usage.

| Artifact | Dissect Function | Description |
|----------|-----------------|-------------|
| **SRUM Network Data** | `sru.network_data` | Per-application network usage telemetry over time. Shows which apps consumed network bandwidth and when. Identify unusual outbound-heavy applications, especially unsigned or rarely seen executables. |
| **SRUM Application** | `sru.application` | Application resource usage records providing process-level activity context across time slices. Helpful for spotting persistence or background abuse patterns. Surface low-prevalence applications active during the incident period. |

### Registry

Registry-based artifacts that track folder access, device connections, and program execution.

| Artifact | Dissect Function | Description |
|----------|-----------------|-------------|
| **Shellbags** | `shellbags` | Registry traces of folders viewed in Explorer, including local, removable, and network paths. Shellbags can preserve evidence even after files or folders are deleted. Look for access to hidden folders, USB volumes, and network shares. |
| **USB History** | `usb` | Registry evidence of connected USB devices, including identifiers and connection history metadata. Useful for tracking removable media usage and potential data transfer vectors. |
| **MUIcache** | `muicache` | Cache of executable display strings written when programs are launched via the shell. Can provide residual execution clues for binaries no longer present. Correlate entries with UserAssist and Shimcache. |

### Security

Artifacts related to local account management and security product activity.

| Artifact | Dissect Function | Description |
|----------|-----------------|-------------|
| **SAM Users** | `sam` | Local Security Account Manager user account records and account state metadata. Supports detection of unauthorized local account creation and privilege abuse. Flag newly created, enabled, or reactivated local accounts. |
| **Defender Quarantine** | `defender.quarantine` | Metadata about items quarantined by Microsoft Defender, including source path and detection context. Indicates which suspicious files were contained and where they originated. Confirm whether detections were successfully quarantined. |

---

## Special Handling Notes

- **EVTX auto-splitting:** When Windows Event Logs are parsed, AIFT automatically splits the output into separate CSV files per event channel (e.g., Security, System, Application, Sysmon). Each channel is analyzed independently.
- **Large artifacts (MFT, USN Journal):** These artifacts can produce millions of records. They are streamed to CSV (never loaded entirely into memory). Consider using Parse Only mode for initial review.
- **AI data feeding:** Before sending data to the AI, AIFT filters records by date range (based on investigation context with a 7-day buffer), computes statistics, applies anomaly pre-filters, and samples up to ~3,000-4,000 tokens per artifact. This ensures the AI receives the most relevant data within context window limits.
