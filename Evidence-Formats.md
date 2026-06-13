# Evidence Formats

AIFT uses [Dissect](https://github.com/fox-it/dissect) by Fox-IT (NCC Group) for evidence loading. All evidence is opened in **read-only mode** — disk images are never modified.

---

## Supported Formats

| Category | Formats | Notes |
|----------|---------|-------|
| **EnCase (EWF)** | `.E01`, `.Ex01`, `.S01`, `.L01` | Split segments (`.E02`–`.E99`, then lettered continuations `.EAA`, `.EAB`, ...) are auto-discovered in the same directory |
| **Raw / DD** | `.dd`, `.img`, `.raw`, `.bin`, `.iso` | Bit-for-bit disk images |
| **Split raw** | `.000`, `.001`, ... | Segmented raw images — pass the first segment |
| **VMware** | `.vmdk`, `.vmx`, `.vmwarevm` | Virtual disk and VM config (auto-loads associated disks) |
| **Hyper-V** | `.vhd`, `.vhdx`, `.vmcx` | Legacy and modern Hyper-V formats |
| **VirtualBox** | `.vdi`, `.vbox` | VirtualBox disk and VM config |
| **QEMU** | `.qcow2`, `.utm` | QEMU Copy-On-Write and UTM bundles |
| **Parallels** | `.hdd`, `.hds`, `.pvm`, `.pvs` | Parallels Desktop images |
| **OVA / OVF** | `.ova`, `.ovf` | Open Virtualization Format |
| **XenServer** | `.xva`, `.vma` | Xen and Proxmox exports |
| **Backup** | `.vbk` | Veeam Backup files |
| **Dissect native** | `.asdf`, `.asif` | Dissect `acquire` output |
| **FTK / AccessData** | `.ad1` | Logical images |
| **Archives** | `.zip`, `.7z`, `.tar`, `.tar.gz` | Opened directly when Dissect can; otherwise extracted safely and resolved with Dissect-aware discovery |

---

## Split E01 Auto-Discovery

For split EnCase images (`.E01`, `.E02`, `.E03`, ...):

- **All segments must be in the same directory.**
- Pass only the `.E01` file to AIFT — Dissect automatically discovers and loads the remaining segments.
- This also applies to split raw images (`.000`, `.001`, ...): pass only the first segment.
- Sets larger than 99 segments are supported: after `.E99`, EWF tools continue with lettered suffixes (`.EAA`, `.EAB`, ..., `.EZZ`, `.FAA`, ...). AIFT groups, hashes, and loads these lettered continuation segments together with their numeric anchors. If two segment sets with the same base name could both claim a lettered segment, intake fails with an explicit error instead of guessing.

When uploading multiple segments via Upload Mode, AIFT detects segment groups automatically and passes the first segment to Dissect. Mixed uploads (e.g., an archive plus segment files) are rejected. For split sets that continue past `.E99`, use Local Path or Scan Directory mode — the browser file picker only enumerates numeric segment extensions.

---

## Archive Handling

AIFT supports three archive formats: **ZIP**, **7z**, and **tar** (including `.tar.gz`).

When an archive is provided:

1. If Dissect can open the archive directly, the archive is used as the target and is not extracted.
2. Otherwise, the archive is extracted into the current image's evidence directory (`cases/<case_id>/images/<image_id>/evidence/`) with safety checks.
3. The extracted root is scanned with the same Dissect-aware discovery used by automation mode.
4. If Dissect can open the extracted root or a wrapper directory, that directory is selected as the target. This is important for KAPE, Velociraptor, acquire, and other triage-package outputs.
5. If discovery returns image files, `.E01` targets are prioritized.
6. Only if Dissect-aware discovery finds no target does AIFT fall back to extension-based selection and then to the extraction directory.

Archives that require fallback extraction are validated before any member content is written, and are rejected if they are empty; contain symlinks, hardlinks, non-file entries, absolute/traversal/Windows drive or UNC paths, NULs, alternate data stream syntax (`:`), Windows reserved device names, trailing spaces/dots, or duplicate/case-colliding output paths; or exceed archive member or extracted-byte limits. Archives that Dissect opens directly are used as targets as-is and are not subject to these extraction checks — for example, a Linux tar containing symlinks can still be loaded directly. Rejected archive extractions clean up partial output.

Archive extraction limits are configured with the `evidence.archive_max_*` keys (see [[Configuration Reference|Configuration-Reference]]) and apply to every extraction entry point — GUI intake, Scan Directory, headless automation, and MCP discovery — including nested archives found inside an extracted archive. The extracted-byte budget applies per archive, not across the whole run.

---

## Directory / Triage Package Input

AIFT accepts directory paths as evidence input, which is useful for triage collection output from tools like:

- **KAPE** — collected Windows artifacts in a directory structure
- **Velociraptor** — collected triage packages (Windows and Linux)
- **UAC** — Unix-like Artifacts Collector output (Linux/macOS)

Provide the root directory path in **Path Mode**, or use **Scan Directory** beneath the case name to scan a folder and automatically create one image card per discovered target. Discovery is target-aware: AIFT first asks Dissect whether a folder can be opened directly, and only recurses into children when the folder is not loadable. It does not rely on hardcoded forensic path markers.

During directory discovery, AIFT resolves symlinks before scanning. It follows symlinked files or directories only when the resolved target remains under the selected evidence root or AIFT-managed discovery workspace; broken, looping, or outside-root symlinks are skipped.

Directory scans are resilient to bad archives: a corrupt, empty, or unreadable archive encountered during the scan is skipped with a warning instead of aborting discovery, so one broken file cannot hide the remaining evidence. The Scan Directory panel shows these warnings alongside the scan result, and headless automation records them as run warnings. Discovery still fails when the selected evidence path itself is an invalid archive, and archives rejected for safety reasons (hostile content or exceeded extraction limits) always abort the scan.

---

## Upload Mode vs Path Mode

AIFT offers two intake modes plus a directory discovery helper:

### Upload Mode (default)
- Drag-and-drop files into the browser upload area.
- Files are copied into the current image's evidence directory (`cases/<case_id>/images/<image_id>/evidence/`).
- Best for smaller evidence files that can be transferred quickly.

For REST automation multipart uploads (`POST /api/automation/run` with `multipart/form-data`), files are staged under `cases/_automation_uploads/<run_id>/` until the automation case is created. AIFT then moves the staged upload tree into `cases/<case_id>/evidence/uploaded/` before discovery, and discovered evidence metadata uses `source_mode: "upload"`.

### Path Mode
- Enter a local file system path (file or directory) in the text field.
- AIFT reads the file directly from its current location — no copy is made.
- **Use Path Mode for large forensic images.** This avoids the overhead of uploading large files through the browser.
- Also use Path Mode for directory-based evidence (KAPE output, triage packages, etc.).

### Scan Directory
- Enter an absolute local folder path in the **Scan Directory** panel beneath the case name.
- AIFT scans that folder using the automation/CLI discovery logic and shows the discovered targets.
- The current image forms are populated as Local Path cards, one per discovered target, ready for normal evidence submission.
- **Add Image** remains separate: it adds a blank image form and does not scan existing upload or path fields.

If Scan Directory discovers a target inside an archive extracted into AIFT's managed discovery workspace, submitting that card preserves the original archive as the evidence source. AIFT re-extracts the archive into the case image evidence directory and verifies that the selected target matches the discovery result; temporary managed discovery paths are not accepted as permanent evidence paths.

Each scan may extract archives that Dissect cannot open directly into a temporary workspace under `cases/_managed_discovery/`. Stale workspaces from previous scans are deleted automatically before each new scan, and a failed scan removes its own workspace, so only the most recent scan's extraction is kept on disk.

The maximum upload size is controlled by `evidence.large_file_threshold_mb` in `config/config.yaml` or via Settings → Advanced → Evidence Size Threshold. The default is `0` (unlimited). When set to a positive value, uploads exceeding the threshold are rejected with a suggestion to use path mode.

### Multi-Image Evidence

AIFT supports loading multiple evidence sources into a single case. Click **Add Image** on the evidence page to add additional image forms. Each image is configured independently (upload or path mode) and processed separately during intake. This allows you to analyze, for example, a workstation image, a server image, and a domain controller image as part of the same investigation with cross-system correlation. See [[Multi-Image Analysis|Multi-Image-Analysis]] for details.

---

## What Happens During Intake

When evidence is submitted (via either mode), AIFT performs the following steps:

1. **Hash computation**: SHA-256 and MD5 hashes are computed for file-based evidence, unless disabled in Settings → Advanced. Directory-based evidence is marked as `N/A (directory)`.
2. **Archive handling**: If the evidence is a ZIP, 7z, or tar archive, AIFT uses it directly when Dissect can open it; otherwise it extracts and resolves it with Dissect-aware discovery before extension-based fallback is used.
3. **Dissect opens the image**: The evidence is opened with Dissect's `Target.open()` in read-only mode.
4. **Metadata extraction**: Hostname, OS version, domain, and other image metadata are read from the evidence.
5. **Artifact discovery**: Dissect probes the image for parseable forensic artifacts. Only artifacts parseable for the target are shown as selectable; parseable artifacts may still produce zero records.
6. **Audit logging**: The intake action, file hashes, and metadata are logged to the case's `audit.jsonl` with UTC timestamps.

In multi-image cases, each image goes through these steps independently. Per-image metadata and hashes are stored in `images/<image_id>/metadata.json`.

Before report generation, the evidence hash is re-verified against the intake hash for each image to confirm evidence integrity. The verification result (PASS/FAIL/SKIPPED/UNAVAILABLE) is included in the final report per image.
