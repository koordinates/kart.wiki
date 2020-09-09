# Sno – The Quick Guide

## Installing

**Windows**

Until the next release, Windows support is only available in development builds. Download the "Windows-msi" artifact from a [recent `master` Build](https://github.com/koordinates/sno/actions?query=branch%3Amaster+is%3Asuccess+workflow%3ABuild), unzip, and run the installer.

**macOS**

Download the .pkg installer from the [release page](https://github.com/koordinates/sno/releases)

Or use Homebrew to install: `brew cask install koordinates/sno/sno`

**Linux**

For Debian/Ubuntu-based distributions, download the .deb package from the release page and install via `dpkg -i sno_*.deb`

For RPM-based distributions, download the .rpm package from the release page and install via `rpm -i sno-*.rpm`

## Create a new repository & import dataset

Start with a GeoPackage dataset (`my.gpkg`), and create an empty folder for your new sno project:

```console
$ mkdir myproject
$ cd myproject
$ sno init --import /path/to/my.gpkg
```

Use this repository as the directory to run all the other commands in. This will also create a working copy as `myproject/myproject.gpkg` to use for editing.

## Workflow

Your repository consists of two "trees" maintained by sno. The first one is your *working copy* which is a GeoPackage holding the features you access & edit with your data tools. The second one is the *HEAD* which points to the last commit you've made.

## Using the Working Copy

Editing with QGIS/ArcGIS/GDAL/etc:

- Will track all changes made to layers and tables in the repository.
- Additions/edits/deletes of features are supported
- Editing of a feature's primary key value is supported
- Schema changes should be detected, but aren't supported yet (will error).
- In QGIS, use F5 to refresh your map after changing the underlying working-copy data using `sno`.

## Commit

To commit changes you've made to your working copy, use:

`sno commit -m "Commit message"`

Now the file is committed to the *HEAD*.

Before committing changes, you can also preview them by using `sno diff`

## Branching

Branches are used to make changes isolated from each other. The master branch is the "default" branch when you create a repository. Use other branches for editing and merge them back to the master branch upon completion.

Create a new branch named "edit_x" and switch to it using: `sno checkout -b edit_x`

Switch back to master: `sno checkout master`

And delete the branch again: `sno branch -d edit_x`

## Merge

To merge another branch into your active branch (e.g. master), use `sno merge <branch>`

Sno tries to auto-merge changes.

## Tagging

it's recommended to create tags for data releases. You can create a new tag named `2019.11` by executing

`sno tag 2019.11 1b2e1d63`

the `1b2e1d63ff` stands for the first few characters of the commit id you want to reference with your tag. You can get the commit id by looking at the...

## Log

in its simplest form, you can study repository history using `sno log`

`sno show` will show the latest HEAD commit

`sno status` shows a summary of your branch state and working copy changes.

## Switch back to an old revision

Find the commit id (or tag or branch) you want to reference from `sno log` , then switch your working copy to it using `sno checkout 1b2e1d63`

## Replace working copy changes

You can replace edits to your working copy using the command `sno reset`. This replaces the changes in your working copy with the last content in *HEAD*.