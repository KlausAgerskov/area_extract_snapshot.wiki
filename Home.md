# Area Extract Snapshot

**Area Extract Snapshot** is a QGIS plugin that saves a **local, clipped copy** of the
vector layers you choose – limited to a project area and stamped with the date.

Use it when heavy analyses on large or remote data (PostGIS, WFS, ArcGIS
Feature/Map Services, national datasets) should run on a small, fast local
extract instead of on the live source.

![Area Extract Snapshot dialog](images/dialog.png)

## What it does

- **Clip area** – a polygon layer (selection aware) or the current map extent,
  optionally enlarged with a buffer in meters.
- **Layers and fields** – tick the layers to export and untick fields that must
  not leave QGIS. Field choices are saved in the QGIS project.
- **Output** – a dated subfolder such as `Skovprojekt_Nord_2026-dec-21_1325`
  with one GeoPackage, or one file per layer (GeoPackage, Shapefile,
  FlatGeobuf, GeoJSON).
- **Styles** – symbology, labels, rendering and map tips are copied with the data.
- **Documentation** – `export_info.txt` records clip area, buffer, layers,
  fields and feature counts.
- **Safe by design** – unfinished or incomplete exports are clearly marked,
  failing web-service requests are retried, and the export runs in the
  background.

Works with **QGIS 3.22+ (Qt5)** and **QGIS 4 (Qt6)**.

## Get started

1. [Installation](Installation)
2. [User guide](User-Guide) – the dialog step by step
3. [Choosing fields](Choosing-Fields) – keep sensitive attributes out of an extract
4. [Output and files](Output-and-Files) – what ends up in the folder
5. [Web service layers](Web-Service-Layers) – ArcGIS REST, WFS and network errors
6. [Troubleshooting](Troubleshooting)
7. [Changelog](Changelog)

The user guide is also built into the plugin: click **Help** in the dialog or
choose *Vector ▸ Area Extract Snapshot ▸ Help*.

## Feedback

Bugs and ideas are welcome in the
[issue tracker](https://github.com/KlausAgerskov/area_extract_snapshot/issues).
