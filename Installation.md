# Installation

## Requirements

- QGIS **3.22 or newer** (Qt5) or **QGIS 4** (Qt6)
- No extra Python packages

## From the QGIS plugin repository

1. *Plugins ▸ Manage and Install Plugins…*
2. While the plugin is marked experimental, tick **Show also experimental
   plugins** under *Settings*.
3. Search for **Area Extract Snapshot** and click **Install Plugin**.

## From a ZIP file

1. Download `area_extract_snapshot.zip` from the
   [releases](https://github.com/KlausAgerskov/area_extract_snapshot/releases).
2. *Plugins ▸ Manage and Install Plugins… ▸ Install from ZIP*.
3. Select the file and click **Install Plugin**.

After installation the plugin adds

- a toolbar button, and
- the menu *Vector ▸ Area Extract Snapshot* with **Create area snapshot…** and **Help**.

## Upgrading from "Local Clip Export"

The plugin was called *Local Clip Export* before version 0.6.0. It now has a new
plugin ID, so QGIS treats it as a different plugin:

1. Uninstall **Local Clip Export**.
2. Install **Area Extract Snapshot**.

Settings (folder, buffer, format …) and per-layer field choices saved in your
projects by the old version are taken over automatically.
