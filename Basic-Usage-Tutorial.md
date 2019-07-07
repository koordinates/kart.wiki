## Tutorial Requirements

* QGIS - A Free and Open Source Geographic Information System. [Download](https://qgis.org/en/site/forusers/download.html)
* Wellington Building Outlines Example Data. [Download ZIP](assets/wellington-building-outlines.gpkg.zip)
* Snowdrop. [Quick Guide](Quick-Guide)

In this tutorial we are working with a data set of Wellington City building outlines, published by Land Information New Zealand. You should be familiar with basic terminal commands and QGIS editing functions.

Create or choose an empty folder for this tutorial and copy the example GeoPackage into your tutorial folder. For example:

```
$ ls
wellington-building-outlines.gpkg
```

## Creating a new Data Repository

Snowdrop makes it possible to store spatial and tabular data in a version controlled data repository.

Decide on a path to your new repository. This path should end in `.snow/`, for example "wellington-buildings.snow". You also need to know the name of the table in our GeoPackage that we want to import into our new repository. In this example, the name of the table is `wellington_building_outlines`.

To create the repository and import the table, use the `import-gpkg` command.

```
$ snow --repo=wellington-buildings.snow import-gpkg wellington-building-outlines.gpkg wellington_building_outlines
Importing wellington-building-outlines.gpkg ...
Writing meta bits...
Found 75409 features in wellington_building_outlines
Query ran in 0.0s
  501 features... @4.6s
  1001 features... @9.6s
  .....snip.....
  74501 features... @716.0s
  75001 features... @727.1s
Added 75409 Features to index in 732.7s
Overall rate: 103 features/s)
Writing tree...
Tree sha: b6293c3bf1fa9965ad78b7352364a7cdb33ee1d4 (in 294s)
Committing...
Commit: 6f9ffbdae9daaf58cc73e396ae4af405918cfbbb (in 0s)
Garbage-collecting...
Enumerating objects: 346585, done.
Counting objects: 100% (346585/346585), done.
Delta compression using up to 4 threads
Compressing objects: 100% (195698/195698), done.
Writing objects: 100% (346585/346585), done.
Building bitmaps: 100% (1/1), done.
Total 346585 (delta 73282), reused 0 (delta 0)
Removing duplicate objects: 100% (256/256), done.
GC completed in 463.8s
```

Once the import is complete, you will have a new repository directory in your tutorial folder:

```
$ ls
wellington-building-outlines.gpkg
wellington-buildings.snow
```

The directory `wellington-buildings.snow` is your new Snowdrop repository. Navigate into the repository folder and check its current status:

```
$ cd wellington-buildings.snow
$ snow status
On branch master

No working copy.
  (use "snow checkout" to create a working copy)
```

## Checking out a new Working Copy

A working copy is a version of your data repository in a form you view and edit. Your working copy is new GeoPackage with additional tracking information.

Decide on a name and location for your working copy GeoPackage. While the working copy can be in any location on your file system, it is a good idea to keep it next to (or even in) the working repository folder. In this tutorial we will checkout the new working copy into our tutorial folder, and we will call it `working-copy.gpkg`.

You also need to specify the table to check out:

```
$ snow checkout --working-copy=../working-copy.gpkg --layer=wellington_building_outlines
Checkout wellington_building_outlines@HEAD to ../working-copy.gpkg as GPKG ...
Commit: 6f9ffbdae9daaf58cc73e396ae4af405918cfbbb Tree: b6293c3bf1fa9965ad78b7352364a7cdb33ee1d4
Creating features...
  1000 features... @0.5s
  2000 features... @0.9s
  .....snip.....
  75000 features... @30.3s
  75409 features... @30.4s
Added 75409 Features to GPKG in 30.4s
Overall rate: 2479 features/s
Created spatial index in 1.0s
```

Remember that the *repository* is the folder path `wellington-buildings.snow/`. This is the location where you should run your `snow` commands to manage your repository, checkouts, branches, etc. The working copy is your tracked data - i.e. the data you can view & modify.

Open QGIS and find the tutorial folder in the file browser. Open `working-copy.gpkg` and add the `wellington-building-outlines` layer. QGIS will display the layer content.

![](assets/basic-tutorial-1.png)

## Making and Committing Changes

A "commit" is another word for saving a change in your data to the repository. One commit can contain any number of changes - modifications, additions and deletions.

In QGIS, select the `wellington_building_outlines` layer and toggle editing on. Select a feature and open the attributes table and change a value. In this example, we select a stadium and modify the `use` from `Unknown` to  `Stadium`.

![](assets/basic-tutorial-2.png)

Once you have edited the feature, save the layer edits and toggle layer editing off.

From your terminal, use `snow status` to see the effect of the edit.

```
$ snow status
On branch master

Changes in working copy:
  (use "snow commit" to commit)
  (use "snow reset" to discard changes)

    modified:   1 feature
```

Snowdrop reports a single modified feature. We can see the detail of the change with `snow diff`.

```
$ snow diff
--- 1bd09115-7217-4aba-958b-422da5325f06
+++ 1bd09115-7217-4aba-958b-422da5325f06
                                       fid = 4381
-                                      use = Unknown
+                                      use = Stadium
```

Once you've checked that the change looks correct, you can commit the change to the repository with `commit`. You need to provide a commit message - a human readable description of the change.

```
$ snow commit -m "Updated stadium usage attribute for the Snowdrop usage tutorial."
Δ wellington_building_outlines/features/1bd0/1bd09115-7217-4aba-958b-422da5325f06/use
Writing tree...
Tree sha: 95c267baab7c8c9f443a339a23bfdc9503d6572a
Committing...
Commit: b13e49b4728fa329515b325c4884da35c71824e3
```

Your change has now been saved in the history of your repository. Running `status` will show the new 'clean' state of your working copy:

```
$ snow status
On branch master

Nothing to commit, working copy clean
```

## Resetting Changes

Snowdrop provides a simple method to undo the changes you've made since your last commit, called `reset`.

Switch back to your QGIS window. Toggle editing back on, select a large number of features and delete them. Toggle editing off in QGIS, saving the QGIS layer edits when prompted.

![](assets/basic-tutorial-3.png)

Now run `snow status` to see the effect of your edit on the working copy data:

```
$ snow status
On branch master

Changes in working copy:
  (use "snow commit" to commit)
  (use "snow reset" to discard changes)

    deleted:    4797 features
```

Rather than save this edit, roll the data back to the previous commit with `snow reset`:

```
$ snow reset
Updating ../working-copy.gpkg ...
```

In QGIS, press `f5` or click the 'refresh' button. The layer will be updated to it's previous state before the features were deleted.

![](assets/basic-tutorial-4.png)
