Show changes between commits, commit and working tree, etc

```
kart diff [options]
kart diff [options] <commit> [<dataset>[:<pk>]]...
kart diff [options] <commit>...<commit> [<dataset>[:<pk>]]...
```

## Flags
`--exit_code` - process exits with code 1 if different, 0 if no difference.

`--output <output_path>`

`-o, --output-format <output_format>` - specify output format with one of: `text`, `html`, `json`, `geojson`, `quiet`

## JSON output
```
{
    "kart.diff/v1": {
        "<layer_1>": {
            "meta": {...},
            "feature": [...]
        },
        "<layer_2>": {
            "meta": {...},
            "feature": [...]
        }
    }
}
```

(Where `<layer_1>` and `<layer_2>` are the names of two different datasets within the database that both have diffs. There could be any number of these.)

### Meta items
The `meta` object shows which metadata for a particular dataset has changed. The metadata for a dataset is represented as a few different objects called "meta items", and the meta diff shows how those meta items have changed. For instance, if the title of the "suburbs" layer was renamed from "Suburb boundaries" to "Suburb boundaries - source: Fire Dept", that would have the following meta diff:

```
{
    "kart.diff/v1": {
        "suburbs": {
            "meta": {
                "title": {
                    "-": "Suburb boundaries",
                    "+": "Suburb boundaries - source: Fire Dept"
                }
            }
            "feature": [...]
        }
    }
}
```

For more about meta items, see the [meta items](https://github.com/koordinates/kart/wiki/meta-items) page.

### Features
The `feature` array has the following structure:
```
[
    {"+": {<new_feature_1>}},                           # new feature added         (INSERT)
    {"-": {<old_feature_2>}, "+": {<new_feature_2>}},   # existing feature modified (UPDATE)
    {"-": {<old-feature_3>}}                            # existing feature deleted  (DELETE)
]
```
Each of the objects inside the featureChanges array represents a change, where a feature has been added, modified, or deleted. There could be any number of these changes.

#### Feature objects
The features are simply JSON objects with a key and value for each field. For example:
```
{
    "fid": 75410,
    "geom": "0101000000C01313C2D34F654004E00B93293A46C0",
    "name": "Area 51",
    "use": "Secret",
}
```
Geometries are output as strings using hex-encoded [Well-Known Binary](https://en.wikipedia.org/wiki/Well-known_text_representation_of_geometry#Well-known_binary).