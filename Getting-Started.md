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

## 7. Generating Reports

The **Report Generator** provides a flexible and powerful mechanism for producing comprehensive reports in both media (HTML/JS) and document formats. These reports are designed to present extracted artifacts, metadata, and contextual information in a clear, visually accessible manner, suitable for case documentation, peer review, and legal presentation.

Reports are built using **templates** provided by separate extensions, ensuring modularity and extensibility. Each template defines the structure, layout, and visual style of the generated output, allowing investigators to tailor reports to specific case requirements or organizational standards.

### Steps to Generate a Report

1. **Select source items** — Choose one or more items from the evidence tree to serve as the content sources for the report. The generated report will include artifacts and metadata extracted from these selected items.
   
2. **Choose a report template** — Select an appropriate template from the available options. Templates are organized into two main categories:
   - **Media Reports** — Visually rich reports in HTML/JS format, suitable for interactive viewing, presentations, and sharing with non-technical stakeholders. These reports often include charts, expandable sections, and dynamic navigation.
   - **Document Reports** — Traditional document-style reports (PDF, DOCX, or other formats), ideal for formal case documentation, court submissions, and archival purposes.

3. **Specify the output folder** — Define the destination directory where the report will be generated. Ensure sufficient disk space is available, as reports containing large volumes of artifacts or embedded media can be sizeable.

4. **Execute report generation** — Click the **Execute** button to begin the process. The system will gather the selected artifacts, apply the chosen template, and generate the report in the specified output folder.

### Report Output Example

Below is a sample screenshot of a media report generated using the **Mobius Forensic Toolkit**:

![Screenshot of a generated report using Mobius Forensic Toolkit](https://github.com/user-attachments/assets/196f3757-f750-48c4-8111-52c4b4b6a167)

### Best Practices for Report Generation

- **Select appropriate sources** — Be deliberate when choosing source items. Including too many items may produce unwieldy reports, while overly narrow selection may miss relevant context.
- **Choose the right template for the audience** — Use media reports for briefings and collaborative reviews; use document reports for formal records and legal submissions.
- **Verify output before distribution** — Always review the generated report to confirm that artifacts are correctly displayed and metadata is complete.
- **Consider report size** — For large cases, consider generating multiple focused reports (e.g., per category of evidence) rather than a single monolithic file.

## Next Steps

- Learn about customising processing with [[Case-Profiles]].
- Explore [[Supported-Applications]] for in-depth artifact support.
- Refer to the [[User-Guide]] for advanced topics like IPED integration and extension development.

If you have questions, check the [[FAQ]] or open an issue on [GitHub](https://github.com/eduardoaguiar-oss/mobiusft/issues).

Enjoy using Mobius Forensic Toolkit!