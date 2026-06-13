# Multi-Image Analysis

AIFT supports analyzing multiple evidence sources in a single case. This is designed for incidents that span multiple systems -- for example, a workstation, a file server, and a domain controller involved in the same compromise. Each image is processed independently, and AIFT generates a cross-system correlation that ties findings together across all systems.

Single-image cases work exactly as before. The multi-image features described on this page activate only when two or more images are added to a case.

---

## When to Use Multi-Image Analysis

Multi-image analysis is most valuable when investigating:

- **Lateral movement** -- An attacker moved from one system to another (e.g., initial access on a workstation, then pivoted to a server via RDP or PsExec).
- **Shared IOCs** -- The same malicious file, IP address, or user account appears across multiple systems.
- **Domain-wide incidents** -- Compromised Active Directory environments where multiple systems are affected.
- **Insider threat investigations** -- Tracking activity across a user's workstation and accessed servers.
- **Ransomware spread** -- Determining how ransomware propagated through the network, identifying patient zero.

You can mix Windows and Linux images in the same case. Each image gets OS-specific artifact options.

---

## Adding Images to a Case

### Step 1: Evidence Page

On the evidence page (Step 1 of the wizard), you start with a single image form. Click the **Add Image** button to add more evidence sources.

If a folder contains multiple forensic images or triage-package outputs, use **Scan Directory** beneath the case name instead. Enter an absolute local folder path; AIFT discovers targets with the automation/CLI discovery logic, shows the result list, and populates one Local Path image form per target. **Add Image** remains a manual control for adding a blank one-for-one evidence source.

Each image form includes:

- **Label** (optional) -- A human-readable name for the image (e.g., "DC01", "Workstation-PC05", "File Server"). Labels appear in artifact tabs, progress sections, analysis results, and the final report. If left blank, AIFT uses the hostname extracted from the image.
- **Evidence source** -- Upload File or Local Path, configured independently per image.
- **Remove button** -- Remove an image form (at least one image must remain).

Images are numbered automatically (Image 1, Image 2, etc.) and renumbered when images are added or removed.

### Step 2: Intake

Click **Submit Evidence** to process all images. Each image goes through the standard intake pipeline:

1. Hash computation (SHA-256 + MD5) per image file.
2. Dissect opens the image and extracts metadata (hostname, OS, domain, IPs).
3. Parseable artifacts are discovered per image.

A metadata summary card appears for each image after intake completes, showing hostname, OS, and the SHA-256 hash.

---

## Per-Image Artifact Selection

After intake, the artifact selection step (Step 2) switches to a **tabbed interface** when multiple images are present. Each tab corresponds to one image and shows:

- The image label and detected OS type.
- OS-specific artifact checkboxes (Windows artifacts for Windows images, Linux artifacts for Linux images).
- Any parseable **Advanced** artifacts for that image, grouped by category.
- Per-artifact mode dropdowns (**Parse and use in AI** or **Parse only**).
- Artifacts that are not parseable for that image are grayed out.

### Bulk Operations

Two buttons streamline artifact configuration across images:

| Button | Behavior |
|--------|----------|
| **Apply Recommended to All** | Applies the built-in Recommended profile to every image's artifact panel — a lean core of 17 Windows and 35 Linux artifacts, with a couple of sensitive Linux artifacts set to Parse Only. Applying it surfaces the recommended-profile coverage advisory. |
| **Apply Current Selection to All** | Copies the active tab's checked state and mode only to artifacts with the same display identity: artifact key, OS/category, and visible label. This preserves mixed Windows/Linux artifacts that share a key but represent different artifacts, such as Windows **Services** and Linux **Systemd Services**; non-matching target artifacts are left unchanged. |

You can also load and save artifact profiles as usual -- profiles are applied to the active image tab.

---

## Per-Image Parsing

When you click **Parse Selected**, each image is parsed independently with its own progress tracking.

### Progress Display

The parsing step shows a **per-image progress section** instead of a single progress table:

- Each image gets a header showing its label and current status (Parsing / Completed / Failed).
- Below each header is an artifact table with per-artifact status and record counts.
- An overall progress bar aggregates completion across all images.

### SSE Streams

Each image has its own Server-Sent Events (SSE) stream for real-time progress. Events include `image_id` and `image_label` fields so the frontend can route updates to the correct section.

### Failure Handling

If one image's parsing fails, the other images continue. You can proceed to analysis with whatever data was successfully parsed.

---

## Three-Phase Analysis Pipeline

Multi-image analysis follows a three-phase pipeline:

### Phase 1: Per-Artifact Analysis

For each image, AIFT runs the standard single-image analysis pipeline:

1. Date filtering for every artifact selected for AI, column projection, deduplication, and statistics computation.
2. Token budgeting and prompt construction.
3. Per-artifact AI analysis (with chunking and hierarchical merge for large artifacts).
4. Citation validation and IOC extraction.

Artifact analysis instructions and AI column projections are loaded per image based on that image's detected OS, so mixed Windows/Linux cases apply the correct OS-specific guidance to each system.

Results stream to the frontend with `image_id` and `image_label` attached to each event, so findings are displayed under the correct image heading.

### Phase 2: Per-Image Summary

After all artifacts for an image are analyzed, AIFT generates a **cross-artifact summary** for that image using the standard `summary_prompt.md` template. This produces an executive summary scoped to a single system -- identifying what happened on that machine, key findings, and per-system recommendations.

If the per-image findings exceed the reserved input budget, AIFT compresses them with `compress_findings.md` before building the summary prompt.

### Phase 3: Cross-Image Correlation

After all per-image summaries are complete, AIFT runs a **cross-image correlation** step. This is the key differentiator for multi-image cases.

The cross-image prompt (`prompts/cross_image_prompt.md`) receives:

- **Investigation context** -- Your investigation description.
- **Systems under analysis** -- A metadata table listing each image's label, hostname, OS, domain, and IP addresses.
- **Per-image summaries** -- The executive summary from each image.

The AI then produces a structured cross-system analysis with these sections:

| Section | Content |
|---------|---------|
| **Cross-System Executive Summary** | 3-5 sentence overview of what happened across all systems |
| **Cross-System Connections** | Shared accounts, network paths, lateral movement indicators |
| **Multi-System Timeline** | Chronological sequence of events spanning all hosts |
| **Patient Zero** | Assessment of which system was compromised first and how |
| **Shared IOCs** | Indicators of compromise observed on multiple systems |
| **Scope Assessment** | Which systems are confirmed compromised vs. potentially affected |
| **Gaps and Recommendations** | Unanswered questions and suggested next steps |

This phase is skipped for single-image cases.

If the cross-image findings exceed the reserved input budget, AIFT compresses them with `compress_findings.md` before building the cross-image prompt.

If the cross-image correlation call fails, the run still completes: the cross-system summary is recorded as a data gap, and the report's Processing Notes include a note that cross-image correlation analysis was unavailable.

---

## Results Display

### Analysis Cards

During analysis, artifact results are grouped by image. Each image section has a header showing the image label, and its artifact cards are listed below. This makes it easy to see which findings belong to which system.

### Executive Summary

The results page shows:

1. **Cross-system summary** (multi-image only) -- The cross-image correlation analysis.
2. **Overall summary** -- Synthesized across all images.
3. **Per-image summaries** -- Collapsible sections, one per image, each containing that system's cross-artifact summary.

### Chat

The chat feature includes context from all images. You can ask cross-system questions like "Was the same user account active on both systems?" or "Show me the timeline of lateral movement from the workstation to the server." The AI has access to all per-image findings and the cross-system correlation.

---

## Report Output

Multi-image reports include additional sections compared to single-image reports:

### Evidence Summary Table

One row per image showing: label, filename, hostname, OS, SHA-256, and MD5.

### Hash Verification

Hash verification is performed **per image**. Each image gets its own PASS/FAIL/SKIPPED/UNAVAILABLE badge with verification details.

### Cross-System Analysis Panel

A highlighted panel (blue left border) containing the cross-system correlation analysis. This section only appears in multi-image reports.

### Per-Image Findings

Findings are organized into collapsible sections by image. Each section includes:

- Image label as the section header.
- Per-image summary (if available).
- Per-artifact findings cards within that image.

The first image section is expanded by default.

### CSV Bundle

When downloading the CSV bundle, files are organized into subdirectories by image label:

```
case_csvs.zip
  DC01/
    evtx.csv
    sam.csv
    ...
  Workstation-PC05/
    prefetch.csv
    browser_history.csv
    ...
```

Single-image CSV bundles keep the same analyst-friendly top-level ZIP layout.

---

## Case Directory Structure

Multi-image cases use a nested directory structure under `cases/<case_id>/`:

```
cases/<case_id>/
  audit.jsonl
  images/
    <image_1_id>/
      evidence/
      parsed/
      parsed_deduplicated/
      metadata.json
    <image_2_id>/
      evidence/
      parsed/
      parsed_deduplicated/
      metadata.json
  reports/
  prompts/
```

Each image gets its own UUID subdirectory containing its evidence files, parsed CSVs, image-local deduplicated folder, and metadata. Analysis-ready deduplicated/projected CSVs are written to `parsed_deduplicated/` next to the source `parsed/` directory, which means `images/<image_id>/parsed_deduplicated/` in current image-scoped cases.

### Current Layout Only

Current GUI cases use the image-scoped layout above; a single-image GUI case is represented as one image under `images/<image_id>/`. Headless automation also creates image entries for processed targets, but may create a case-root `evidence/` workspace for discovery. REST automation multipart uploads are committed under `cases/<case_id>/evidence/uploaded/`. Current workflows do not create root-level `parsed/` folders; analysis-ready CSVs are written next to the source parsed CSV directory.

---

## API Endpoints

Multi-image analysis introduces these endpoints:

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/cases/<case_id>/images` | Add a new image to the case |
| `GET` | `/api/cases/<case_id>/images` | List all images in the case |
| `DELETE` | `/api/cases/<case_id>/images/<image_id>` | Remove an image from the case |
| `POST` | `/api/cases/<case_id>/images/<image_id>/evidence` | Submit evidence for a specific image |
| `POST` | `/api/cases/<case_id>/images/<image_id>/parse` | Start parsing for a specific image |
| `GET` | `/api/cases/<case_id>/images/<image_id>/parse/progress` | SSE stream for image parse progress |
| `POST` | `/api/evidence/discover` | Discover supported local evidence targets for Scan Directory |

If `/api/evidence/discover` returns an `evidence_descriptor` with archive provenance fields, submit the returned target path and include the full descriptor when posting to `/api/cases/<case_id>/images/<image_id>/evidence`.

Deleting an image that contributed parsed CSVs or analysis content invalidates downstream outputs — analysis results, the saved prompt, chat history, and generated reports — because they were built from a data set that no longer exists. Deleting an image slot that never produced parsed output or analysis content leaves completed analysis results, reports, and chat history intact.

`POST /api/cases/<case_id>/images/<image_id>/parse` accepts a JSON object with required `artifact_options` and optional `analysis_date_range`; no other top-level fields are accepted. `artifact_options` is an array of `{ "artifact_key": "<key>", "mode": "parse_and_ai" | "parse_only" }`. `analysis_date_range`, when supplied, is `{ "start_date": "YYYY-MM-DD", "end_date": "YYYY-MM-DD" }`. Unknown top-level fields such as `artifacts` or `artifact_keys` return `400 Bad Request`.

The analysis endpoint (`POST /api/cases/<case_id>/analyze`) accepts an optional `images` list of `{ "image_id": "...", "artifacts": [...] }` entries to choose which parsed image artifacts to analyze. If `images` is omitted, AIFT derives the payload from the current image-scoped parse state and includes artifacts marked **Parse and use in AI** for each image. The `202` response includes `image_scoped`, `multi_image`, and `image_count`.

Parse completion events include `image_artifact_csv_paths`; split artifacts may use a list of CSV paths. Analysis progress/results include `scoped_artifact_key` so clients can distinguish same-named artifacts from different images. If an SSE client reconnects after progress was already cleaned up, AIFT emits an `Already completed.` completion event when the case still exists.

The `analysis_completed` SSE event is image-scoped for both single-image and multi-image cases. It includes `artifact_count`, `image_scoped: true`, `multi_image`, `images: { "<image_id>": { "label": "...", "per_artifact": [...], "summary": "..." } }`, `cross_image_summary`, and `skipped_images`. Clients should read completed artifact results from `images[*].per_artifact`; the event does not include a top-level `per_artifact` list.

---

## Customizing the Cross-Image Prompt

The cross-image correlation prompt is stored at `prompts/cross_image_prompt.md`. You can edit this file to customize what the AI focuses on during cross-system analysis. See [[Customizing Prompts|Customizing-Prompts]] for details on prompt editing.

---

## Tips

- **Label your images clearly.** Good labels (e.g., "DC01 - Domain Controller", "WS-PC05 - Finance Workstation") make the report and analysis results much easier to navigate.
- **Include all relevant systems.** The cross-image correlation is most effective when you include every system involved in the incident -- even systems where you suspect minimal activity.
- **Mention system relationships in your investigation context.** Tell the AI about the network topology -- e.g., "DC01 is the domain controller, WS-PC05 is a member workstation, FS01 is the file server." This helps the AI produce better cross-system correlations.
- **Use Apply to All for consistent artifact selection.** When investigating the same incident across multiple Windows systems, applying the same artifact profile ensures consistent coverage.
- **Different OS images are fine.** You can mix Windows and Linux images in the same case. Each image gets its own OS-appropriate artifact set, and the cross-image correlation ties them together.
