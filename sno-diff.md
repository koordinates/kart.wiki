# sno diff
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

`metachanges` has the following structure:
```
TODO
```

`featureChanges` has the following structure:
```
TODO
```