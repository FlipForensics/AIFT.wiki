<p align="center">
  <img src="https://raw.githubusercontent.com/FlipForensics/AIFT/main/images/AIFT%20Logo%20-%20White%20Text.png" alt="AIFT Logo" width="400">
</p>

# AIFT — AI Forensic Triage

AIFT automates Windows and Linux forensic triage analysis of disk images using AI. Upload one or more E01, VMDK, VHD, raw images, or archives, select which artifacts to parse, and receive an AI-generated forensic report — all from a local web interface, with no external services required. AIFT automatically detects the OS type per image and presents the appropriate artifact set. Analyze multiple systems in a single case with cross-system correlation to identify lateral movement, shared IOCs, and incident timelines across hosts.

Built for incident responders who need fast answers, and simple enough for non-forensic team members to operate.

| | |
|---|---|
| **Version** | 1.5 |
| **License** | [AGPL-3.0](https://github.com/FlipForensics/AIFT/blob/main/LICENSE) |
| **GitHub** | [github.com/FlipForensics/AIFT](https://github.com/FlipForensics/AIFT) |

---

## Getting Started

New to AIFT? Start here:

1. **[[Installation]]** — Install Python dependencies and configure your environment.
2. **[[Getting Started: Your First Analysis|Getting-Started]]** — Walk through uploading evidence, selecting artifacts, and generating your first report.

You will also need to configure an AI provider. See **[[AI Provider Setup|AI-Provider-Setup]]** for instructions on connecting Claude, OpenAI, Kimi, or a local model via Ollama/LM Studio.

---

## For Developers

Auto-generated code reference documentation is available at:

**[Code Reference (API Docs)](https://flipforensics.github.io/AIFT/docs/)**

---

> This wiki documents AIFT as of version 1.5.
