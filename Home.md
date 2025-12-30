# Mobius Forensic Toolkit Wiki

Welcome to the official wiki for **Mobius Forensic Toolkit**, an open-source digital forensics framework designed for case management, evidence processing, and extensible artifact analysis.

## Overview

Mobius Forensic Toolkit is a powerful, modular tool written in **C++20** and **Python 3**, providing both native C++ and Python APIs for flexibility and custom development.

It specializes in:
- Forensic image and device handling
- Windows artifact decryption and registry reconstruction
- In-depth parsing of browsers, P2P clients, and communication apps
- Customizable case profiles for controlled evidence collection

The project is hosted on GitHub: [eduardoaguiar-oss/mobiusft](https://github.com/eduardoaguiar-oss/mobiusft)

## Quick Links

- [[Home]] (you are here)
- [[Getting-Started | Getting Started]]
- [[Installation]]
- [[User-Guide | User Guide]]
- [[Case-Management]]
- [[Supported-Applications | Supported Applications]]
- [[Extension-Development | Developing Extensions]]
- [[Case-Profiles]]
- [Changelog](https://github.com/eduardoaguiar-oss/mobiusft/blob/main/ChangeLog)
- [[FAQ]]
- [[Contributing]]

## Key Features

- **Broad Data Source Support** — Native handling of forensic images (RAW, EWF, VHD/VHDX, MSR, etc.), physical devices, and Cellebrite UFDR files with automatic MSR decryption.
- **Windows Artifact Recovery** — Automatic decryption of secrets (DPAPI blobs, LSA, Wi-Fi passwords) and full logical Windows Registry reconstruction.
- **Case Management** — Organize multiple evidence sources in a single case with customizable processing profiles.
- **Extensibility** — Create custom C++ or Python extensions; modern `vfs_processor_impl` architecture for profile-aware processing.
- **Application Parsing** — Deep support for Chromium-based browsers, Skype (v4–14), P2P clients (eMule/aMule, µTorrent/Web, Ares, Shareaza), and more.
- **Integration** — Enhanced IPED frontend with memory controls and resume capability.

## Resources

- **Downloads**: Latest releases at [GitHub Releases](https://github.com/eduardoaguiar-oss/mobiusft/releases)
- **Source Code**: [GitHub Repository](https://github.com/eduardoaguiar-oss/mobiusft)
- **Issue Tracker**: Report bugs or request features [here](https://github.com/eduardoaguiar-oss/mobiusft/issues)
- **Legacy Homepage**: [nongnu.org/mobiusft](https://www.nongnu.org/mobiusft/)

Thank you for using Mobius Forensic Toolkit! Your feedback helps improve the project.
