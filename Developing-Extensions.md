# Extension Development

This page provides guidance on extending **Mobius Forensic Toolkit** by creating custom extensions in C++ or Python. The toolkit's modular architecture makes it straightforward to add support for new applications, disk structures, filesystems, or image formats.

While the project has evolved (e.g., modern extensions now use `vfs_processor_impl` and `profile` classes for case-profile-aware processing), the core principles remain the same: leverage the C++ core/framework libraries or Python bindings to build reusable components.

## Project Structure Overview

<img width="680" height="301" alt="project_layers" src="https://github.com/user-attachments/assets/bf2d223c-2d91-4f55-8476-0e550b92ac6a" />

Key directories relevant to extension development:

- `src/extensions/` – C++ and Python extensions (including modern native parsers)
- `src/libmobius_core/` – Core forensic functionality (VFS, databases, decoders, cryptography)
- `src/libmobius_framework/` – Higher-level framework (evidence models, processing, UI)
- `src/libmobius_python/` – Python bindings (`mobius` module)

## Types of Extensions

### 1. Application Artifact Parsers (`app-xxxx`)
Modern extensions are native C++ and typically include:
- A `profile` class for configuration and event emission
- A `vfs_processor_impl` class for integration with **case profiles** (controls scan scope: all folders vs. user folders only)

**Examples**:

- `app-skype` – Full Skype v4–14 parsing
- `app-chromium` – Comprehensive Chromium browser support
- `app-emule`, `app-utorrent`, `app-ares`, `app-shareaza` – P2P clients

### 2. Disk Block Structures (`vfs/block`)
Add detection and decoding for volume-level structures (e.g., encryption metadata).

**Example**: `vfs.block.bitlocker` – BitLocker volume detection and protector parsing.

### 3. Filesystem Support (`vfs/filesystem`)
Implement new filesystem parsers. Currently supported:
- NTFS
- FAT/ExFAT
- Ext2/3/4
- HFS/HFS+
- ISO9660

### 4. Forensic Image Formats (`vfs/imagefile`)
Add support for new image types. Currently supported:
- EWF (EnCase)
- RAW/dd (including split)
- VHD/VHDX
- MSR (automatic decryption)
- Logicube Talon/Solo/Dossier
- Cellebrite UFDR reports

## Developing a C++ Extension

1. **Study existing extensions** in `src/extensions/`.
2. Create a new subdirectory (e.g., `src/extensions/app/myapp/`).
3. Implement key classes:
   - `profile` – Handles configuration and sampling events.
   - `vfs_processor_impl` – Performs the actual evidence extraction, respecting the active case profile.
4. Add to `CMakeLists.txt` for building.
5. Use `libmobius_core` utilities (e.g., `database`, `decoder::json`, `decoder::inifile`, DPAPI decryption).

## Developing a Python Extension

While native C++ is preferred for performance-critical parsers, Python extensions are still supported via the `mobius` module.

- Place scripts in appropriate subdirectories under `src/extension/`.
- Use the Python API for VFS access, evidence creation, and integration.
- **Study existing extensions** in `src/extensions/`.

## Building from Source

See the dedicated [[Installation]] page for detailed build instructions using CMake.

Required dependencies include:
- GTK3
- libtsk (The Sleuth Kit)
- SQLite3
- Python 3

## Contributing Extensions

1. Clone the repository: `git clone https://github.com/eduardoaguiar-oss/mobiusft.git`
2. Develop your extension following existing patterns.
3. Test thoroughly.
4. Submit a pull request on [GitHub](https://github.com/eduardoaguiar-oss/mobiusft/pulls).
5. Report issues or discuss ideas via [GitHub Issues](https://github.com/eduardoaguiar-oss/mobiusft/issues).

Community contributions are welcome and help expand the toolkit's coverage!

For examples and inspiration, explore the `src/extensions/` and `src/tools/` directories in the repository.