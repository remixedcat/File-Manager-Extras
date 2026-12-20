# File-Manager-Extras
Adds context menus for finding both large files and duplicate files right from the file manager in lots of distros


Linux File Manager Tools: Find Large Files & Find Duplicate Files

Here is a universal, zero-dependency installer that adds Find Large Files... and Find Duplicate Files... to your right-click folder menu across major Linux desktop environments.
Both tools use native Python + GTK 3 (pre-installed on almost every Linux desktop) and include live progress bars with cancel support, multi-select, keyboard shortcuts, automatic file reveal in your active file manager, and permanent deletion.

Supported File Managers (Auto-Detected)

• Nemo (Linux Mint / Cinnamon)
• Nautilus / Files (Ubuntu / GNOME)
• Caja (Ubuntu MATE / MATE)
• Dolphin (Kubuntu / KDE Plasma)
• Thunar (Xubuntu / XFCE)
• PCManFM & PCManFM-Qt (LXDE / LXQt)

Option 1: Install via Terminal (Fastest)

1. Open your terminal in the folder where you saved install-linux-file-tools.sh (for example, cd ~/Downloads).
2. Run the installer:bash
bash install_nemo_file_tools_bundle-v2.sh
The script automatically detects which file managers you have installed, sets up the right-click integrations, and restarts Nemo/Caja/Nautilus if running.

Option 2: Install via GUI (No Terminal Needed)

1. Open your file manager and go to the folder where you downloaded install_nemo_file_tools_bundle-v2.sh.
2. Right-click install_nemo_file_tools_bundle-v2.sh and open Properties.
3. Go to the Permissions tab and enable Allow executing file as program (or Is executable), then close Properties.
4. Double-click install_nemo_file_tools_bundle-v2.sh and select Run or Run in Terminal.
	• Note for GNOME/Nautilus users: Modern Nautilus versions don't run .sh scripts directly on double-click—right-click the file and choose Run as a Program, or use Option 1.

Where to Find the Options After Installing

• Nemo / Thunar / Dolphin: Right-click any folder (or empty space inside a folder) → Find Large Files... / Find Duplicate Files... (under Actions in Dolphin).
• Nautilus / Caja: Right-click any folder → Scripts → Find Large Files / Find Duplicate Files.
• PCManFM / PCManFM-Qt: Right-click any folder → Custom Actions → Find Large Files... / Find Duplicate Files....

Controls & Shortcuts

• Double-click or Enter: Opens your file manager and highlights the selected file.
• Ctrl+Click / Shift+Click: Select multiple files at once.
• Select All Copies (Keep 1st): (Duplicate Finder) Automatically highlights all duplicate copies across every group while leaving the first copy untouched.
• Delete key (or Delete Permanently button): Permanently deletes selected files after a confirmation prompt.
• Esc: Closes the results window.

Screenshots:

Right Click Action:

<img width="241" height="200" alt="Screenshot" src="https://github.com/user-attachments/assets/081a1897-5b84-46a8-880d-055dbc280c44" />

Find Duplicate Files:
<img width="980" height="572" alt="Screenshot" src="https://github.com/user-attachments/assets/efbe7d54-8dd8-4969-8bec-c68f640941ad" />

Find Large Files:
<img width="900" height="532" alt="Screenshot" src="https://github.com/user-attachments/assets/25cd9cdc-7454-4b7b-bc56-f211a4f60272" />


