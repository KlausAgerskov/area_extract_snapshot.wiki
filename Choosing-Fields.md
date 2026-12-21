# Choosing fields

An extract often leaves QGIS – to a consultant, a colleague or a field team.
By default every field of a layer is exported, **including fields that are
hidden in the form and fields from joins**. A cadastral extract may for example
contain owner names even though the map only shows the parcel number.

## Choosing fields per layer

1. Click a layer in **Layers to export**.
2. The field list on the right shows what will be exported. Untick fields
   that must not be included – or use **All fields** / **No fields**.
3. The layer list shows how many fields are kept, e.g.
   `Jordstykker (3 of 5 fields)`.

Fields are marked when they need attention:

| Mark | Meaning |
|---|---|
| `– hidden in form` | The field has the *Hidden* widget in the attribute form. |
| `– joined` | The field comes from a join with another layer. |
| `– virtual` | An expression (virtual) field. Its calculated values are exported. |

The alias is shown in brackets after the field name.

## Hidden fields

Tick **Never export fields that are hidden in the attribute form** to leave
out every hidden field of every layer, whatever is ticked in the field list.

## How the choice is remembered

The plugin remembers the fields you **untick** – an exclusion list – not the
fields you keep. The list is stored **on the layer, in the QGIS project
(.qgz)**: save the project and the choice is there next time, also for
colleagues who open the same project.

> **New fields are exported automatically.** If a field is added to the source
> layer later – for example a new column in PostGIS or an ArcGIS service – it is
> not on the exclusion list and will be included in the next export.

For external deliveries:

- Check the field list for each layer before you export, especially if the
  source may have changed since last time.
- Check the exported fields in `export_info.txt` afterwards.
- Use **Never export fields that are hidden in the attribute form** as an
  extra safeguard: hide sensitive fields in the form, and they are left out
  even if the field choice was never updated.

## Documentation

`export_info.txt` lists, for every layer, the exported fields and the fields
that were left out.

## What is written

Only the field name, type, length and precision are written. Aliases, default
values, constraints and widget settings stay in QGIS.
