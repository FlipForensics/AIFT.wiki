# Supported Artifacts

AIFT uses the [Dissect](https://docs.dissect.tools/en/stable/) forensic framework to parse disk image artifacts. The current prompt-backed registry exposes **60 Windows artifact entries** and **44 Linux artifact entries**. The OS type is detected automatically, and AIFT presents the artifact set that is parseable for the selected target.

When you select artifacts in the UI, only artifacts that are parseable for the target are enabled. Artifacts that are not parseable for that target are grayed out after AIFT probes the evidence with Dissect. Parseable artifacts may still produce zero records.

---

## Parse Modes

Each artifact can be set to one of two modes:

| Mode | What it does |
|------|-------------|
| **Parse + AI** (`parse_and_ai`) | Parses the artifact to CSV, then sends selected-column, deduplicated artifact data to the AI for forensic analysis. If the AI Date Filter is set, the date range applies to every artifact selected for AI. Large retained datasets are chunked rather than sampled, whether the provider uses inline CSV or CSV attachments. |
| **Parse Only** (`parse_only`) | Parses the artifact to CSV but skips AI analysis. Useful for large or sensitive artifacts where you want the raw data for manual review without consuming AI tokens. |

---

## Artifact Profiles

AIFT includes two built-in profiles:

- **Recommended** - Generated from artifact prompt metadata; a lean, high-signal triage core that omits many valuable but high-volume or lower-triage artifacts to keep parsing and AI analysis faster and cheaper. Current defaults select 17 Windows artifacts (all `parse_and_ai`) and 35 Linux artifacts (`passwords` and `environ` default to `parse_only`; the rest to `parse_and_ai`). AIFT shows a coverage advisory whenever the recommended profile is loaded or used, reminding you to also select artifacts for your own investigative needs.
- **All** - Selects every registered artifact in `parse_and_ai` mode for full coverage.

The 17 Windows artifacts selected by Recommended are `runkeys`, `tasks`, `services`, `shimcache`, `amcache`, `bam`, `userassist`, `recyclebin`, `browser.history`, `browser.downloads`, `powershell_history`, `jumplist.automatic_destination`, `jumplist.custom_destination`, `shellbags`, `sam`, `defender.quarantine`, and `network_history`. Everything else defaults to not selected — see the [[Artifact Profiles|Artifact-Profiles]] per-key tables for the exact default of every artifact.

---

## Windows Artifacts

| Category | Artifact | Key |
|----------|----------|-----|
| Persistence | Run/RunOnce Keys | `runkeys` |
| Persistence | Scheduled Tasks | `tasks` |
| Persistence | Services | `services` |
| Persistence | WMI Persistence | `cim` |
| Execution | Shimcache | `shimcache` |
| Execution | Amcache | `amcache` |
| Execution | Prefetch | `prefetch` |
| Execution | BAM/DAM | `bam` |
| Execution | UserAssist | `userassist` |
| Execution | RecentFileCache | `recentfilecache` |
| Execution | StartupInfo | `startupinfo` |
| Execution | Windows Error Reporting | `wer` |
| Event Logs | Windows Event Logs | `evtx` |
| Event Logs | Defender Logs | `defender.evtx` |
| File System | MFT | `mft` |
| File System | USN Journal | `usnjrnl` |
| File System | Recycle Bin | `recyclebin` |
| User Activity | Browser History | `browser.history` |
| User Activity | Browser Downloads | `browser.downloads` |
| User Activity | PowerShell History | `powershell_history` |
| User Activity | Activities Cache | `activitiescache` |
| User Activity | Automatic Jump Lists | `jumplist.automatic_destination` |
| User Activity | Custom Jump Lists | `jumplist.custom_destination` |
| User Activity | LNK Files | `lnk` |
| User Activity | Run Dialog MRU | `mru.run` |
| User Activity | Recent Documents MRU | `mru.recentdocs` |
| User Activity | Open/Save MRU | `mru.opensave` |
| User Activity | Last Visited MRU | `mru.lastvisited` |
| User Activity | Search MRU | `mru.acmru` |
| User Activity | Mapped Network Drive MRU | `mru.networkdrive` |
| User Activity | RDP Connection MRU | `mru.mstsc` |
| User Activity | Office MRU | `mru.msoffice` |
| User Activity | Thumbcache and Iconcache | `thumbcache` |
| User Activity | Office Trusted Documents | `trusteddocs` |
| Network | SRUM Network Data | `sru.network_data` |
| Network | SRUM Application | `sru.application` |
| Network | Windows Firewall Rules | `firewall.rules` |
| Network | Windows Firewall Logs | `firewall.logs` |
| Network | Network History | `network_history` |
| Registry | Shellbags | `shellbags` |
| Registry | USB History | `usb` |
| Registry | MUIcache | `muicache` |
| Security | SAM Users | `sam` |
| Security | Defender Quarantine | `defender.quarantine` |
| Security | Defender Exclusions | `defender.exclusions` |
| Security | Defender MpLog | `defender.mplog` |
| Security | Defender MpCmdRun Logs | `defender.mpcmdrun` |
| Security | Audit Policy | `auditpol` |
| System | Windows Update History | `wua_history` |
| Server | User Access Logging | `ual` |
| Active Directory | Active Directory Users | `ad.users` |
| Active Directory | Active Directory Computers | `ad.computers` |
| Active Directory | Active Directory Group Policies | `ad.group_policies` |
| PKI | AD CS Certificate Logs | `certlog` |
| Database | MSSQL Error Log | `mssql.errorlog` |
| Credentials | LSA Secrets | `lsa.secrets` |
| Credentials | Default Passwords | `defaultpassword.defaultpassword` |
| Credentials | Winlogon Credentials | `winlogon.winlogon` |
| Credentials | Credential History | `credhist.credhist` |
| Credentials | DPAPI Key Providers | `dpapi.keyprovider` |

---

## Linux Artifacts

| Category | Artifact | Key |
|----------|----------|-----|
| Persistence | Cron Jobs | `cronjobs` |
| Persistence | Systemd Services | `services` |
| Shell History | Command History | `commandhistory` |
| Shell History | Bash History | `bash_history` |
| Shell History | Zsh History | `zsh_history` |
| Shell History | Fish History | `fish_history` |
| Shell History | Python History | `python_history` |
| Authentication | Login Records (wtmp) | `wtmp` |
| Authentication | Failed Logins (btmp) | `btmp` |
| Authentication | Last Login Records | `lastlog` |
| Authentication | User Accounts | `users` |
| Authentication | Groups | `groups` |
| Authentication | Sudoers Config | `sudoers` |
| Authentication | Shadow Password Hashes | `passwords` |
| Network | Network Interfaces | `network.interfaces` |
| Network | iptables and UFW Rules | `iptables` |
| Network | DHCP Lease Evidence | `network.dhcp` |
| Network | TCP Sockets | `sockets.tcp` |
| Network | UDP Sockets | `sockets.udp` |
| Network | Raw Sockets | `sockets.raw` |
| Network | Packet Sockets | `sockets.packet` |
| Network | Unix Domain Sockets | `sockets.unix` |
| Logs | Syslog | `syslog` |
| Logs | Systemd Journal | `journalctl` |
| Logs | Package History | `packagemanager` |
| Logs | Authentication Logs | `authlog` |
| Logs | Linux Audit Logs | `audit` |
| Logs | Atop Logs | `atop` |
| SSH | SSH Authorized Keys | `ssh.authorized_keys` |
| SSH | SSH Known Hosts | `ssh.known_hosts` |
| Software | Desktop Applications | `applications` |
| User Activity | Recently Used Files | `recently_used` |
| User Activity | Trash | `trash` |
| Process | Process Command Lines | `cmdline` |
| Process | Process Environment | `environ` |
| Process | Processes | `processes` |
| System | Kernel Modules | `sysmodules` |
| Package Management | APT Logs | `apt.logs` |
| Package Management | DPKG Logs | `dpkg.log` |
| Package Management | DPKG Package Status | `dpkg.status` |
| Package Management | YUM Logs | `yum.logs` |
| Package Management | Zypper Logs | `zypper.logs` |
| Package Management | Snap Packages | `snap` |
| Virtualization | Proxmox VM Inventory | `vmlist` |

---

## Special Handling Notes

- **EVTX auto-splitting:** When Windows Event Logs are parsed, AIFT automatically splits the output into separate CSV files per event channel (for example, Security, System, Application, Sysmon). Very large channels may rotate into `_partN` files; all rotated parts for the same channel use the same CSV header/schema, so columns line up across the split. Each channel is analyzed independently.
- **Large artifacts:** MFT and USN Journal can produce millions of records. They are streamed to CSV and are not selected by the current Recommended profile.
- **Parse-only defaults:** Some high-volume or sensitive artifacts are selected by Recommended but default to `parse_only`, so they produce CSV output without being sent to AI unless you change the mode.
- **AI data feeding:** Before sending data to the AI, AIFT applies the user-selected AI Date Filter to every artifact selected for AI analysis, keeps rows without parseable timestamps, applies column projection and deduplication, and computes statistics. If the retained data exceeds the model context budget, including provider inline-attachment fallback, AIFT analyzes it with row-boundary chunking and hierarchical merging rather than sampling or truncating rows.
