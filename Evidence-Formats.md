# Evidence Formats

AIFT uses [Dissect](https://github.com/fox-it/dissect) by Fox-IT (NCC Group) for evidence loading. All evidence is opened in **read-only mode** — disk images are never modified.

---

## Supported Formats

| Category | Formats | Notes |
|----------|---------|-------|
| **EnCase (EWF)** | `.E01`, `.Ex01`, `.S01`, `.L01` | Split segments (`.E02`, `.E03`, ...) are auto-discovered in the same directory |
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
| **Archives** | `.zip`, `.7z`, `.tar`, `.tar.gz` | Extracted and scanned for evidence files inside |

---

## Split E01 Auto-Discovery

For split EnCase images (`.E01`, `.E02`, `.E03`, ...):

- **All segments must be in the same directory.**
- Pass only the `.E01` file to AIFT — Dissect automatically discovers and loads the remaining segments.
- This also applies to split raw images (`.000`, `.001`, ...): pass only the first segment.

When uploading multiple segments via Upload Mode, AIFT detects segment groups automatically and passes the first segment to Dissect. Mixed uploads (e.g., an archive plus segment files) are rejected.

---

## Archive Handling

AIFT supports three archive formats: **ZIP**, **7z**, and **tar** (including `.tar.gz`).

When an archive is provided:

1. The archive is extracted into the case's evidence directory with path-traversal protection.
2. The extracted files are scanned for recognized evidence formats (see the supported formats table above).
3. If evidence files are found, the best match is selected (`.E01` files are prioritized).
4. If no recognized evidence files are found, the extraction directory is treated as a triage package directory.

Archives containing symlinks or absolute paths are rejected for security.

---

## Directory / Triage Package Input

AIFT accepts directory paths as evidence input, which is useful for triage collection output from tools like:

- **KAPE** — collected Windows artifacts in a directory structure
- **Velociraptor** — collected triage packages (Windows and Linux)
- **UAC** — Unix-like Artifacts Collector output (Linux/macOS)

Provide the root directory path in Path Mode. Dissect will scan the directory structure for parseable artifacts and automatically detect the OS type.

---

## Upload Mode vs Path Mode

AIFT offers two ways to provide evidence:

### Upload Mode (default)
- Drag-and-drop files into the browser upload area.
- Files are copied into the case's evidence directory (under `images/<image_id>/evidence/` in multi-image cases).
- Best for smaller evidence files that can be transferred quickly.

### Path Mode
- Enter a local file system path (file or directory) in the text field.
- AIFT reads the file directly from its current location — no copy is made.
- **Use Path Mode for large forensic images.** This avoids the overhead of uploading large files through the browser.
- Also use Path Mode for directory-based evidence (KAPE output, triage packages, etc.).

The maximum upload size is controlled by `evidence.large_file_threshold_mb` in `config.yaml` or via Settings → Advanced → Evidence Size Threshold. The default is `0` (unlimited). When set to a positive value, uploads exceeding the threshold are rejected with a suggestion to use path mode.

### Multi-Image Evidence

AIFT supports loading multiple evidence sources into a single case. Click **Add Image** on the evidence page to add additional image forms. Each image is configured independently (upload or path mode) and processed separately during intake. This allows you to analyze, for example, a workstation image, a server image, and a domain controller image as part of the same investigation with cross-system correlation. See [[Multi-Image Analysis|Multi-Image-Analysis]] for details.

---

## What Happens During Intake

When evidence is submitted (via either mode), AIFT performs the following steps:

1. **Hash computation**: SHA-256 and MD5 hashes are computed for file-based evidence, unless disabled in Settings → Advanced. Directory-based evidence is marked as `N/A (directory)`.
2. **Archive extraction**: If the evidence is a ZIP, 7z, or tar archive, it is extracted and scanned for evidence files.
3. **Dissect opens the image**: The evidence is opened with Dissect's `Target.open()` in read-only mode.
4. **Metadata extraction**: Hostname, OS version, domain, and other image metadata are read from the evidence.
5. **Artifact discovery**: Dissect probes the image for available forensic artifacts. Only artifacts present in the image are shown as selectable.
6. **Audit logging**: The intake action, file hashes, and metadata are logged to the case's `audit.jsonl` with UTC timestamps.

In multi-image cases, each image goes through these steps independently. Per-image metadata and hashes are stored in `images/<image_id>/metadata.json`.

Before report generation, the evidence hash is re-verified against the intake hash for each image to confirm evidence integrity. The verification result (PASS/FAIL/SKIPPED) is included in the final report per image.
