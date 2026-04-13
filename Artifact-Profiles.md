# Artifact Profiles

Artifact profiles are JSON presets that define which forensic artifacts to parse and analyze. They let you quickly apply a curated selection instead of choosing artifacts individually each time.

## Using Profiles

On the artifact selection step of the wizard, you can load a profile to pre-fill the artifact checkboxes. The profile sets both **which artifacts** are selected and **their processing mode** (parse and analyze with AI, or parse only).

In multi-image cases, profiles are applied to the currently active image tab. Use **Apply Recommended to All** or **Apply Current Selection to All** to propagate selections across all images. See [[Multi-Image Analysis|Multi-Image-Analysis]] for details on per-image artifact selection.

### Loading a Profile

Use `GET /api/artifact-profiles` to retrieve all available profiles (built-in and custom). In the UI, profiles appear in a dropdown — selecting one applies its artifact selections.

Profiles are sorted alphabetically, with the built-in "Recommended" profile always listed first.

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
- The name "recommended" is reserved and cannot be overwritten

If a profile file with the same name already exists, a numeric suffix is appended automatically (e.g., `my_profile_1.json`).

### Processing Modes

Each artifact in a profile has one of two modes:

| Mode | Description |
|------|-------------|
| `parse_and_ai` | Parse the artifact from the disk image **and** include it in AI analysis |
| `parse_only` | Parse the artifact but **exclude** it from AI analysis |

## Built-in "Recommended" Profile

The recommended profile is OS-aware — it automatically adjusts based on whether the evidence image is Windows or Linux.

### Windows Recommended (21 of 25 artifacts)

| Category | Artifacts |
|----------|-----------|
| **Persistence** | Run/RunOnce Keys, Scheduled Tasks, Services, WMI Persistence |
| **Execution** | Shimcache, Amcache, Prefetch, BAM/DAM, UserAssist |
| **File System** | Recycle Bin |
| **User Activity** | Browser History, Browser Downloads, PowerShell History, Activities Cache |
| **Network** | SRUM Network Data, SRUM Application |
| **Registry** | Shellbags, USB History, MUIcache |
| **Security** | SAM Users, Defender Quarantine |

All included artifacts use `parse_and_ai` mode.

#### Excluded Windows Artifacts (4)

| Artifact | Why Excluded |
|----------|-------------|
| **MFT** (Master File Table) | Can yield millions of records; very slow to parse and exceeds reasonable AI token budgets |
| **USN Journal** | Extremely high volume; same concerns as MFT |
| **Windows Event Logs (EVTX)** | Can contain millions of entries; expensive to parse and analyze |
| **Defender Logs** | High-volume event log; same concerns as EVTX |

These four artifacts are excluded because they generate massive datasets that significantly increase both parsing time and AI token consumption. You can always add them individually or create a custom profile that includes them.

### Linux Recommended (all 19 artifacts)

| Category | Artifacts |
|----------|-----------|
| **Persistence** | Cron Jobs, Systemd Services |
| **Shell History** | Bash History, Zsh History, Fish History, Python History |
| **Authentication** | Login Records (wtmp), Failed Logins (btmp), Last Login Records, User Accounts, Groups, Sudoers Config |
| **Network** | Network Interfaces |
| **Logs** | Syslog, Systemd Journal, Package History |
| **SSH** | SSH Authorized Keys, SSH Known Hosts |

All Linux artifacts use `parse_and_ai` mode. None are excluded by default because Linux artifacts generally produce smaller datasets than their Windows counterparts (MFT, EVTX).

## Profile Storage

Profiles are stored as JSON files in the `profile/` directory (relative to the config file location):

```
profile/
├── recommended.json    ← Built-in, auto-generated if missing
├── my_custom.json      ← User-created
└── quick_triage.json   ← User-created
```

The recommended profile is automatically regenerated on disk whenever profiles are listed, ensuring it always reflects the current artifact registry.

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
| `builtin` | boolean | `true` for the built-in recommended profile, `false` for custom profiles |
| `artifact_options` | array | List of artifact selections |
| `artifact_options[].artifact_key` | string | Artifact identifier (e.g., `prefetch`, `browser.history`) |
| `artifact_options[].mode` | string | Either `parse_and_ai` or `parse_only` |

For backward compatibility, the `selections` field is also accepted as an alias for `artifact_options`.

## Available Artifact Keys

These are all the valid artifact keys you can use in profiles.

### Windows Artifact Keys

| Key | Display Name | Category |
|-----|-------------|----------|
| `runkeys` | Run/RunOnce Keys | Persistence |
| `tasks` | Scheduled Tasks | Persistence |
| `services` | Services | Persistence |
| `cim` | WMI Persistence | Persistence |
| `shimcache` | Shimcache | Execution |
| `amcache` | Amcache | Execution |
| `prefetch` | Prefetch | Execution |
| `bam` | BAM/DAM | Execution |
| `userassist` | UserAssist | Execution |
| `evtx` | Windows Event Logs | Event Logs |
| `defender.evtx` | Defender Logs | Event Logs |
| `mft` | MFT | File System |
| `usnjrnl` | USN Journal | File System |
| `recyclebin` | Recycle Bin | File System |
| `browser.history` | Browser History | User Activity |
| `browser.downloads` | Browser Downloads | User Activity |
| `powershell_history` | PowerShell History | User Activity |
| `activitiescache` | Activities Cache | User Activity |
| `sru.network_data` | SRUM Network Data | Network |
| `sru.application` | SRUM Application | Network |
| `shellbags` | Shellbags | Registry |
| `usb` | USB History | Registry |
| `muicache` | MUIcache | Registry |
| `sam` | SAM Users | Security |
| `defender.quarantine` | Defender Quarantine | Security |

### Linux Artifact Keys

| Key | Display Name | Category |
|-----|-------------|----------|
| `cronjobs` | Cron Jobs | Persistence |
| `services` | Systemd Services | Persistence |
| `bash_history` | Bash History | Shell History |
| `zsh_history` | Zsh History | Shell History |
| `fish_history` | Fish History | Shell History |
| `python_history` | Python History | Shell History |
| `wtmp` | Login Records (wtmp) | Authentication |
| `btmp` | Failed Logins (btmp) | Authentication |
| `lastlog` | Last Login Records | Authentication |
| `users` | User Accounts | Authentication |
| `groups` | Groups | Authentication |
| `sudoers` | Sudoers Config | Authentication |
| `network.interfaces` | Network Interfaces | Network |
| `syslog` | Syslog | Logs |
| `journalctl` | Systemd Journal | Logs |
| `packagemanager` | Package History | Logs |
| `ssh.authorized_keys` | SSH Authorized Keys | SSH |
| `ssh.known_hosts` | SSH Known Hosts | SSH |
