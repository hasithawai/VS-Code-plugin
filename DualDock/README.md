# DualDock

**By Hasitha Waidyasooriya**

Edit files on your computer and one SSH server in the same VS Code window. Drag a script and its dependencies to the server, run it in an SSH terminal and preview the results before downloading them.

**[Download DualDock 2.2.2 for VS Code (.vsix)](https://raw.githubusercontent.com/hasithawai/VS-Code-plugin/0af0b1694c4e650b84500a59d8d2173ec0033071/DualDock/dualdock-2.2.2.vsix)** · [SHA-256 checksums](SHA256SUMS.txt) · [Installation](#installation) · [Connect an SSH server](#connect-an-ssh-server) · [Features](#features) · [Screenshots](#screenshots)

![DualDock workspace with reports and metrics.csv selected on the remote server, a CSV preview, system monitors and two terminals](screenshots/workspace.png)

**What changed in 2.2.2** — [Group transfers](#copy-files-and-folders-together) now handle fast mouse drags in both directions, including when VS Code skips intermediate mouse movements. [Two-step Trash review](#review-before-moving-to-trash) helps prevent accidental deletions.

## Installation

Use desktop VS Code 1.90 or later on macOS, Windows or Linux. Open a trusted folder in a local window. DualDock handles its own SSH connection, so start outside a Remote SSH, WSL or container session.

1. Download the [DualDock 2.2.2 VSIX](https://raw.githubusercontent.com/hasithawai/VS-Code-plugin/0af0b1694c4e650b84500a59d8d2173ec0033071/DualDock/dualdock-2.2.2.vsix). This build is unsigned. Install it only if you trust the source.
2. Open **Extensions** with **⇧⌘X** on macOS or **Ctrl+Shift+X** on Windows and Linux.
3. Open the **…** menu at the top of the Extensions view, choose **Install from VSIX…** and select `dualdock-2.2.2.vsix`.
4. If VS Code asks you to reload, finish any active terminal work first.
5. Select **DualDock** in the Activity Bar or run **DualDock: Show Local and Remote** from the Command Palette.

To install from the command line, run this in the folder containing the download.

```sh
code --install-extension dualdock-2.2.2.vsix
```

## Connect an SSH server

You need OpenSSH on your computer and Python 3.6 or later on the server. DualDock runs its remote helper under your SSH account without a permanent server installation.

1. In a local terminal, replace `user@server` with your account and hostname or SSH alias and run `ssh user@server python3 --version`. On first connection, verify the server fingerprint with its administrator before accepting it.
2. In the **Remote** pane, click **Connect**. Choose an SSH alias or enter `user@server`. Use an alias for custom ports.
3. OpenSSH tries your SSH agent and configured keys first. If a key is locked, enter its private key passphrase when prompted. If no key works and the server allows password login, enter your server account password. The Remote pane shows which method succeeded.
4. Click **+** in each pane to add your project folders. DualDock remembers them by workspace and remote host. To change servers, choose **⋯ → Switch SSH host…**.

DualDock saves neither passphrases nor passwords. Each terminal opens a separate SSH connection and may prompt again.

## Features

- **Independent explorers.** Expand folders on either machine, use **/** to browse from the filesystem root or choose **⋯ → Add folder by path…**. Your account permissions determine what you can access.
- **Automatic refresh.** Expanding or collapsing folders, selecting files and using context menus recheck folder contents. Use **Refresh** to see external changes immediately.
- **Editing.** Color-coded **L** and **R** badges distinguish files with the same name. Save to the original location with **⌘S** or **Ctrl+S**. Remote editing supports files up to 64 MiB each.
- **Transfers.** Drag files or folders between panes or choose **Copy to Opposite Pane**. Check the destination before confirming. For existing files, choose **Overwrite** or **Skip**. Copies skip symbolic links and special files.
- **Terminals.** Start a shell in a selected folder or open local and remote shells together.
- **Monitoring.** Choose which CPU, RAM, disk and process readings to show independently on each machine.

### Right-click menus

Right-click a file or folder in the sidebar or side-by-side view. Choose **Rename…** or press **F2** on a focused item. DualDock protects existing destinations, saved sidebar roots and unsaved edits. Remote rename requires a server that supports renaming without overwriting.

Use **New File…**, **New Folder…**, **Copy Name**, **Copy Path** or **Open Terminal Here** to work in the selected location. **Remove Folder from Sidebar** leaves files in place. **Delete… (Move to Trash)** opens a separate review for the machine where the items are stored.

## Screenshots

The [full workspace](screenshots/workspace.png) and the seven previews below use sample files, settings, terminals and readings. Teal marks the local computer and violet marks the SSH server.

### Copy files and folders together

1. In the colored sidebar or **⋯ → Show side-by-side files**, hold **⌘** on macOS or **Ctrl** on Windows and Linux while clicking individual files and folders. Use **Shift-click** to select a range.
2. Select on one side at a time. Selecting an item on the other machine clears the previous selection. A selected folder includes its contents.
3. Drag any selected row onto a folder in the opposite sidebar or into the opposite pane in the side-by-side view. Check the item count and destination, then choose **Copy**. The originals stay in place.

Here, the local selection contains the `src` folder, `config.json` and `run.py`. The highlighted remote pane is the destination. **Copy to Remote → (3)** sends the same group without dragging.

![Three local items selected together with the remote pane outlined as the drop target](screenshots/multi.png)

To bring results back, select the remote items and drag them to Local or choose **Copy to Local**. The [workspace preview](screenshots/workspace.png) shows `reports` and `metrics.csv` ready for download. In the sidebar, right-click a selected item and choose **Copy to Opposite Pane**.

### Review before moving to Trash

Choose **Delete… (Move to Trash)** in the context menu. For multiple items, use the sidebar. The side-by-side **Delete…** button accepts one item at a time.

1. **Review deletion** shows the machine, item count and full paths. Check the folder contents before choosing **Continue to confirmation**.
2. **Move to Trash** becomes available after a short delay to guard against double-clicks. Both steps focus **Cancel**. Press **Esc** or close the review to stop.

![The two red review screens shown together, listing a remote folder and file with Cancel focused at the final step](screenshots/trash.png)

DualDock rechecks the listed items before moving them. A folder includes everything inside it. If the machine lacks Trash support, the operation stops. A batch can finish partially if a later item fails.

### Colors and startup folders

Click the **⚙︎** next to Refresh in either explorer or run **DualDock: Open Settings**. Both gears open the same eight settings. VS Code displays the `LtoR` prefix as **Lto R** in the labels.

- **Color Scheme** offers eight choices per machine. The defaults are blue and orange. New terminals use the selected scheme. Existing shells keep running with their original colors.
- **Default Path** accepts an absolute path or `~` for home. Leave it blank to restore saved folders. Reopen the transfer tab to apply a new starting path.
- **Use Last Added Path** gives the most recently added sidebar folder priority over the default. History stays separate by workspace and SSH host. Switch it off to return to the configured path.

This sample Settings preview shows a fixed local path and a remote path that yields to the last folder added on that server.

![Example LtoR settings with teal and violet selected, two startup paths and remote history enabled](screenshots/settings.png)

### Edit local and remote code together

Open a file from each explorer and drag one tab into a second editor group. Check the **L** and **R** badges before saving.

![Local run.py and remote report.py in split editors above two terminals, with both explorers and monitors visible](screenshots/editor.png)

### Run two terminals

Choose **⋯ → Open both side by side** in either explorer. Here the local terminal checks a project configuration while the remote terminal shows the latest log entries.

![Teal local terminal displaying project settings and violet SSH terminal displaying the run log](screenshots/terminals.png)

### Preview a file before copying

Choose **⋯ → Show side-by-side files** or run **DualDock: Open Local and Remote**. Select a file and click **Preview** for a read-only view. Choose **Open** to edit it or **Copy to Local** to bring remote results back. **Hide** closes the transfer tab and remembers both folders.

![Local and remote folders with a read-only preview of metrics.csv and the Copy to Local button](screenshots/transfer.png)

### Monitor both machines

**Top Memory** lists the three processes using the most RAM on each machine, including PID, elapsed time and memory usage. If a reading is delayed, DualDock keeps the last successful list visible with its update time while retrying.

<img src="screenshots/sidebar.png" width="380" alt="Colored sidebar with reports and metrics.csv selected on the remote machine and the three largest processes on each machine">
