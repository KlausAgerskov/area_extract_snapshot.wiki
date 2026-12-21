# Output and files

## The snapshot folder

Every export creates a new subfolder in the chosen folder:

```
<name>_<YYYY-mon-DD_HHMM>
Skovprojekt_Nord_2026-dec-21_1325
```

Months are written as letters (`jan` … `dec`) so day and month cannot be
mixed up. Note that sorting folders **by name** is then no longer
chronological – sort by *date modified* to find the newest.

If the folder already exists – for example because a colleague exported to
the same shared drive within the same minute – `_2`, `_3` … is added. The
folder is reserved before anything is written, so two exports can never write
into the same folder.

## Contents

| File | Content |
|---|---|
| `<subfolder>.gpkg` | All layers (option *One GeoPackage with all layers*) incl. styles in the `layer_styles` table. |
| `<layer>.gpkg/.shp/.fgb/.geojson` | One file per layer (option *Separate file per layer*). Styles as `<layer>.qml`. |
| `clip_boundary` | The clip area incl. buffer, with the attributes `source`, `buffer_m` and `created`. |
| `export_info.txt` | Clip area, CRS, buffer, options, each layer with feature count, exported and excluded fields, skipped layers, warnings. |
| `INCOMPLETE_EXPORT.txt` | **Only present if the export is not complete** – see below. |

Layer names are made safe as file and table names (Danish letters are kept).

## INCOMPLETE_EXPORT.txt

The marker file is written as soon as the folder is created and removed only
when all layers, styles and `export_info.txt` have been written.

**If the file is in a folder, do not use the data.** It means that the export

- was cancelled,
- failed (the error is written in the file),
- is missing features that could not be clipped or written,
- is missing features because a web service failed
  (see [Web service layers](Web-Service-Layers)), or
- was interrupted because QGIS was closed.

Run the export again.

## Geometry and attributes

- Each layer keeps its own CRS.
- Clipped line and polygon layers are written as multi-geometries.
- Features that only touch the clip area (a shared edge or corner) are not
  exported – they have no part inside the area. This is not an error.
- Curved geometries (e.g. *MultiSurface* in a *MultiPolygon* layer, common in
  data from ArcGIS / SQL Server) are converted to the layer's type, so strict
  formats such as FlatGeobuf accept every feature.
- GeoPackage reserves the field name `fid`. A `fid` field that is not an
  integer primary key in the source is renamed to `fid_orig`.
