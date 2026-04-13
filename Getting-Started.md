# Getting Started: Your First Analysis

This guide walks you through a complete forensic triage analysis using AIFT's 5-step wizard. Start the application with `python aift.py` and follow along.

> **Tip:** If you don't have a forensic image handy, the public NIST test image is a good starting point:
> [Compromised Windows Server 2022 Simulation](https://cfreds.nist.gov/all/BenjaminDonnachie/CompromisedWindowsServer2022simulation)

---

## Step 1 -- Evidence

### Case Name

Enter an optional case reference name. If left blank, AIFT generates a UUID-based case identifier automatically.

### Evidence Source

Each image form lets you choose one of two modes:

**Upload File** (default) -- Drag and drop files onto the dropzone or click to browse. You can select multiple files at once (required for split image segments like `.E01` + `.E02`). Supported formats include:

- **EWF (EnCase):** `.E01` through `.E09`, `.Ex01`, `.S01`, `.L01`
- **Raw images:** `.dd`, `.img`, `.raw`, `.bin`, `.iso`, `.000` through `.999`
- **Virtual machine disks:** `.vmdk`, `.vhd`, `.vhdx`, `.vdi`, `.qcow2`, and associated VM config files (`.vmx`, `.vbox`, `.ovf`, `.ova`, etc.)
- **Proprietary:** `.asdf`, `.asif`, `.ad1`
- **Archives:** `.zip`, `.7z`, `.tar`, `.tar.gz`, `.tar.bz2`

**Local Path** -- For large evidence files (over ~2 GB) where uploading through the browser is impractical, enter the file or directory path directly. AIFT reads the evidence in-place in read-only mode; it is never modified.

### Adding Multiple Images

To analyze multiple systems in a single case, click the **Add Image** button below the first image form. Each image gets its own form with:

- An optional **label** (e.g., "DC01", "Workstation-PC05") to identify it throughout the analysis and report.
- Independent evidence source selection (upload or path mode, per image).
- A **Remove** button to delete the form (at least one image must remain).

Images are numbered automatically and renumbered when added or removed. You can mix Windows and Linux images in the same case.

### What Happens During Intake

After submitting, AIFT processes each image:

1. Computes **SHA-256** and **MD5** hashes of the evidence file (displayed as "N/A" for directories), unless hashing is disabled in Settings → Advanced.
2. Opens the image with the **Dissect** framework.
3. Extracts **image metadata**: hostname, operating system, domain, IP addresses, and timezone.
4. Scans for **available artifacts** to populate the selection checklist in the next step.
5. Logs everything to the case's append-only audit trail.

A progress bar with elapsed time is shown during this process. Once complete, a metadata summary card appears for each image showing hostname, OS, and the SHA-256 hash, and the wizard advances to Step 2.

---

## Step 2 -- Artifacts

### Artifact Selection

AIFT presents OS-specific artifacts based on the detected image type: **25 Windows artifacts** organized into 8 categories, or **19 Linux artifacts** organized into 6 categories. Each artifact has a checkbox and a mode dropdown:

- **Parse and use in AI** -- Parse the artifact and include it in AI analysis (default).
- **Parse only** -- Parse the artifact to CSV but exclude it from AI analysis.

Artifacts not found in the evidence image are grayed out and disabled.

#### Windows Artifacts

##### Persistence (4)
| Artifact | Key |
|---|---|
| Run/RunOnce Keys | `runkeys` |
| Scheduled Tasks | `tasks` |
| Services | `services` |
| WMI Persistence | `cim` |

##### Execution (5)
| Artifact | Key |
|---|---|
| Shimcache | `shimcache` |
| Amcache | `amcache` |
| Prefetch | `prefetch` |
| BAM/DAM | `bam` |
| UserAssist | `userassist` |

##### Event Logs (2)
| Artifact | Key |
|---|---|
| Windows Event Logs | `evtx` |
| Defender Logs | `defender.evtx` |

##### File System (3)
| Artifact | Key |
|---|---|
| MFT | `mft` |
| USN Journal | `usnjrnl` |
| Recycle Bin | `recyclebin` |

##### User Activity (4)
| Artifact | Key |
|---|---|
| Browser History | `browser.history` |
| Browser Downloads | `browser.downloads` |
| PowerShell History | `powershell_history` |
| Activities Cache | `activitiescache` |

##### Network (2)
| Artifact | Key |
|---|---|
| SRUM Network Data | `sru.network_data` |
| SRUM Application | `sru.application` |

##### Registry (3)
| Artifact | Key |
|---|---|
| Shellbags | `shellbags` |
| USB History | `usb` |
| MUIcache | `muicache` |

##### Security (2)
| Artifact | Key |
|---|---|
| SAM Users | `sam` |
| Defender Quarantine | `defender.quarantine` |

#### Linux Artifacts

##### Persistence (2)
| Artifact | Key |
|---|---|
| Cron Jobs | `cronjobs` |
| Systemd Services | `services` |

##### Shell History (4)
| Artifact | Key |
|---|---|
| Bash History | `bash_history` |
| Zsh History | `zsh_history` |
| Fish History | `fish_history` |
| Python History | `python_history` |

##### Authentication (6)
| Artifact | Key |
|---|---|
| Login Records (wtmp) | `wtmp` |
| Failed Logins (btmp) | `btmp` |
| Last Login Records | `lastlog` |
| User Accounts | `users` |
| Groups | `groups` |
| Sudoers Config | `sudoers` |

##### Network (1)
| Artifact | Key |
|---|---|
| Network Interfaces | `network.interfaces` |

##### Logs (3)
| Artifact | Key |
|---|---|
| Syslog | `syslog` |
| Systemd Journal | `journalctl` |
| Package History | `packagemanager` |

##### SSH (2)
| Artifact | Key |
|---|---|
| SSH Authorized Keys | `ssh.authorized_keys` |
| SSH Known Hosts | `ssh.known_hosts` |

### Multi-Image Artifact Tabs

When multiple images are loaded, the artifact selection step switches to a **tabbed interface**. Each tab corresponds to one image and shows OS-specific artifacts for that image. Click a tab to switch between images and configure artifacts independently.

Two bulk operations are available for multi-image cases:

- **Apply Recommended to All** -- Applies the built-in Recommended profile to every image's artifact panel.
- **Apply Current Selection to All** -- Copies the active tab's artifact selections to all other image panels. OS-specific artifacts that don't exist in a target image are left unchanged.

### Presets and Profiles

- **Recommended** -- Click to load a built-in quick-triage profile. For Windows images, this selects 21 of 25 artifacts in "Parse and use in AI" mode, excluding MFT, USN Journal, Windows Event Logs, and Defender Logs. For Linux images, all 19 artifacts are included. Large-dataset artifacts can still be selected manually in "Parse only" mode.
- **Clear All** -- Uncheck all artifacts.
- **Save Profile** -- Save your current selection as a named profile for reuse.
- **Load Profile** -- Load a previously saved profile from the dropdown.

Profile names must be 1--64 characters (alphanumeric, spaces, dots, underscores, hyphens). The name "recommended" is reserved.

### Date Range Filter (Optional)

Set a **begin date** and **end date** to narrow AI analysis of large, time-based artifacts (MFT, EVTX). This filter applies only to AI analysis context, not to parsing -- all records are always parsed to CSV. A configurable buffer (default +/- 7 days) is applied around your date range. Leave both fields empty to analyze all records.

Click **"Parse Selected"** to proceed.

---

## Step 3 -- Parsing

AIFT parses each selected artifact sequentially in a background thread.

### Single-Image Progress

For single-image cases, the UI shows:

- An **overall progress bar** (percentage of artifacts completed).
- A **per-artifact table** with columns for artifact name, status, and record count.
- Status progression: **Waiting** -> **Parsing** -> **Completed** or **Failed**.
- Record counts update in real time as rows are streamed to CSV.

### Multi-Image Progress

For multi-image cases, each image gets its own **progress section** with:

- An image header showing the label and current status (Parsing / Completed / Failed).
- A per-artifact table within each image section.
- An overall progress bar aggregating completion across all images and artifacts.

Each image is parsed via its own SSE stream, so progress updates are independent.

Progress is delivered via **Server-Sent Events (SSE)**. If the connection drops, the UI retries up to 10 times with exponential backoff.

### If an Artifact Fails

Individual artifact failures do **not** halt the overall process. The failed artifact shows a "Failed" status with an error message, and parsing continues with the remaining artifacts. In multi-image cases, a failure in one image does not affect the others. Common reasons for failure include the artifact not being present on the image or encountering corrupted data.

### Cancel Button

Click **"Cancel Parsing"** to abort. The wizard stays on Step 3 so you can adjust your selection and retry.

Once all artifacts are parsed, the wizard **auto-advances** to Step 4.

---

## Step 4 -- Analysis

### Investigation Context

Write a description of what you are investigating in the **Investigation Context** text area. This is sent to the AI along with the parsed artifact data. A good prompt includes:

- **Date ranges** of interest (e.g., "between January 5 and January 12, 2026").
- **Indicators of compromise (IOCs)** such as IP addresses, file hashes, domain names, or process names.
- **Investigation hypothesis** (e.g., "We suspect unauthorized RDP access followed by lateral movement").
- **Specific questions** (e.g., "Were any new services installed?" or "What ran from the Temp directory?").

The text area placeholder shows example prompts for unauthorized access, malware, and data exfiltration scenarios. Investigation context is truncated to 2,000 characters server-side.

### AI Provider

The current AI provider is shown below the text area (e.g., "AI provider: claude"). Click the **"Settings"** link to change providers or configure API keys without leaving this screen.

### Running the Analysis

Click **"Run Analysis"**. AIFT sends each artifact marked "Parse and use in AI" to the configured AI provider with:

- A forensic analysis system prompt (enforcing citation of evidence, confidence ratings, and no fabrication).
- Filtered and sampled artifact data (statistics, anomaly-flagged rows, and a representative sample -- not the entire CSV).
- Your investigation context.

Results stream in via SSE:

- **Per-artifact analysis cards** appear in real time with markdown-formatted findings. In multi-image cases, cards are grouped under their respective image headers.
- **Thinking blocks** (Claude-specific extended reasoning) are displayed if the model provides them.
- **Per-image executive summaries** are generated after all artifacts for each image complete.
- **Cross-system correlation** (multi-image only) is generated after all per-image summaries, identifying lateral movement, shared IOCs, and a multi-system timeline.
- The **model name and provider** are shown with the results.

### Cancel Button

Click **"Cancel Analysis"** to abort. The wizard stays on Step 4 for retry.

Once analysis completes, the wizard **auto-advances** to Step 5.

---

## Step 5 -- Results

### Executive Summary

A high-level summary card at the top presents the AI's overall findings. In multi-image cases, this includes the cross-system correlation summary, with per-image summaries available in collapsible sections below.

### Per-Artifact Findings

Below the summary, each artifact has a **collapsible details card** (the first is expanded by default). Click to expand or collapse individual findings. Content is rendered as formatted markdown. In multi-image cases, findings are grouped by image with image labels as section headers.

### Evidence Integrity

The report includes evidence metadata (hostname, OS, domain, IPs) and **hash verification**. AIFT re-computes the SHA-256 hash of the original evidence file and compares it against the hash recorded at intake. The result is shown as **PASS** (hashes match), **FAIL** (evidence was modified), or **SKIPPED** (hashing was disabled in Settings → Advanced). In multi-image cases, each image is verified independently.

### Downloads

- **Download Report (HTML)** -- Generates a self-contained HTML forensic report with all CSS inlined. The report includes: case metadata, evidence hashes, hash verification result, investigation context, per-artifact findings, executive summary (and cross-system analysis for multi-image cases), and the complete audit log. The report can be opened in any browser as a standalone file.
- **Download CSVs (ZIP)** -- Bundles all parsed artifact CSVs into a ZIP archive. Multi-image cases organize CSVs into subdirectories by image label.

### Chat with AI

Click **"Show Chat"** to open a follow-up chat panel. Ask questions about the findings, request timeline clarifications, or explore specific artifacts further. Responses stream in real time. Use **"Clear Chat"** to reset the conversation.

### Starting Over

Click **"New Analysis"** to return to Step 1 and begin a new case.

---

## Tips

- **Start with the Recommended profile** if you are unsure which artifacts to select. It covers the most useful artifacts while keeping AI context manageable.
- **Use the date range filter** when you know the approximate timeframe of the incident. This focuses the AI analysis on relevant records.
- **Be specific in your investigation context.** The more detail you provide (dates, IOCs, hypotheses), the more targeted and useful the AI analysis will be.
- **Parse-only mode** is useful for high-volume artifacts like MFT and full Windows Event Logs. You get the CSV export for manual review without consuming AI context window budget.
- **Check the hash verification** in the results. A PASS confirms the evidence was not altered during analysis. If it shows SKIPPED, hashing was disabled in Settings → Advanced.
- The AI analysis includes a **disclaimer** that findings require human verification. Always cross-reference AI conclusions against the source CSVs.
