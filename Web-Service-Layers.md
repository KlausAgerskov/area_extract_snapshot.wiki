# Web service layers

Layers from **ArcGIS REST** (Feature/Map Services), **WFS** and **OGC API –
Features** are read from the server during the export.

## The problem: silent gaps

When a single server request fails, QGIS writes a warning in the log – for example

```
Error transferring https://…/MapServer/0/query?f=json&objectIds=1056901,…
- server replied: Unknown Code
```

– and **skips the features of that request** without stopping. The layer
simply delivers fewer features. One failed request can mean 100 missing
features.

## What the plugin does

1. While a web layer is exported, the plugin watches the QGIS log for errors
   on that layer's URL (independent of the QGIS language).
2. If errors occur, the layer is **read again** – up to **3 attempts** in total,
   with a short pause. Features already downloaded are cached by QGIS, so only
   the missing ones are requested again.
3. If the layer is complete after a retry, `export_info.txt` notes
   *Read again after network errors*.
4. If requests still fail in the last attempt:
   - the message bar shows **INCOMPLETE export**,
   - `export_info.txt` lists the affected layers under
     *INCOMPLETE – server errors, features are missing*,
   - `INCOMPLETE_EXPORT.txt` stays in the folder.

## Good practice

- Avoid panning and zooming the map during a large export – it creates extra
  requests to the same server.
- If errors are frequent, try again later or at a quieter time of day.
- Check the timeout under *Settings ▸ Options ▸ Network*.
