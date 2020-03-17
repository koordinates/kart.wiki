Show changes between commits, commit and working tree, etc

```
sno diff [options] [--] [<dataset>[:pk]...]
sno diff [options] <commit> [--] [<dataset>[:pk]...]
sno diff [options] <commit>..<commit> [--] [<dataset>[:pk]...]
```

## Flags
`--exit_code` - process exits with code 1 if different, 0 if no difference.

`--output <output_path>`

Specify output format with one of:
`--text`, `--html`, `--json`, `--geojson`, `--quiet`

## JSON output
```
{
    "sno.diff/v1": {
        "<layer_1>": {
            "metaChanges": {...},
            "featureChanges": [...]
        },
        "<layer_2>": {
            "metaChanges": {...},
            "featureChanges": [...]
        }
    }
}
```

(Where `<layer_1>` and `<layer_2>` are the names of two different datasets within the database that both have diffs. There could be any number of these.)

The `metaChanges` object has the following structure:
```
TODO
```

The `featureChanges` array has the following structure:
```
[
    [null,              {<new_feature_1>}],    # new feature added         (INSERT)
    [{<old_feature_2>}, {<new_feature_2>}],    # existing feature modified (UPDATE)
    [{<old-feature_3>}, null             ]     # existing feature deleted  (DELETE)
]
```
Each of the two-element arrays inside the featureChanges array represents a change, where a feature has been added, modified, or deleted. There could be any number of these changes. The changes all have exactly two elements - either two features, or one feature and one null, depending on the type of change.

These features are GEOJson features - see the full spec at [geojson.org](https://geojson.org/). Here is one small example of a GEOJson feature:

```
{
    "type": "Feature",
    "geometry": {
        "type": "Polygon",
        "coordinates": [[
              [174.984, 542.928],
              [175.000, 542.924],
              [175.007, 542.937],
              [174.998, 542.940],
              [174.981, 542.944],
              [174.983, 542.928]                
        ]]
    },
    "properties": {
        "fid": 75410,
        "name": "Area 51",
        "use": "Secret",
    },
    "id": "I::75410"
}
```
Every GEOJson feature has four attributes - the `"type"` which is always `"Feature"`, the `"geometry"`, the `"properties"` and the `"ID"`. The ID contains the primary key field of the feature that has been changed, and it has one of following formats, depending on the type of change:
```
"I::1001"     # new feature added with primary key 1001 (I for INSERT)
"D::1002"     # feature deleted with primary key 1002 (D for DELETE)
"U-::1003"    # old version of modified feature with primary key 1003 (U for UPDATE)
"U+::1003"    # new version of modified feature with primary key 1003
```

Note that if a feature is created, deleted, or modified, then the feature's entire geometry and all its properties will be output in the featureChanges array - even if the change only affects a small part of its geometry or of its properties.