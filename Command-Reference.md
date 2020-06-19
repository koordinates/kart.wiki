## Creating Repositories

A **repository** is a version controlled data store. It exists as a filesystem directory, which contains the versioned data, the current revision, a log of changes, etc. It is highly recommended that you do not manually edit the contents of the repository directory.

### Create a Repository from a GeoPackage

**`sno init --import=GPKG:<geopackage> [<repository>]`**

This command creates a new repository and imports all tables from the supplied GeoPackage. (For more fine grained control, use `sno init` to create an empty repository, and then use `sno import`.)

* `<geopackage>` Path to the GeoPackage to be imported.
* `<table>` Name of the table to be imported. If not specified, all of the tables in the GeoPackage are listed, followed by a prompt for selecting the table to import.
* `<repository>` Path to the directory where the repository will be created. If not specified, defaults to the current directory.

```
sno init   # init empty repository
sno init --import=GPKG:my-data-store.gpkg
sno init --import=GPKG:my-data-store.gpkg ./my-new-repository/
```

### Import into Existing Repository

**`sno import=GPKG:<geopackage> [<table>] [<table>]`**

This command imports one or more tables into the sno repository in the working directory. If no tables are provided at the command line, the command will prompt the user to select one from the GeoPackage. If tables should be imported with a different name, this is done by providing a table specification like so: `<table_to_import>:<new_name_for_table>`

```
sno import GPKG:my-data-store.gpkg
sno import GPKG:my-data-store.gpkg 2019_08_06_median_waterlevel
sno import GPKG:my-data-store.gpkg 2019_08_06_median_waterlevel:waterlevel
sno import GPKG:my-data-store.gpkg table_1 table_2 table_3
```

### Clone Existing Repositories

**`sno clone <repository> [<directory>]`**

Copies a repository into a newly created directory and automatically adds remotes to the source repository.

* `<repository>` The remote repository to clone from.
* `<directory>` The directory for the new repository. Defaults to the last path component of the cloned repository.

## Managing Working Copies

A **working copy** is a snapshot of the data contained in the repository in a specially structured GeoPackage. The working copy of the data is the data you can view & edit in your GIS tool of choice.

### Create a Working Copy

**`sno checkout --working-copy=<geopackage> --layer=<table> [<refish>]`**

Creates a new GeoPackage with repository tracking data and imports the specified table of data.

* `--working-copy=<geopackage>` The path to a new GeoPackage working copy that will be created by `checkout`.
* `--layer=<table>` The name of the table to be checked out into the working copy.
* `refish` By default the latest `master` branch of the data is checked out. `refish` can refer to alternative branches, tags or specific commits to be checked out instead.

### Query the State of a Working Copy

**`sno status`**

Displays the current branch state and lists the number of uncommitted additions, modifications and deletions in the current working copy.

#### Example

```
$ sno status
On branch master

Changes in working copy:
  (use "sno commit" to commit)
  (use "sno reset" to discard changes)

    modified:   4 features
    new:        8 features
    deleted:    11 features
```

### Commit Changes to a Working Copy

**`sno commit -m "<message>"`**

Commits any changes that have been made to the working copy that have not yet been committed.

* `-m <message>` `--message <message>` The text message to associate with this commit.

### Roll Back Changes to a Working Copy

**`sno reset`**

Resets any changes (additions, deletions, modifications) in the working copy to the state of the last commit.

## Branching and Merging

### Create a Branch

**`sno checkout -b <branch>`**

Creates a new branch, and switches the current working copy to the the new branch.

* `-b <branch>` Specifies the name of the new branch.

### Delete a Branch

**`sno branch -d <branch>`**

Deletes the branch.

### Merge a Branch

Merging two branches combines the changes from both branches to produce a new state and history.

**`sno merge <branch>`**

* `<branch>` The branch to merge into the current branch.
