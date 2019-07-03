# Snowdrop – The Quick Guide

**MacOS**
```console
$ brew tap --force-auto-update koordinates/snowdrop git@github.com:koordinates/snowdrop.git
$ brew install --HEAD snowdrop
```

## Import to a new repository

Start with a GeoPackage dataset.

`snow --repo=/path/to/myproject.snow/ import-gpkg my.gpkg mytable`

To find the tables in a GeoPackage, call `snow import-gpkg --list-tables my.gpkg`

> ℹ️ This will be improved soon

## Checkout a working copy

To create a working copy for a repository, from the repository directory run:

`snow checkout --working-copy=myproject.gpkg mylayer`

This will create a GeoPackage.

## Workflow

Your repository consists of two "trees" maintained by snowdrop. The first one is your *working copy* which is a GeoPackage holding the features you access & edit with your data tools. The second one is the *HEAD* which points to the last commit you've made.

## Using the Working Copy

Editing with QGIS/ArcGIS/GDAL/etc:

- Will track all changes made to the repository layer.
- Additions/edits/deletes of features are supported
- Editing of a feature's primary key value is supported
- Schema changes should be detected, but aren't supported yet (will error).
- In QGIS, use F5 to refresh your map after changing the underlying working-copy data using `snow`.

## Commit

To commit changes you've made to your working copy, use:

`snow commit -m "Commit message"`

Now the file is committed to the *HEAD*.

Before committing changes, you can also preview them by using `snow diff`

## Branching

Branches are used to make changes isolated from each other. The master branch is the "default" branch when you create a repository. Use other branches for editing and merge them back to the master branch upon completion.

Create a new branch named "edit_x" and switch to it using: `snow checkout -b edit_x`

Switch back to master: `snow checkout master`

And delete the branch again: `snow branch -d edit_x`

## Merge

To merge another branch into your active branch (e.g. master), use `snow merge <branch>`

Snowdrop tries to auto-merge changes.

## Tagging

it's recommended to create tags for data releases. You can create a new tag named `2019.3` by executing

`snow tag 2019.3 1b2e1d63`

the `1b2e1d63ff` stands for the first few characters of the commit id you want to reference with your tag. You can get the commit id by looking at the...

## Log

in its simplest form, you can study repository history using `snow log`

`snow show` will show the latest HEAD commit

`snow status` shows a summary of your branch state and working copy changes.

## Switch back to an old revision

Find the commit id (or tag or branch) you want to reference from `snow log` , then switch your working copy to it using `snow checkout 1b2e1d63`

## Replace working copy changes

You can replace edits to your working copy using the command `snow reset`. This replaces the changes in your working copy with the last content in *HEAD*.