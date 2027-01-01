# Multihost Controller

**By Hasitha Waidyasooriya**

Monitor and manage your local computer and multiple SSH servers in one VS Code window. Each machine has its own file explorer, terminal and live system monitor. You can follow logs on one server, run commands on another and edit files locally without switching windows.

**[Download Multihost Controller 2.3.1 for VS Code (.vsix)](https://raw.githubusercontent.com/hasithawai/VS-Code-plugin/main/Multihost-Controller/multihost-controller-2.3.1.vsix)** · [Installation](#installation) · [Features](#features) · [Dashboard layouts](#dashboard-layouts)

![Rows layout with three hosts showing local test results, an API access log and Redis statistics alongside live monitors](screenshots/rows.png)

## What’s new in 2.3.1

After you select **Hide editor**, switching to DualDock or another sidebar tool closes the temporary dashboard tab and brings your files back. Return to Multihost in the same VS Code window to resume the expanded dashboard with the same layout, divider positions and running shells.

### Dashboard controls added since 2.0.0

- Drag the divider between the sidebar and editor to resize the dashboard. The last column follows the divider without leaving a gap.
- Drag horizontal or vertical dividers between machines. Inside each machine, resize the explorer, terminal and monitor independently.
- Click **Rows**, **Columns** or **Grid** to reset all machine and panel sizes, even if that layout is already selected.
- Select **Hide editor** to use the active editor group for the dashboard. Files stay open. Select **Show editor** or open a file to return to the sidebar. In a split editor, only the active group is covered.

## Installation

Use desktop VS Code 1.90 or newer in a trusted workspace on macOS, Windows or Linux.

1. Download the **2.3.1 VSIX** using the link above.
2. Open **Extensions** in VS Code with **⇧⌘X** on macOS or **Ctrl+Shift+X** on Windows and Linux.
3. Open the **…** menu at the top of the Extensions view. Choose **Install from VSIX…** and select `multihost-controller-2.3.1.vsix`.
4. Finish any work in active dashboard shells before reloading. Open the Command Palette and run **Developer: Reload Window**.
5. Click **Multihost Controller** in the Activity Bar. In **Local**, browse to a folder and click **Start shell**.

The SHA-256 checksum for the 2.3.1 VSIX is `5875f98ef57a6b8a510549535dd71afcb7177fabf9ba63489da878ee3a0b60eb`.

If you use the VS Code command line, you can also install from the directory containing the download.

```sh
code --install-extension multihost-controller-2.3.1.vsix
```

On Linux desktops, dashboard shells use the terminal module supplied by VS Code. If your build lacks that module, choose **Pop out** to use an integrated terminal.

## Connect an SSH server

You need OpenSSH on your computer and Python 3 on the Unix-like server. Full remote monitoring uses Linux `/proc`.

1. Connect once in a terminal and verify the server fingerprint with a trusted source before accepting it.
2. Choose **＋ SSH profile** and select an SSH alias or enter a hostname or `user@host`. Configure custom ports in your OpenSSH configuration.
3. Click **Connect**. Multihost tries your SSH agent and configured keys first. **Unlock SSH key** asks for your private key passphrase. If no key is accepted and the server allows password login, **Server password** asks for your account password.
4. Open a folder on the server and click **Start shell**. Repeat for each additional host.

Multihost saves neither passphrases nor passwords. Each terminal makes a separate connection and may ask again.

## Features

- **Live monitoring** shows CPU, load, memory, free disk space on the home volume and network rates. The top three processes by resident memory include PID, RAM and elapsed time. If a reading is delayed, the last successful list stays visible with its update time. Use **Hide monitoring** on any host to pause sampling.
- **Host-specific terminals** start in the selected folder and stay on that machine as you browse. **End shell** closes the dashboard terminal and expands the explorer. **Disconnect** stops browsing and monitoring while leaving open shells running.
- **Independent explorers** let you add or remove sidebar folders and expand each tree separately. Removing a folder from the sidebar leaves its files in place. **Home** brings back the home directory.
- **File editing** keeps identically named files on different hosts in separate tabs. Host colors and the status bar help identify where your changes will be saved. Remote editing supports regular files up to 8 MiB.
- **Cross-host copying** works by drag and drop or **Copy to Another Host…**. Review the destination before confirming. Transfers pass through your computer and skip existing names and symbolic links. Copies do not preserve executable permissions.
- **Session restore** remembers the layout, folders and expansion states. When you reopen the workspace, Multihost can reconnect hosts and start fresh shells in their previous starting folders. It does not restore running jobs or terminal history.

### Right-click menus

Right-click a file or folder to create a **New File…** or **New Folder…**, **Copy Name**, **Copy Path**, **Refresh**, or **Open Terminal Here**. New items go inside the selected folder or beside the selected file.

Choose **Rename…** or press **F2** on a focused item. Existing destinations, sidebar roots and unsaved edits are protected. Remote rename requires a server that supports renaming without overwriting. **Delete… (Move to Trash)** asks for confirmation and requires a working `/usr/bin/gio trash` on SSH servers.

## Dashboard layouts

Choose a layout in the dashboard footer. Switching layouts keeps your shells running. The screenshots use sample data. There is no fixed host limit. Capacity depends on your computer, network and SSH servers.

### Rows

The [first screenshot](screenshots/rows.png) shows one machine per row, with monitoring to the right when space allows. Scroll vertically to reach more hosts.

### Columns

Compare terminal output side by side, with each host’s monitor below its shell. Scroll horizontally to see more machines.

![Columns layout with three color-coded explorers, terminals and monitoring panels](screenshots/columns.png)

### Grid

View two machines per row. Additional machines start new rows, and the dashboard scrolls when they no longer fit.

![Grid layout with Local, api-01, cache-02 and worker-03 in four separate panels](screenshots/grid.png)
