Turn a commit into a patch that can be applied elsewhere.

```
kart create-patch <commit>
```

A patch is always JSON, and is very similar to `kart diff` output when kart diff has `--output-format=json` specified.

### Patch format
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
    "kart.patch/v1": {
        "authorName": "Example Author",
        "authorEmail": "example.author@example.com",
        "authorTime": "2020-07-16T23:07:14Z",
        "authorTimeOffset": "+12:00",
        "message": "Example commit message"
  }
}
```
Where <layer_1> and <layer_2> are the names of two different datasets within the database that were both changed in the commit that is being turned into a patch. There could be any number of these. This part of the patch shows what the commit changed.

The "kart.diff/v1" part is exactly the same as the `kart diff` JSON output when `--output-format=json` is specified - see [`kart diff`](https://github.com/koordinates/kart/wiki/kart-diff).

The "kart.patch/v1" part contains information about the commit as it was written, so that when the patch is applied, the resulting commit can have these same attributes. Other commit attributes will be newly generated when the patch is applied - eg, the commit-time attribute.
