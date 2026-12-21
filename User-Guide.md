# User guide

Open the dialog with the toolbar button or *Vector ▸ Area Extract Snapshot ▸
Create area snapshot…*. The dialog can stay open while you work in the map –
for example to change the selection on the clip layer.

![Dialog](images/dialog.png)

## 1. Clip area

| Option | What it does |
|---|---|
| **Polygon layer** | Clips with the features of a polygon layer. The active layer in the Layers panel is preselected when it is a polygon layer. |
| **Selected features only** | Ticked automatically when the clip layer has a selection; only the selected features are used. Without a selection all features are used. |
| **Current map canvas extent** | Clips with the visible map area. A rotated map is respected. |
| **Buffer around clip area** | Enlarges the clip area by a distance in **meters** – also for layers in a geographic CRS (buffered in the matching UTM zone). |

## 2. Layers to export

All spatial vector layers of the project are listed in layer-tree order.

- Tick layers one by one, or use **Select all**, **Select none** or
  **Visible layers**. The filter box narrows the list.
- Click a layer to see its fields on the right – see
  [Choosing fields](Choosing-Fields).

Options:

| Option | What it does |
|---|---|
| **Never export fields that are hidden in the attribute form** | Leaves out fields with the *Hidden* widget in every layer. |
| **Clip features at the boundary** | Cuts geometries at the clip area. Untick to keep whole features that intersect the area. |
| **Include the clip area as a layer** | Writes the (buffered) clip area as the layer `clip_boundary`. |
| **Skip layers with no features in the clip area** | Such layers get no file and no GeoPackage table; they are listed in `export_info.txt`. |

## 3. Output

| Option | What it does |
|---|---|
| **Folder** | Where the snapshot folder is created – a local disk or a shared drive. |
| **Name** | First part of the subfolder name. Suggested from the clip layer (or the selected feature's display name) until you type your own. |
| **Subfolder** | Preview of the folder that will be created: `<name>_<YYYY-mon-DD_HHMM>`. |
| **One GeoPackage with all layers** | All layers in `<subfolder>.gpkg`. |
| **Separate file per layer** | One file per layer: GeoPackage, Shapefile, FlatGeobuf or GeoJSON. |
| **Save layer styles with the data** | Stores the style in the GeoPackage, or as a `.qml` file next to other formats. |
| **Add exported layers to the project** | Adds the result as a new group (layers collapsed). |

Months are written as letters (`2026-dec-21`) to avoid mixing up day and month.

## 4. Export

Click **Export**. The export runs as a background task – you can keep working,
follow the progress in the task manager at the bottom of QGIS, or cancel it there.

When it is done, a message shows how many layers and features were saved,
with an **Open folder** button. See [Output and files](Output-and-Files).

## Which style settings are copied?

Only **Symbology, Labels, Rendering** (scale visibility, opacity, blending …)
and **Map tips**. Forms, field configuration, aliases, actions, joins,
variables, diagrams and layer flags such as *Layer required by the project*
are not carried over to the copy.
