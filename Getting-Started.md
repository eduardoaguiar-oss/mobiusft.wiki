# Getting Started

This guide provides a practical introduction to using Mobius Forensic Toolkit. While the toolkit has evolved significantly since earlier versions (e.g., with modern case profiles, vfs_processor_impl architecture, and enhanced extensions), the core workflow remains focused on case creation, evidence addition, processing, and viewing results.

For the latest installation instructions and downloads, see the [[Installation]] page or visit [GitHub Releases](https://github.com/eduardoaguiar-oss/mobiusft/releases).

## 1. Launching Mobius Forensic Toolkit

To run the Mobius Forensic Toolkit, you can use the following command if you have installed it from source code:

`mobius_bin.sh`

If you have installed the toolkit using the .AppImage bundle file, simply run the file by replacing the version number with the version you have installed:

`mobiusft-2.21-x86_64.AppImage`

The main window opens with the **Case Manager** view.

## 2. Creating a New Case

A case acts as a container for all evidence sources and processed data in an investigation.

1. Click **File → New Case** (or press `Ctrl+N`).
2. Select or create a folder to store the case database and files.
3. Enter a **Case ID** and **Case Name**.
4. Click **Create**.

The **Integrated Case Environment (ICE)** window opens, showing your new case. You can edit the case ID and name later via the Attribute Viewer.

## 3. Adding Evidence Items

Evidence sources (items) are organized hierarchically in the case tree.

1. Select the case root or an existing item.
2. Click **Add Item** (toolbar button or right-click menu).
3. Choose a category (e.g., Hard Disk, Generic, Set) and configure attributes.
4. Alternatively, **drag and drop** files directly into the case tree:
   - Forensic images (.E01, .001, .vhd, etc.) automatically create appropriate items with datasources.
   - UFDR reports create Cellebrite-compatible items.

Special handling applies to supported formats (e.g., EWF, RAW, VHD/VHDX, MSR with automatic decryption).

## 4. Managing Datasources

Each item can have one or more datasources (VFS objects, image files, physical devices, or UFDR reports).

1. Select an item and open the **Datasource Viewer**.
2. View, add, or disassociate datasources.
3. For VFS datasources, inspect raw data blocks (use `Ctrl+J` to jump to addresses or Python expressions).

## 5. Processing Evidence

Modern versions use **case profiles** to control processing scope and enabled parsers.

1. Select one or more items.
2. Click **Process** (or right-click → Process).
3. Choose a **Case Profile** (e.g., "Default" for full scan, "User Folders Only" for targeted processing).
4. Start processing and monitor progress in the **Processing Status** table.

Supported applications are automatically parsed (see [[Supported-Applications]] for details).

## 6. Browsing Evidence

Use the **Evidence Viewer** to explore processed artifacts.

1. Switch to the **Evidence Viewer** tab.
2. Browse by evidence type (list or icon view).
3. Double-click types to add them to the toolbar for quick access.
4. View details such as browser history, P2P files, Windows credentials, registry data, Skype messages, and more.

Additional specialised viewers (e.g., Registry Hive viewer, Datasource hex view) are available via toolbar icons.

## Next Steps

- Learn about customising processing with [[Case-Profiles]].
- Explore [[Supported-Applications]] for in-depth artifact support.
- Refer to the [[User-Guide]] for advanced topics like IPED integration and extension development.

If you have questions, check the [[FAQ]] or open an issue on [GitHub](https://github.com/eduardoaguiar-oss/mobiusft/issues).

Enjoy using Mobius Forensic Toolkit!