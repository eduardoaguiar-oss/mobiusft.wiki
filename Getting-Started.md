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

Modern versions of Mobius Forensic Toolkit employ **case profiles** to manage processing scope and selectively enable parsers based on investigative requirements. This allows examiners to balance depth of analysis against processing time and resource consumption.

### Steps to Process Evidence

1. **Select target items** — Choose one or more items from the evidence tree.
2. **Open the Evidence Processing View** — Click the **Evidence Processing View** button on the main toolbar to access the processing interface.
3. **Select a Case Profile** — Choose a profile that matches your investigative goals. For example:
   - **Deep Forensics** — Enables all available parsers for exhaustive analysis. Ideal for in-depth investigations requiring maximum artifact recovery.
   - **User Files** — Focuses on user-generated content and commonly accessed file types. Suitable for targeted examinations where time is limited.
4. **Start Processing** — Click on the **Execute** button to initiate the job and monitor real-time progress in the **Processing Status** table, which displays current task, elapsed time, and items completed.

### Multithreading and Concurrent Processing

You can initiate processing for multiple items simultaneously. Each processing job runs on its **own dedicated thread**, enabling efficient utilization of multi-core systems and significantly reducing overall processing time for large cases.

### Automatic Parser Selection

Supported applications are automatically detected and parsed based on the selected case profile. The system intelligently applies the appropriate parsers for:

- Web browsers (Chrome, Firefox, Edge, Safari, etc.)
- Email clients (Outlook, Thunderbird, etc.)
- Instant messaging applications (WhatsApp, Telegram, Signal, etc.)
- Peer-to-peer applications (eMule, Ares, etc.)
- And many more

For a complete list of supported applications and their parsers, see [[Supported-Applications]].

### Best Practices

- **Consider processing time** — Deep Forensics profiles significantly increase processing time. Use targeted profiles when specific artifacts are already identified.
- **Resource allocation** — Be mindful of system resources when processing multiple large items concurrently, as memory and CPU usage can spike significantly.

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