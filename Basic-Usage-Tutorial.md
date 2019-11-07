## Tutorial Requirements

* QGIS - A Free and Open Source Geographic Information System. [Download](https://qgis.org/en/site/forusers/download.html)
* Wellington Building Outlines Example Data. [Download ZIP](assets/wellington-building-outlines.gpkg.zip)
* Sno. [Quick Guide](Quick-Guide)

In this tutorial we are working with a data set of Wellington City building outlines, published by Land Information New Zealand. You should be familiar with basic terminal commands and QGIS editing functions.

Create or choose an empty folder for this tutorial and copy the example GeoPackage into your tutorial folder. For example:

```console
$ ls
wellington-building-outlines.gpkg
```

## Creating a new Repository & importing data

Sno makes it possible to store spatial and tabular data in a version controlled data repository.

Decide on a path to your new repository. To create the repository and import the table, use the `init` command. When prompted, enter `wellington_building_outlines` as the table to import.

```console
$ mkdir buildings-project
$ cd buildings-project
$ sno init --import=GPKG:../wellington-building-outlines.gpkg
GeoPackage tables in 'wellington-building-outlines.gpkg':
wellington_building_outlines  -  NZ Building Outlines
Please select a table to import: wellington_building_outlines
Importing GeoPackage: ../wellington-building-outlines.gpkg:wellington_building_outlines to wellington_building_outlines/ ...
Writing meta bits...
Found 75,409 features in wellington_building_outlines
Query ran in 0.0s
  501 features... @0.5s
  1,001 features... @1.1s
  ...
  75,001 features... @148.5s
Added 75,409 Features to index in 149.2s
Overall rate: 505 features/s)
Writing tree...
Tree sha: e0af35b3e5b4d8c5d5921c805c309954c77b77b6 (in 111s)
Committing...
Commit: abf19b12bfb298e0c96c26068cf785d511d97173 (in 0s)
Garbage-collecting...
...
GC completed in 171.1s
Checkout wellington_building_outlines to /Users/me/code/sno/tutorial/buildings-project/buildings-project.gpkg as GPKG ...
Commit: abf19b12bfb298e0c96c26068cf785d511d97173
```

Once the import is complete, you will have an initialised repository with your data imported. Check its current status:

```console
$ sno status
On branch master

Nothing to commit, working copy clean
```

## Working Copy

A working copy is a version of your data repository in a form you view and edit. Your working copy is a new GeoPackage with additional tracking information.

Normally your working copy is named the same as your project folder and is located inside your project folder.

In our example, in the `buildings-project/` folder the working copy is named `building-projects.gpkg`.

Remember that the *repository* is the folder path `buildings-project/`. This is the location where you should run your `sno` commands to manage your repository, checkouts, branches, etc. The working copy is your tracked data - i.e. the data you can view & modify.

Open QGIS and find the tutorial folder in the file browser. Open `buildings-project.gpkg` and add the `wellington-building-outlines` layer to your map. QGIS will display the layer content.

![](assets/basic-tutorial-1.png)

## Making and Committing Changes

A "commit" is another word for saving a change in your data to the repository. One commit can contain any number of changes - modifications, additions and deletions.

In QGIS, select the `wellington_building_outlines` layer and toggle editing on. Select a feature and open the attributes table and change a value. In this example, we select a stadium and modify the `use` from `Unknown` to  `Stadium`.

![](assets/basic-tutorial-2.png)

Once you have edited the feature, save the layer edits and toggle layer editing off.

From your terminal, use `sno status` to see the effect of the edit.

```console
$ sno status
On branch master

Changes in working copy:
  (use "sno commit" to commit)
  (use "sno reset" to discard changes)

  wellington_building_outlines/
    modified:  1 feature
```

Snowdrop reports a single modified feature. We can see the detail of the change with `sno diff`.

```console
$ sno diff
--- wellington_building_outlines:fid=4381
+++ wellington_building_outlines:fid=4381
-                                      use = Unknown
+                                      use = Stadium
```

Once you've checked that the change looks correct, you can commit the change to the repository with `commit`. You need to provide a commit message - a human readable description of the change.

```console
$ sno commit -m "Updated stadium usage attribute for the Sno usage tutorial."
Writing tree...
Tree sha: 5fff954b289a135f863baece99bb2c65d3f5647c
Committing...
Commit: ca32093c00ffa3b4ecfa5d3635306168634559ed
```

Your change has now been saved in the history of your repository. Running `status` will show the new 'clean' state of your working copy:

```console
$ sno status
On branch master

Nothing to commit, working copy clean
```

## Resetting Changes

Sno provides a simple method to undo the changes you've made since your last commit, called `reset`.

Switch back to your QGIS window. Toggle editing back on, select a large number of features and delete them. Toggle editing off in QGIS, saving the QGIS layer edits when prompted.

![](assets/basic-tutorial-3.png)

Now run `sno status` to see the effect of your edit on the working copy data:

```console
$ sno status
On branch master

Changes in working copy:
  (use "sno commit" to commit)
  (use "sno reset" to discard changes)

  wellington_building_outlines/
    deleted:   199 features
```

Rather than save this edit, roll the data back to the previous commit with `snow reset`:

```console
$ sno reset
Updating buildings-project.gpkg ...
```

In QGIS, press `f5` or click the 'refresh' button. The layer will be updated to it's previous state before the features were deleted.

![](assets/basic-tutorial-4.png)
