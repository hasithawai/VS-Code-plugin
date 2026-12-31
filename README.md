# DualDock and Multihost Controller for VS Code

**By Hasitha Waidyasooriya**

Browse files, run commands and monitor local and remote machines in one VS Code window. Choose the extension that fits how you work.

| Extension | Best for | Download |
| --- | --- | --- |
| [DualDock](#dualdock) | Editing and transferring files between your computer and one SSH server | [DualDock 2.1.1 (.vsix)](https://raw.githubusercontent.com/hasithawai/VS-Code-plugin/5bf2a2e38ce02c28f478271d75cf93976fa0e5e5/DualDock/dualdock-2.1.1.vsix) · [Offline ZIP](https://raw.githubusercontent.com/hasithawai/VS-Code-plugin/5bf2a2e38ce02c28f478271d75cf93976fa0e5e5/DualDock/dualdock-2.1.1.zip) |
| [Multihost Controller](#multihost-controller) | Working across several SSH servers at once | [Multihost Controller 2.0.0 (.vsix)](https://raw.githubusercontent.com/hasithawai/VS-Code-plugin/82e18e6b6e9c1711a44a2ccb9632534047b0bbb4/Multihost-Controller/multihost-controller-2.0.0.vsix) |

[Installation](#installation) · [DualDock guide](DualDock/README.md) · [Multihost Controller guide](Multihost-Controller/README.md)

## DualDock

Edit a script locally, run it on the server and preview the results before copying them back. Color-coded **L** and **R** badges distinguish local and remote editor tabs, even when the filenames match.

![DualDock showing local and remote file explorers, a CSV preview, resource monitors and two terminals](DualDock/screenshots/workspace.png)

- Drag files between panes or preview a file before choosing which way to copy it.
- Open local and SSH terminals side by side.
- Use [LtoR settings](DualDock/README.md#colors-and-startup-folders) to choose colors and starting folders separately for each machine.
- Compare CPU, RAM, disk usage and the three largest processes on both machines.

[Explore all six DualDock screenshots and features →](DualDock/README.md#screenshots)

## Multihost Controller

Run tests locally while following API logs and checking a cache server. Each machine has its own explorer, terminal and resource monitor. Switch between rows, columns and a grid while your shells keep running.

![Multihost Controller showing a local machine and three SSH servers in a two-by-two grid](Multihost-Controller/screenshots/grid.png)

- Pin project folders and edit files in tabs marked with the host color.
- Copy files and folders between hosts through your computer.
- Compare CPU load, memory, disk space, network traffic and top processes across hosts.

[Compare all three Multihost Controller layouts →](Multihost-Controller/README.md#dashboard-layouts)

## Installation

Use desktop VS Code 1.90 or later on macOS, Windows or Linux. Start in a local window with a trusted folder.

1. Download your chosen **.vsix** from the table above.
2. Open **Extensions** with **⇧⌘X** on macOS or **Ctrl+Shift+X** on Windows and Linux.
3. Open the **…** menu in the Extensions view, choose **Install from VSIX…** and select the downloaded file.
4. Reload VS Code if prompted, then select the extension in the Activity Bar.

For SSH connections, install OpenSSH locally and make sure Python 3 is available on the server. Follow the connection guide for [DualDock](DualDock/README.md#connect-an-ssh-server) or [Multihost Controller](Multihost-Controller/README.md#connect-an-ssh-server).
