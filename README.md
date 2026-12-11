# AERMemoriesOld‑SaveEditor

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-dc2626?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/CONFIGS-PRESETS-16a34a?style=for-the-badge&logo=files&logoColor=white&labelColor=161b22" alt="CONFIGS"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-ea580c?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/EDITION-STANDARD-d97706?style=for-the-badge&logo=rocket&logoColor=white&labelColor=161b22" alt="EDITION"></a> <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0d9488?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a>
</div>

AERMemoriesOld‑SaveEditor is a dedicated desktop utility for managing, editing, and backing up save‑game data of the classic adventure title *AER Memories* (Old version). Designed for enthusiasts, modders, and anyone who wants to preserve their progress or tweak in‑game values, this tool offers a clean, user‑friendly interface that keeps the integrity of the original files while providing powerful editing capabilities.

> **Disclaimer** – This project is intended solely for personal use, archival, or educational purposes. It respects the intellectual property of the game’s developers and does not facilitate any form of unauthorized distribution or modification that violates the game’s terms of service.

---

## Overview

AERMemoriesOld‑SaveEditor was born out of the need for a reliable, cross‑platform way to view and manipulate the binary save files that the game writes to disk. While the game itself writes these files in a proprietary format, the editor interprets the binary structure, allowing users to:

* **View** all stored data (player stats, inventory, quest flags, map progress, etc.) in an organized, readable format.
* **Edit** values directly or through guided wizards that reduce the risk of corrupting a file.
* **Backup** and restore saves safely, ensuring that progress is never lost.
* **Export** selected data to CSV or JSON for analysis or community sharing.

The editor is built with Python and PyQt5, ensuring a lightweight footprint and a consistent look across Windows, macOS, and Linux. Its modular design allows for future extensions, such as support for newer game versions or additional save‑file types.

---

## Key Features

- **Binary File Parsing** – Accurate interpretation of the game's save format, exposing every field with descriptive names.
- **Live Editing** – Modify numeric, textual, or boolean values and immediately see the impact in the editor’s preview pane.
- **Undo/Redo Stack** – 20 levels of history to revert accidental changes without losing work.
- **Batch Operations** – Apply the same value across multiple saves (e.g., set all character levels to 50) with a single click.
- **Integrity Checks** – Built‑in checksum verification that alerts you if a file has been corrupted or tampered with.
- **Import/Export** – Convert selected fields to CSV or JSON for external analysis or backup.
- **Customizable Views** – Collapse or expand sections, rearrange columns, and set column widths to match your workflow.
- **Search & Filter** – Quickly locate specific items, quests, or flags using keyword or regex queries.
- **Auto‑Save** – Optional feature that writes changes to the original file at regular intervals, reducing the risk of data loss.
- **Cross‑Platform** – Runs on Windows, macOS, and Linux without the need for additional dependencies.
- **Open‑Source** – Full source code available, encouraging community contributions and transparency.

---

## Configuration

AERMemoriesOld‑SaveEditor can be configured via a simple JSON file located in the user’s application data folder (`~/.aermemoriesold/` on Linux/macOS, `%APPDATA%\AERMemoriesOld\` on Windows). The configuration file controls visual themes, file paths, and optional behaviors.

```json
{
 "theme": "dark",
 "backup_folder": "/home/user/.aermemoriesold/backups",
 "auto_save_interval_seconds": 300,
 "default_view": "tree",
 "max_undo_levels": 20
}
```

### Configuration Options

| Key | Type | Description | Default |
|-----|------|-------------|---------|
| `theme` | string | Sets the UI theme (`light`, `dark`, `system`). | `system` |
| `backup_folder` | string | Directory where backup copies are stored. | `<user home>/AERMemoriesOld/Backups` |
| `auto_save_interval_seconds` | integer | Frequency of automatic saves. Set to `0` to disable. | `0` |
| `default_view` | string | Determines whether the editor starts in `tree` or `table` view. | `tree` |
| `max_undo_levels` | integer | How many undo steps are retained. | `20` |

To edit the configuration, open the file in any text editor or use the “Preferences” dialog within the application. After changing a setting, restart the editor for it to take effect.

---

## Usage Steps

Below is a step‑by‑step guide to getting the most out of AERMemoriesOld‑SaveEditor. The instructions assume that you have already placed the editor in a directory and that your operating system can execute Python scripts.

### 1. Launch the Editor

```bash
# From a terminal or command prompt
python -m aermemoriesold
```

If you prefer a graphical launcher, double‑click the executable that the installer provides on Windows or the `.app` bundle on macOS.

### 2. Load a Save File

1. Click **File → Open** from the menu bar.
2. Browse to the location of your save file (typically `C:\Users\<User>\Documents\AERMemoriesOld\Saves\save01.dat`).
3. Select the file and click **Open**. The editor will parse the binary data and populate the view.

> **Tip** – The editor supports drag‑and‑drop; simply drag the file from your file manager onto the main window.

### 3. Inspect the Data

The left pane displays a hierarchical tree of all fields. Selecting a node shows its current value in the right pane. The table view provides a flattened list of all fields, useful for bulk edits or quick lookups.

- **Tree View** – Best for navigating nested structures such as inventory or quest logs.
- **Table View** – Ideal for scanning large lists or applying filters.

### 4. Edit a Value

1. Click the field you wish to change.
2. In the right pane, modify the value. For numeric fields, you can type directly; for booleans, a checkbox appears; for strings, a text box is provided.
3. Press **Enter** or click **Apply** to commit the change. The editor updates the underlying data structure immediately.

### 5. Apply Batch Operations

To set a value across multiple saves:

1. Click **Tools → Batch Edit**.
2. In the dialog, specify the target field (e.g., `player.level`).
3. Enter the new value (e.g., `42`).
4. Choose the folder containing the saves to process.
5. Click **Apply**. The editor will iterate over each file, updating the field and saving a backup automatically.

### 6. Verify Integrity

After editing, you can run the **Integrity Check**:

1. Click **Tools → Verify Checksum**.
2. The editor will recompute the checksum and compare it to the stored value.
3. If the checksum matches, a green checkmark appears; otherwise, a warning is shown and the file is considered corrupted.

### 7. Export Data

1. Select the field or table you wish to export.
2. Click **File → Export → CSV** or **JSON**.
3. Choose the destination folder and confirm.
4. The file will be written in a human‑readable format, suitable for spreadsheets or scripts.

### 8. Backup and Restore

Backups are automatically created whenever a file is modified, unless you disable this feature in the settings. To restore a backup:

1. Open the backup folder via **File → Open Backup**.
2. Select the desired backup file.
3. Click **Restore**. The editor replaces the current save with the selected backup.

---

## Troubleshooting

| Symptom | Possible Cause | Fix |
|---------|----------------|-----|
| The editor crashes on load | Incompatible Python version | Ensure you are using Python 3.8 or newer. |
| Values appear garbled or incorrect | Wrong save file type | Confirm you are opening a `.dat` file from *AER Memories* (Old). |
| Integrity check fails | Manual edit outside the editor | Use the editor to make changes; avoid third‑party editors that do not preserve checksums. |
| No changes are saved | Auto‑save disabled & file permissions | Enable auto‑save or manually click **Save**; check file permissions. |
| Batch operation fails on some files | Missing fields in older saves | Older saves may lack newer fields; the editor skips them and logs a warning. |

**Logs** – The editor writes a detailed log file to `~/.aermemoriesold/editor.log`. Inspect this file for stack traces or error messages if you encounter unexpected behavior.

---