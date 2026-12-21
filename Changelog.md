# Changelog

## 0.7.2

Fix: features that only touch the clip area (shared edge or corner) were counted as write errors. Features that cannot be clipped or written, and layers that cannot be created, now mark the export as INCOMPLETE (INCOMPLETE_EXPORT.txt is kept). Help explains that unticked fields are remembered, so new source fields are exported. License: GPLv3.

## 0.7.1

Change Experimental status from True to False

## 0.7.0

Dates use month abbreviations (2026-dec-21) in folder names, export_info.txt and markers to avoid day/month mix-ups. New Help button and menu entry showing the user guide inside QGIS.

## 0.6.0

Renamed from "Local Clip Export" to "Area Extract Snapshot". Settings and per-layer field choices saved under the old name are taken over.

## 0.5.1

Exported layers added to the project are collapsed in the layer tree.

## 0.5.0

Web-service layers (ArcGIS REST, WFS …): network errors logged by QGIS while reading a layer are detected; the layer is read again (up to 3 attempts). If requests still fail the export is reported as INCOMPLETE and the INCOMPLETE_EXPORT.txt marker is kept.

## 0.4.0

New option: skip layers with no features in the clip area (no empty files or GeoPackage tables); skipped layers are listed in export_info.txt.

## 0.3.1

The active layer is preselected as clip layer when it is a polygon layer.

## 0.3.0

Only symbology, labels, rendering and map tips are copied from the source layer style; forms, field configuration, aliases, actions, variables and layer flags are no longer carried over.

## 0.2.2

Fix: "Layer required by the project" was copied with the layer style; exported layers are now always removable.

## 0.2.1

Fix: features stored as curved types (e.g. MultiSurface in a MultiPolygon layer, common in data from ArcGIS/SQL Server) were rejected by FlatGeobuf. Geometries are now conformed to the output layer type.

## 0.2.0

Choose which fields are exported per layer (saved in the project), option to never export fields hidden in forms; output folder is reserved atomically (safe on shared drives); INCOMPLETE_EXPORT.txt marks unfinished exports; more robust error handling

## 0.1.0

First release
