# Links for Mobius Forensic Toolkit
Resources and Dependencies for Digital Forensics

## Related Projects
Explore open-source forensic tools and communities that complement Mobius Forensic Toolkit’s capabilities:

- CAINE (Computer Aided INvestigative Environment): A Linux live distribution tailored for digital forensics, offering a suite of tools for evidence analysis. Mobius integrates seamlessly with CAINE’s forensic environment. https://www.caine-live.net/
- IPED Digital Forensic Tool: An open-source tool for processing and analyzing digital evidence, particularly Cellebrite UFDR files, which Mobius supports since v2.5. https://github.com/sepinf-inc/IPED
- The Sleuth Kit: A collection of command-line tools for forensic analysis of disk images and filesystems. Mobius leverages `libtsk` (v4.14.0) for advanced filesystem parsing. https://www.sleuthkit.org/sleuthkit
- Autopsy: A graphical interface for The Sleuth Kit, providing a user-friendly platform for forensic investigations. Compatible with Mobius for disk image analysis. https://www.autopsy.com/
- Volatility Framework: An advanced memory forensics framework for analyzing RAM dumps, useful alongside Mobius for comprehensive investigations. https://www.volatilityfoundation.org/
- Open Source Digital Forensics (OSDF): A community hub for open-source forensic tools, offering resources and conferences to support projects like Mobius. https://www.osdfcon.org/

## Required Libraries
Mobius Forensic Toolkit relies on the following libraries for its core functionality, as configured in its CMake build system:

- ZLIB (v1.2.13): Provides data compression for efficient handling of forensic image files and archives. https://zlib.net/
- libdl: A system library for dynamic loading of shared libraries, enabling Mobius’s modular extension framework. Part of the GNU C Library: https://www.gnu.org/software/libc/
- libiconv: Converts between character encodings, ensuring Mobius handles diverse text data in forensic artifacts. https://www.gnu.org/software/libiconv/
- libgcrypt (v1.10.3): A cryptographic library used for encryption and decryption tasks, such as BitLocker volume analysis (v2.1) and cookie decryption (v2.3). https://gnupg.org/software/libgcrypt/
- SQLite3 (v3.49.1): Powers Mobius’s case management and evidence storage, providing a lightweight, reliable database backend. https://www.sqlite.org/
- libxml2: Parses XML data, used in processing forensic reports and configurations (e.g., Shareaza’s `Profile.xml` in v2.12). http://xmlsoft.org/
- libsmbclient (v0.7.0): Enables access to Samba/SMB shares, supporting network-based evidence collection. Part of Samba: https://www.samba.org/
- libudev (v254): Provides device management for detecting and accessing physical storage devices in forensic investigations. Part of systemd: https://www.freedesktop.org/wiki/Software/systemd/
- libtsk (v4.14.0): The Sleuth Kit library for filesystem analysis, critical for Mobius’s disk image processing. https://github.com/sleuthkit/sleuthkit
- gtk+-3.0 (v3.24.43): A GUI toolkit for Mobius’s Evidence Viewer and UI components, ensuring a responsive user interface. https://www.gtk.org/
- pygobject-3.0 (v3.42.2): Python bindings for GTK, enabling Python-based UI extensions in Mobius. https://pygobject.readthedocs.io/
- PyGTK (v3.0+): Legacy Python bindings for GTK, used for compatibility with Mobius’s Python modules. https://pygtk.readthedocs.io/
- PyCairo: Python bindings for the Cairo graphics library, supporting Mobius’s UI rendering. https://cairographics.org/pycairo/
- Python3 (v3.10): Core scripting language for Mobius’s Python extensions and API, enabling rapid development of forensic tools. https://www.python.org/

## Contribute and Connect
Explore these resources to enhance your forensic investigations with Mobius Forensic Toolkit. Contribute to the project or join the community via the [GitHub Repository](https://github.com/eduardoaguiar-oss/mobiusft), or [Technical Issues](https://github.com/eduardoaguiar-oss/mobiusft/issues) pages.