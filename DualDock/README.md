# DualDock

**By Hasitha Waidyasooriya**

Work on your computer and one SSH server in the same VS Code window. Edit a script locally, run it on the server and preview the results before copying them back. The examples use teal for Local and violet for Remote. You can choose both colors.

**[Download DualDock 2.1.1 for VS Code (.vsix)](https://raw.githubusercontent.com/hasithawai/VS-Code-plugin/5bf2a2e38ce02c28f478271d75cf93976fa0e5e5/DualDock/dualdock-2.1.1.vsix)** · [Offline bundle (.zip)](https://raw.githubusercontent.com/hasithawai/VS-Code-plugin/5bf2a2e38ce02c28f478271d75cf93976fa0e5e5/DualDock/dualdock-2.1.1.zip) · [Installation](#installation) · [Connect an SSH server](#connect-an-ssh-server) · [Features](#features) · [Screenshots](#screenshots)

![DualDock workspace with local and remote explorers, resource monitors, a CSV preview and two terminals](screenshots/workspace.png)

## Installation

Use desktop VS Code 1.90 or later on macOS, Windows or Linux. Open a trusted folder in a local window. DualDock handles its own SSH connection, so start outside a Remote SSH, WSL or container session.

1. Download the **DualDock 2.1.1 VSIX** above. This build is unsigned. Install it only if you trust the source.
2. Open **Extensions** with **⇧⌘X** on macOS or **Ctrl+Shift+X** on Windows and Linux.
3. Open the **…** menu at the top of the Extensions view, choose **Install from VSIX…** and select `dualdock-2.1.1.vsix`.
4. If VS Code asks you to reload, finish any active terminal work first.
5. Select **DualDock** in the Activity Bar or run **DualDock: Show Local and Remote** from the Command Palette.

To install from the command line, run this in the folder containing the download.

```sh
code --install-extension dualdock-2.1.1.vsix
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

Use **New File…**, **New Folder…**, **Copy Name**, **Copy Path** or **Open Terminal Here** to work in the selected location. **Remove Folder from Sidebar** leaves files in place. **Delete… (Move to Trash)** asks for confirmation and requires trash support on the destination machine.

## Screenshots

The [full workspace](screenshots/workspace.png) above and the views below use sample files, terminal sessions and system readings.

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

![Local and remote sidebar panels showing CPU, RAM, disk usage and elapsed times for the three largest processes](screenshots/sidebar.png)
