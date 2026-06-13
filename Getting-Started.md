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

- **EWF (EnCase):** `.E01` through `.E99`, `.Ex01`, `.S01`, `.L01`. For split sets that continue past `.E99` (`.EAA` and beyond), use Local Path or Scan Directory mode.
- **Raw images:** `.dd`, `.img`, `.raw`, `.bin`, `.iso`, `.000` through `.999`
- **Virtual machine disks:** `.vmdk`, `.vhd`, `.vhdx`, `.vdi`, `.qcow2`, and associated VM config files (`.vmx`, `.vbox`, `.ovf`, `.ova`, etc.)
- **Proprietary:** `.asdf`, `.asif`, `.ad1`
- **Archives:** `.zip`, `.7z`, `.tar`, `.tar.gz`

**Local Path** -- For large evidence files (over ~2 GB) where uploading through the browser is impractical, enter the file or directory path directly. AIFT reads the evidence in-place in read-only mode; it is never modified.

**Scan Directory** -- Beneath the case name, enter an absolute local folder path and click **Scan Directory**. AIFT scans that folder with the same Dissect-aware discovery used by automation mode, shows progress and discovered targets, and creates one Local Path image card per target. This is separate from **Add Image**: Add Image creates a blank one-for-one evidence form, while Scan Directory scans only the folder path entered in the scan panel.

### Adding Multiple Images

To analyze multiple systems in a single case, click the **Add Image** button below the first image form. Each image gets its own form with:

- An optional **label** (e.g., "DC01", "Workstation-PC05") to identify it throughout the analysis and report.
- Independent evidence source selection (upload or path mode, per image).
- A **Remove** button to delete the form (at least one image must remain).

Images are numbered automatically and renumbered when added or removed. You can mix Windows and Linux images in the same case.

### What Happens During Intake

After submitting, AIFT processes each image:

1. Computes **SHA-256** and **MD5** hashes of the evidence file (displayed as "N/A" for directories), unless hashing is disabled in Settings → Advanced.
2. Extracts archives when needed and resolves the extracted target with Dissect-aware discovery before extension-based fallback.
3. Opens the image or triage package with the **Dissect** framework.
4. Extracts **image metadata**: hostname, operating system, domain, IP addresses, and timezone.
5. Scans for **parseable artifacts** to populate the selection checklist in the next step.
6. Logs everything to the case's append-only audit trail.

A progress bar with elapsed time is shown during this process. Once complete, a metadata summary card appears for each image showing hostname, OS, and the SHA-256 hash, and the wizard advances to Step 2.

---

## Step 2 -- Artifacts

### Artifact Selection

AIFT presents the primary OS-specific artifact checklist based on the detected image type. The current prompt-backed registry exposes **60 Windows artifact entries** and **44 Linux artifact entries**. Any parser-registered artifacts that are not part of the primary checklist appear in a collapsible **Advanced** section, grouped by artifact category. Each artifact has a checkbox and a mode dropdown:

- **Parse and use in AI** -- Parse the artifact and include it in AI analysis (default).
- **Parse only** -- Parse the artifact to CSV but exclude it from AI analysis.

Artifacts that are not parseable for the evidence image are grayed out and disabled. Parseable artifacts may still produce zero records. See [[Supported Artifacts|Supported-Artifacts]] for the current artifact key list.

### Multi-Image Artifact Tabs

When multiple images are loaded, the artifact selection step switches to a **tabbed interface**. Each tab corresponds to one image and shows OS-specific artifacts for that image, including any parseable **Advanced** artifacts grouped by category. Click a tab to switch between images and configure artifacts independently.

Two bulk operations are available for multi-image cases:

- **Apply Recommended to All** -- Applies the built-in Recommended profile to every image's artifact panel.
- **Apply Current Selection to All** -- Copies the active tab's checked state and mode only to artifacts with the same display identity: artifact key, OS/category, and visible label. This preserves mixed Windows/Linux artifacts that share a key but represent different artifacts, such as Windows **Services** and Linux **Systemd Services**; non-matching target artifacts are left unchanged.

### Presets and Profiles

- **Recommended** -- Click to load the built-in quick-triage profile — a lean, high-signal core of 17 Windows and 35 Linux artifacts. Loading it shows an advisory reminding you to also pick artifacts for your own investigation, since many valuable but high-volume artifacts are left out by default. A couple of sensitive Linux artifacts default to "Parse only" so they produce CSV output without being sent to AI unless you change the mode.
- **All** -- Click to load every registered artifact in "Parse and use in AI" mode.
- **Clear All** -- Uncheck all artifacts.
- **Save Profile** -- Save your current selection as a named profile for reuse.
- **Load Profile** -- Load a previously saved profile from the dropdown.

Profile names must be 1--64 characters (alphanumeric, spaces, dots, underscores, hyphens). The names "recommended" and "all" are reserved.

### Date Range Filter (Optional)

Set a **begin date** and **end date** to narrow AI analysis for every artifact selected for AI. This filter applies only to AI analysis context, not to parsing. Parsed CSVs preserve all rows by default, but a positive `analysis.artifact_csv_row_limit` intentionally caps parsed CSV output first. A 7-day buffer is applied before and after your selected range, and rows without parseable timestamps are kept. Leave both fields empty to analyze all records.

Click **"Parse Selected"** to proceed.

---

## Step 3 -- Parsing

AIFT parses each selected artifact sequentially in a background thread.

### Single-Image Progress

For single-image cases, the UI shows:

- An **overall progress bar** (percentage of artifacts completed).
- A **per-artifact table** with columns for artifact name, status, and record count.
- Status progression: **Waiting** -> **Parsing** -> **Completed** or **Failed**. Recoverable Dissect warnings set a **Warning** status on the affected artifact row and display the warning message while parsing continues; warning output is capped at 50 messages per parse run, with a summary line when more were suppressed.
- Record counts update in real time as rows are streamed to CSV.

### Multi-Image Progress

For multi-image cases, each image gets its own **progress section** with:

- An image header showing the label and current status (Parsing / Warning / Completed / Failed).
- A per-artifact table within each image section.
- An overall progress bar aggregating completion across all images and artifacts.

Each image is parsed via its own SSE stream, so progress updates are independent.

Progress is delivered via **Server-Sent Events (SSE)**. If the connection drops, the UI retries up to 10 times with exponential backoff.

### If an Artifact Fails

Individual artifact failures do **not** halt the overall process. The failed artifact shows a "Failed" status with an error message, and parsing continues with the remaining artifacts. In multi-image cases, a failure in one image does not affect the others. Common reasons for failure include the artifact not being present on the image or encountering corrupted data.

### Cancel Button

Click **"Cancel Parsing"** to abort. The wizard stays on Step 3 so you can adjust your selection and retry.

Once at least one selected artifact produces usable parsed CSV output, the wizard **auto-advances** to Step 4. If every selected artifact fails, AIFT marks parsing as failed with "No requested artifacts produced usable parsed output." If parsing succeeds but the selected artifacts produce no records to analyze, AIFT stays on Step 3, clears the analysis selection, and shows a no-records message so you can adjust the selection and retry. In multi-image cases, images without usable CSVs are excluded from the analysis snapshot; analysis can continue when at least one image has usable output.

After parsing completes, the artifact choices used for that parse become the analysis snapshot. If you return to Step 2 and change artifact checkboxes, per-artifact modes, profiles, or multi-image bulk selections, AIFT marks the parse out of date and blocks analysis until you click **Restart Parsing**.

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
- Selected-column, deduplicated artifact data. If the AI Date Filter was set, this data is narrowed by that range plus the 7-day buffer; otherwise all selected rows are included. Large retained datasets are chunked across multiple AI calls rather than sampled or truncated.
- Your investigation context.

Results stream in via SSE:

- **Per-artifact analysis cards** appear in real time with markdown-formatted findings. In multi-image cases, cards are grouped under their respective image headers.
- **Reasoning / thinking output** is shown in a collapsible **Reasoning** panel when the selected provider streams it, including Claude thinking, OpenAI-compatible reasoning fields, or local model `<think>` / `<reasoning>` blocks. Answer/finding text remains separate.
- **Per-image executive summaries** are generated after all artifacts for each image complete.
- **Cross-system correlation** (multi-image only) is generated after all per-image summaries, identifying lateral movement, shared IOCs, and a multi-system timeline.
- The **model name and provider** are shown with the results.

### Cancel Button

Click **"Cancel Analysis"** to abort. The wizard stays on Step 4 for retry. Starting or cancelling a new analysis invalidates outputs from any previous analysis for that case, including prior `analysis_results.json`, generated reports, and chat history. If the new run is cancelled or fails before producing current results, report downloads and chat remain unavailable until analysis completes successfully again.

Once analysis completes, the wizard **auto-advances** to Step 5.

---

## Step 5 -- Results

### Executive Summary

A high-level summary card at the top presents the AI's overall findings. In multi-image cases, this includes the cross-system correlation summary, with per-image summaries available in collapsible sections below.

### Per-Artifact Findings

Below the summary, each artifact has a **collapsible details card** (the first is expanded by default). Click to expand or collapse individual findings. Content is rendered as formatted markdown. In multi-image cases, findings are grouped by image with image labels as section headers.

### Evidence Integrity

The report includes evidence metadata (hostname, OS, domain, IPs) and **hash verification**. AIFT re-computes SHA-256 when integrity data is available and compares it against the hash recorded at intake. The result is shown as **PASS** (hashes match), **FAIL** (hash mismatch), **SKIPPED** (hashing was disabled in Settings → Advanced), or **UNAVAILABLE** (verification could not be performed). In multi-image cases, each image is verified independently.

### Downloads

- **Download Report (HTML)** -- Generates a self-contained HTML forensic report with all CSS inlined. The report includes: case metadata, evidence hashes, hash verification result, investigation context, processing notes when present, per-artifact findings, executive summary (and cross-system analysis for multi-image cases), and the complete audit log. The report can be opened in any browser as a standalone file.
- **JSON Report** -- Report generation also writes a machine-readable JSON companion report for integrations and API use.
- **Download CSVs (ZIP)** -- Bundles all parsed artifact CSVs into a ZIP archive. Multi-image cases organize CSVs into subdirectories by image label.

### Chat with AI

Click **"Show Chat"** to open a follow-up chat panel. Ask questions about the findings, request timeline clarifications, or explore specific artifacts further. Responses stream in real time. Use **"Clear Chat"** to reset the conversation.

### Starting Over

Click **"New Analysis"** to return to Step 1 and begin a new case.

---

## Tips

- **Start with the Recommended profile** if you are unsure which artifacts to select. It covers the most useful artifacts while keeping AI context manageable.
- **Use the date range filter** when you know the approximate timeframe of the incident. It applies to every artifact selected for AI analysis while preserving full parsed CSV output.
- **Be specific in your investigation context.** The more detail you provide (dates, IOCs, hypotheses), the more targeted and useful the AI analysis will be.
- **Parse-only mode** is useful for high-volume artifacts like MFT and full Windows Event Logs. You get the CSV export for manual review without consuming AI context window budget.
- **Check the hash verification** in the results. A PASS confirms the evidence was not altered during analysis. If it shows SKIPPED, hashing was disabled in Settings → Advanced.
- The AI analysis includes a **disclaimer** that findings require human verification. Always cross-reference AI conclusions against the source CSVs.
