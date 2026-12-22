# Find Large & Duplicate Files (Nemo Action for Linux Mint)

A unified, native **GTK3** utility for Linux Mint's **Nemo** file manager that combines both a **Large File Scanner** and an exact **Duplicate File Finder** into a single tabbed window—with full support for **Nemo's left sidebar**, main pane selections, background right-clicks, and standalone Application Menu launches.

---

## Features

* **Unified Tabbed GTK3 Interface:** Seamlessly switches between **Find Large Files** and **Find Duplicate Files** while matching your Linux Mint Cinnamon dark or light theme.
* **Nemo Left-Sidebar Support:** Configured with `Conditions=sidebar-allow;` so you can right-click bookmarks, folders, and mounted drives directly in Nemo's left sidebar.
* **Smart Path Resolution:** Handles folder selections, file selections (automatically targeting the parent directory), empty directory background clicks, `file://` URIs, and standalone folder-picker launches.
* **Find Large Files Tab:**
  * Configurable minimum size threshold (`KB`, `MB`, `GB`)
  * Real-time progress counter with **Stop** support
  * Sortable columns (`Size`, `File Name`, `Full Path`)
* **Find Duplicate Files Tab:**
  * Fast three-stage detection pipeline (file size grouping -> 64 KB BLAKE2b partial hash -> full BLAKE2b file hash)
  * Option to ignore `0-byte` files
  * Displays total reclaimable disk space
  * One-click **Select All Except First in Each Group** button for rapid cleanup
* **Built-In File Actions:** Double-click any item (or click **Reveal in Nemo**) to locate it, move selected files safely to Trash (`gio trash` / `send2trash`), or delete permanently.
* **Zero Extra Dependencies:** Uses Python 3 and `python3-gi` (GTK3), both preinstalled on Linux Mint.

---

## Installation

### 1. Remove Older / Separate Versions (Optional)
If you previously installed separate `find-large-files` or `find-duplicate-files` actions and want to avoid duplicate entries in your right-click menu:

```bash
rm -rf ~/.local/share/nemo/actions/find-large-files@remixedcat* \
       ~/.local/share/nemo/actions/find-duplicate-files@remixedcat* \
       ~/.local/share/applications/find-large-files.desktop \
       ~/.local/share/applications/find-duplicate-files.desktop
```

### 2. Run the One-File Installer
Download `install_combined_nemo_file_tool-v3.sh`, make it executable, and run it:

```bash
cd ~/Downloads
chmod +x install_combined_nemo_file_tool-v3.sh
./install_combined_nemo_file_tool-v3.sh
```

**Installed Files:**
* **Application Script:** `~/.local/share/nemo/actions/find-large-duplicate-files@remixedcat/find-large-duplicate-files.py`
* **Nemo Action:** `~/.local/share/nemo/actions/find-large-duplicate-files@remixedcat.nemo_action`
* **Menu Launcher:** `~/.local/share/applications/find-large-duplicate-files.desktop`

---

## Usage

* **From Nemo's Left Sidebar:** Right-click any folder, bookmark, or mounted drive in the left sidebar and select **Find Large & Duplicate Files...**.
* **From Nemo's Main Window:** Right-click any folder, file, or empty space inside a directory and select **Find Large & Duplicate Files...**.
* **From the Linux Mint Menu:** Press the **Super** key, search for **Find Large & Duplicate Files**, and choose any target folder from the dialog.

---

## Uninstallation

To completely remove the tool and reload Nemo:

```bash
rm -rf ~/.local/share/nemo/actions/find-large-duplicate-files@remixedcat* \
       ~/.local/share/applications/find-large-duplicate-files.desktop
update-desktop-database ~/.local/share/applications 2>/dev/null || true
killall -9 nemo nemo-desktop 2>/dev/null || true
sleep 1
nohup nemo-desktop >/dev/null 2>&1 &
nohup nemo >/dev/null 2>&1 &
```
