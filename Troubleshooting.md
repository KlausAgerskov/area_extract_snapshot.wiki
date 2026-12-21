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

### The message says INCOMPLETE export
Data is missing – features could not be clipped or written, a layer could not
be created, or a web service failed. See the *INCOMPLETE* section in
`export_info.txt` and the log panel (*View ▸ Panels ▸ Log Messages*, tab
*Area Extract Snapshot*). Run the export again.

### A new field turned up in the export
The plugin remembers the fields you untick, so new fields in the source are
exported automatically. See [Choosing fields](Choosing-Fields#how-the-choice-is-remembered).

### A polygon next to the area is missing
Features that only touch the clip area (shared edge or corner) have no part
inside it and are not exported. Use a small buffer if you want neighbouring
features included.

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
