# Troubleshooting

### A layer is not in the list
Only **spatial** vector layers are listed. Non-spatial tables and raster
layers are not exported.

### "Selected features only" cannot be ticked
The clip layer has no selection. Select features in the map – the checkbox is
updated automatically while the dialog is open.

### The folder contains `INCOMPLETE_EXPORT.txt`
The export is not complete. Open the file to see why and run the export again.
See [Output and files](Output-and-Files#incomplete_exporttxt).

### The message says features could not be written
See the *Warnings / errors* section in `export_info.txt` and the log panel
(*View ▸ Panels ▸ Log Messages*, tab *Area Extract Snapshot*).

### Web layers have fewer features than expected
See [Web service layers](Web-Service-Layers).

### A field called `fid_orig` appears
GeoPackage reserves `fid`. A `fid` field that is not a unique integer key in
the source is renamed.

### The newest folder is not at the bottom
Folder names use month letters (`2026-dec-21`), so name order is not date
order. Sort by *date modified*.

### Two buttons after upgrading
Uninstall the old *Local Clip Export* – see [Installation](Installation).

### Still stuck?
Open an [issue](https://github.com/KlausAgerskov/area_extract_snapshot/issues)
with your QGIS version, the data source type and the content of `export_info.txt`.
