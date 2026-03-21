# Artifact Profiles

Artifact profiles are JSON presets that define which forensic artifacts to parse and analyze. They let you quickly apply a curated selection instead of choosing artifacts individually each time.

## Using Profiles

On the artifact selection step of the wizard, you can load a profile to pre-fill the artifact checkboxes. The profile sets both **which artifacts** are selected and **their processing mode** (parse and analyze with AI, or parse only).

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

The recommended profile includes **21 artifacts** that provide broad forensic coverage while keeping parsing time and AI token usage manageable.

### Included Artifacts (21)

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

### Excluded Artifacts (4)

| Artifact | Why Excluded |
|----------|-------------|
| **MFT** (Master File Table) | Can yield millions of records; very slow to parse and exceeds reasonable AI token budgets |
| **USN Journal** | Extremely high volume; same concerns as MFT |
| **Windows Event Logs (EVTX)** | Can contain millions of entries; expensive to parse and analyze |
| **Defender Logs** | High-volume event log; same concerns as EVTX |

These four artifacts are excluded because they generate massive datasets that significantly increase both parsing time and AI token consumption. You can always add them individually or create a custom profile that includes them.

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

These are all the valid artifact keys you can use in profiles:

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
