# Artifact Profiles

Artifact profiles are JSON presets that define which forensic artifacts to parse and analyze. They let you quickly apply a curated selection instead of choosing artifacts individually each time.

## Using Profiles

On the artifact selection step of the wizard, you can load a profile to pre-fill the artifact checkboxes. The profile sets both **which artifacts** are selected and **their processing mode** (parse and analyze with AI, or parse only).

In multi-image cases, profiles are applied to the currently active image tab. Use **Apply Recommended to All** or **Apply Current Selection to All** to copy matching selections across image tabs. See [[Multi-Image Analysis|Multi-Image-Analysis]] for details on per-image artifact selection.

### Loading a Profile

Use `GET /api/artifact-profiles` to retrieve all available profiles (built-in and custom). In the UI, profiles appear in a dropdown — selecting one applies its artifact selections.

Built-in profiles are listed first (`recommended`, then `all`), followed by custom profiles.

### Creating a Custom Profile

Use `POST /api/artifact-profiles` with a JSON body:

```json
{
  "name": "My Custom Profile",
  "artifact_options": [
    {"artifact_key": "prefetch", "mode": "parse_and_ai"},
    {"artifact_key": "amcache", "mode": "parse_and_ai"},
    {"artifact_key": "shimcache", "mode": "parse_only"},
    {"artifact_key": "evtx", "mode": "parse_and_ai"}
  ]
}
```

**Name rules:**
- 1-64 characters
- Must start with a letter or number
- Allowed characters: letters, numbers, spaces, periods, underscores, hyphens
- The names "recommended" and "all" are reserved and cannot be overwritten

If a profile file with the same name already exists, a numeric suffix is appended automatically (e.g., `my_profile_1.json`).

### Processing Modes

Each artifact in a profile has one of two modes:

| Mode | Description |
|------|-------------|
| `parse_and_ai` | Parse the artifact from the disk image **and** include it in AI analysis |
| `parse_only` | Parse the artifact but **exclude** it from AI analysis |

For headless triage runs (CLI, REST automation, and MCP), the selected profile must include at least one artifact in `parse_and_ai` mode, and at least one AI-selected artifact must be parseable for the processed evidence. Profiles that contain only `parse_only` artifacts, or whose AI-selected artifacts do not match the evidence OS/artifact set, fail before AI analysis with a "No analyzable AI artifacts" error.

## Built-in Profiles

AIFT includes two built-in profiles: `recommended` and `all`.

The built-in `recommended` profile is OS-aware and generated from artifact prompt metadata (each artifact's prompt front matter carries a `recommended` flag; `recommended.json` is regenerated from it and never hand-edited). It is a deliberately lean, **high-signal triage core**: it leaves out many valuable but high-volume or lower-triage artifacts to keep parsing and AI analysis faster and cheaper. Whenever it is loaded or used, AIFT surfaces a [coverage advisory](#coverage-advisory) reminding you to also select artifacts for your own investigative needs.

- Windows Recommended currently selects **17 Windows artifacts**, all in `parse_and_ai` mode: `runkeys`, `tasks`, `services`, `shimcache`, `amcache`, `bam`, `userassist`, `recyclebin`, `browser.history`, `browser.downloads`, `powershell_history`, `jumplist.automatic_destination`, `jumplist.custom_destination`, `shellbags`, `sam`, `defender.quarantine`, and `network_history`.
- Linux Recommended currently selects **35 Linux artifacts**. `passwords` and `environ` default to `parse_only`; the other 33 default to `parse_and_ai`.
- Everything else defaults to `not selected`. High-value but high-volume or lower-triage artifacts left out by default — for example `evtx`, `prefetch`, `mft`, `usnjrnl`, the `mru.*` set, most Defender logs, `journalctl`, and `audit` — can be added back through a custom profile or the `all` profile whenever your investigation needs them. The per-key tables below give the exact default for every artifact.

The built-in `all` profile selects every registered artifact in `parse_and_ai` mode. Because Windows and Linux both expose a `services` key, profile summaries report 103 unique artifact keys for `all`.

Built-in profile names `recommended` and `all` are reserved and cannot be overwritten. Built-ins are listed first (`recommended`, then `all`), followed by custom profiles.

### Coverage advisory

Because the recommended profile intentionally trades coverage for speed and cost, AIFT shows an advisory whenever the built-in `recommended` profile is loaded or used:

> The recommended profile deliberately omits some valuable artifacts to keep parsing and AI analysis faster and less expensive. Always select artifacts based on your own investigative needs.

The advisory reaches every entry point:

- **GUI** — shown as a warning when Recommended is applied via the dropdown, the single-image quick button, or the multi-image apply-to-all presets.
- **Profile listings** — carried in a `notice` field on the recommended profile (`GET /api/artifact-profiles`, `aift_cli.py --list-profiles`, MCP `aift_list_profiles`).
- **Runs** — carried as a run `notice` (the CLI "Notes:" section and the REST/MCP run-status payloads). Notices are kept separate from warnings, so the advisory never affects run success or the CLI exit code.

Supplying your own profile file named `recommended` does not trigger the advisory — only the built-in profile does.

## Profile Storage

Profiles saved or listed by the web UI, `GET /api/artifact-profiles`, `aift_cli.py --list-profiles`, and MCP `aift_list_profiles` are stored under `<AIFT project root>/profile/`. The active `config_path` or `--config` value does not change the profile directory.

```
profile/
  builtin/
    recommended.json  # Built-in, regenerated when profiles are listed
    all.json          # Built-in, regenerated when profiles are listed
  my_custom.json      # User-created
  quick_triage.json   # User-created
```

Custom profiles are stored directly under `profile/`; built-in profiles are stored under `profile/builtin/`.

For headless runs, the selected profile may also be an existing JSON file path. Pass the path via `aift_cli.py --profile <path>`, REST automation `profile_name`, or MCP `aift_start_triage.profile_name`. External profile files are loaded for that run only and are not included in the saved-profile list unless they are placed in `<AIFT project root>/profile/`.

## Profile File Format

Each profile is a JSON file with this schema:

```json
{
  "name": "Profile Display Name",
  "builtin": false,
  "artifact_options": [
    {
      "artifact_key": "artifact_identifier",
      "mode": "parse_and_ai"
    }
  ]
}
```

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Display name shown in the UI |
| `builtin` | boolean | `true` for built-in profiles, `false` for custom profiles |
| `artifact_options` | array | List of artifact selections |
| `artifact_options[].artifact_key` | string | Artifact identifier (e.g., `prefetch`, `browser.history`) |
| `artifact_options[].mode` | string | Either `parse_and_ai` or `parse_only` |

Profiles must use `artifact_options`; `selections` is no longer accepted as an alias. Each `artifact_options` item must contain only `artifact_key` and `mode`, where `mode` is `parse_and_ai` or `parse_only`.

## Available Artifact Keys

These are all the valid artifact keys you can use in profiles. The Recommended Default column shows what the current built-in `recommended` profile does with each key.

### Windows Artifact Keys

| Key | Display Name | Category | Recommended Default |
|-----|--------------|----------|---------------------|
| `runkeys` | Run/RunOnce Keys | Persistence | `parse_and_ai` |
| `tasks` | Scheduled Tasks | Persistence | `parse_and_ai` |
| `services` | Services | Persistence | `parse_and_ai` |
| `cim` | WMI Persistence | Persistence | `not selected` |
| `shimcache` | Shimcache | Execution | `parse_and_ai` |
| `amcache` | Amcache | Execution | `parse_and_ai` |
| `prefetch` | Prefetch | Execution | `not selected` (valuable but can be very large) |
| `bam` | BAM/DAM | Execution | `parse_and_ai` |
| `userassist` | UserAssist | Execution | `parse_and_ai` |
| `evtx` | Windows Event Logs | Event Logs | `not selected` |
| `defender.evtx` | Defender Logs | Event Logs | `not selected` |
| `mft` | MFT | File System | `not selected` |
| `usnjrnl` | USN Journal | File System | `not selected` |
| `recyclebin` | Recycle Bin | File System | `parse_and_ai` |
| `browser.history` | Browser History | User Activity | `parse_and_ai` |
| `browser.downloads` | Browser Downloads | User Activity | `parse_and_ai` |
| `powershell_history` | PowerShell History | User Activity | `parse_and_ai` |
| `activitiescache` | Activities Cache | User Activity | `not selected` |
| `jumplist.automatic_destination` | Automatic Jump Lists | User Activity | `parse_and_ai` |
| `jumplist.custom_destination` | Custom Jump Lists | User Activity | `parse_and_ai` |
| `sru.network_data` | SRUM Network Data | Network | `not selected` |
| `sru.application` | SRUM Application | Network | `not selected` |
| `shellbags` | Shellbags | Registry | `parse_and_ai` |
| `usb` | USB History | Registry | `not selected` |
| `muicache` | MUIcache | Registry | `not selected` |
| `sam` | SAM Users | Security | `parse_and_ai` |
| `defender.quarantine` | Defender Quarantine | Security | `parse_and_ai` |
| `lnk` | LNK Files | User Activity | `not selected` |
| `mru.run` | Run Dialog MRU | User Activity | `not selected` |
| `mru.recentdocs` | Recent Documents MRU | User Activity | `not selected` |
| `mru.opensave` | Open/Save MRU | User Activity | `not selected` |
| `mru.lastvisited` | Last Visited MRU | User Activity | `not selected` |
| `mru.acmru` | Search MRU | User Activity | `not selected` |
| `mru.networkdrive` | Mapped Network Drive MRU | User Activity | `not selected` |
| `mru.mstsc` | RDP Connection MRU | User Activity | `not selected` |
| `mru.msoffice` | Office MRU | User Activity | `not selected` |
| `firewall.rules` | Windows Firewall Rules | Network | `not selected` |
| `firewall.logs` | Windows Firewall Logs | Network | `not selected` |
| `defender.exclusions` | Defender Exclusions | Security | `not selected` |
| `defender.mplog` | Defender MpLog | Security | `not selected` |
| `defender.mpcmdrun` | Defender MpCmdRun Logs | Security | `not selected` |
| `recentfilecache` | RecentFileCache | Execution | `not selected` |
| `startupinfo` | StartupInfo | Execution | `not selected` |
| `wer` | Windows Error Reporting | Execution | `not selected` |
| `wua_history` | Windows Update History | System | `not selected` |
| `thumbcache` | Thumbcache and Iconcache | User Activity | `not selected` |
| `network_history` | Network History | Network | `parse_and_ai` |
| `trusteddocs` | Office Trusted Documents | User Activity | `not selected` |
| `auditpol` | Audit Policy | Security | `not selected` |
| `ual` | User Access Logging | Server | `not selected` |
| `ad.users` | Active Directory Users | Active Directory | `not selected` |
| `ad.computers` | Active Directory Computers | Active Directory | `not selected` |
| `ad.group_policies` | Active Directory Group Policies | Active Directory | `not selected` |
| `certlog` | AD CS Certificate Logs | PKI | `not selected` |
| `mssql.errorlog` | MSSQL Error Log | Database | `not selected` |
| `lsa.secrets` | LSA Secrets | Credentials | `not selected` |
| `defaultpassword.defaultpassword` | Default Passwords | Credentials | `not selected` |
| `winlogon.winlogon` | Winlogon Credentials | Credentials | `not selected` |
| `credhist.credhist` | Credential History | Credentials | `not selected` |
| `dpapi.keyprovider` | DPAPI Key Providers | Credentials | `not selected` |

### Linux Artifact Keys

| Key | Display Name | Category | Recommended Default |
|-----|--------------|----------|---------------------|
| `cronjobs` | Cron Jobs | Persistence | `parse_and_ai` |
| `services` | Systemd Services | Persistence | `parse_and_ai` |
| `commandhistory` | Command History | Shell History | `not selected` |
| `bash_history` | Bash History | Shell History | `parse_and_ai` |
| `zsh_history` | Zsh History | Shell History | `parse_and_ai` |
| `fish_history` | Fish History | Shell History | `parse_and_ai` |
| `python_history` | Python History | Shell History | `parse_and_ai` |
| `wtmp` | Login Records (wtmp) | Authentication | `parse_and_ai` |
| `btmp` | Failed Logins (btmp) | Authentication | `parse_and_ai` |
| `lastlog` | Last Login Records | Authentication | `parse_and_ai` |
| `users` | User Accounts | Authentication | `parse_and_ai` |
| `groups` | Groups | Authentication | `parse_and_ai` |
| `sudoers` | Sudoers Config | Authentication | `parse_and_ai` |
| `network.interfaces` | Network Interfaces | Network | `parse_and_ai` |
| `syslog` | Syslog | Logs | `parse_and_ai` |
| `journalctl` | Systemd Journal | Logs | `not selected` |
| `packagemanager` | Package History | Logs | `not selected` |
| `ssh.authorized_keys` | SSH Authorized Keys | SSH | `parse_and_ai` |
| `ssh.known_hosts` | SSH Known Hosts | SSH | `parse_and_ai` |
| `authlog` | Authentication Logs | Logs | `parse_and_ai` |
| `audit` | Linux Audit Logs | Logs | `not selected` |
| `atop` | Atop Logs | Logs | `not selected` |
| `iptables` | iptables and UFW Rules | Network | `parse_and_ai` |
| `network.dhcp` | DHCP Lease Evidence | Network | `parse_and_ai` |
| `passwords` | Shadow Password Hashes | Authentication | `parse_only` |
| `applications` | Desktop Applications | Software | `parse_and_ai` |
| `recently_used` | Recently Used Files | User Activity | `parse_and_ai` |
| `trash` | Trash | User Activity | `parse_and_ai` |
| `cmdline` | Process Command Lines | Process | `parse_and_ai` |
| `environ` | Process Environment | Process | `parse_only` |
| `processes` | Processes | Process | `parse_and_ai` |
| `sysmodules` | Kernel Modules | System | `parse_and_ai` |
| `sockets.tcp` | TCP Sockets | Network | `parse_and_ai` |
| `sockets.udp` | UDP Sockets | Network | `parse_and_ai` |
| `sockets.raw` | Raw Sockets | Network | `not selected` |
| `sockets.packet` | Packet Sockets | Network | `not selected` |
| `sockets.unix` | Unix Domain Sockets | Network | `not selected` |
| `apt.logs` | APT Logs | Package Management | `parse_and_ai` |
| `dpkg.log` | DPKG Logs | Package Management | `parse_and_ai` |
| `dpkg.status` | DPKG Package Status | Package Management | `not selected` |
| `yum.logs` | YUM Logs | Package Management | `parse_and_ai` |
| `zypper.logs` | Zypper Logs | Package Management | `parse_and_ai` |
| `snap` | Snap Packages | Package Management | `parse_and_ai` |
| `vmlist` | Proxmox VM Inventory | Virtualization | `parse_and_ai` |
