## Creating Repositories

A **repository** is a version controlled data store. It exists as a filesystem directory, which contains the versioned data, the current revision, a log of changes, etc. It is highly recommended that you do not manually edit the contents of the repository directory.

### Create a Repository from a GeoPackage

**`snow --repo=<repository> import-gpkg <geopackage> <table>`**

**`snow import-gpkg --list-tables <geopackage>`**

This command creates a new repository and imports a single table from the supplied GeoPackage.

* `--repo=<repository>` Specifies the path for the new repository - a directory suffixed with `.snow`.
* `--list-tables` If provided instead of `--repo`, prints a list of tables in the GeoPackage.
* `<geopackage>` Path to the GeoPackage to be imported.
* `<table>` Name of the table to be imported.

```
snow import-gpkg --list-tables my-data-store.gpkg
snow import-gpkg --repo=./my-new-repository.snow/ my-data-store.gpkg my_table
```

### Clone Existing Repositories

**`snow clone <repository> [<directory>]`**

Copies a repository into a newly created directory and automatically adds remotes to the source repository.

* `<repository>` The remote repository to clone from.
* `<directory>` The directory for the new repository. Defaults to the last path component of the cloned repository, suffixed with `.snow`.

## Managing Working Copies

A **working copy** is a snapshot of the data contained in the repository in a specially structured GeoPackage. The working copy of the data is the data you can view & edit in your GIS tool of choice.

### Create a Working Copy

**`snow checkout --working-copy=<geopackage> --layer=<table> [<refish>]`**

Creates a new GeoPackage with repository tracking data and imports the specified table of data.

* `--working-copy=<geopackage>` The path to a new GeoPackage working copy that will be created by `checkout`.
* `--layer=<table>` The name of the table to be checked out into the working copy.
* `refish` By default the latest `master` branch of the data is checked out. `refish` can refer to alternative branches, tags or specific commits to be checked out instead.

### Query the State of a Working Copy

**`snow status`**

Displays the current branch state and lists the number of uncommitted additions, modifications and deletions in the current working copy.

#### Example

```
$ snow status
On branch master

Changes in working copy:
  (use "snow commit" to commit)
  (use "snow reset" to discard changes)

    modified:   4 features
    new:        8 features
    deleted:    11 features
```

### Commit Changes to a Working Copy

**`snow commit -m "<message>"`**

Commits any changes that have been made to the working copy that have not yet been committed.

* `-m <message>` `--message <message>` The text message to associate with this commit.

### Roll Back Changes to a Working Copy

**`snow reset`**

Resets any changes (additions, deletions, modifications) in the working copy to the state of the last commit.

## Branching and Merging

### Create a Branch

**`snow checkout -b <branch>`**

Creates a new branch, and switches the current working copy to the the new branch.

* `-b <branch>` Specifies the name of the new branch.

### Delete a Branch

**`snow branch -d <branch>`**

Deletes the branch.

### Merge a Branch

Merging two branches combines the changes from both branches to produce a new state and history.

**`snow merge <branch>`**

* `<branch>` The branch to merge into the current branch.
