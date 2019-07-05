## Tutorial Requirements

* QGIS - A Free and Open Source Geographic Information System. [Download](https://qgis.org/en/site/forusers/download.html)
* Wellington Building Outlines Example Data - `wellington-building-outlines.gpkg` [Download ZIP](assets/wellington-building-outlines.gpkg.zip)
* Snowdrop - see [Snowdrop Quick Guide](Quick-Guide)

In this tutorial we are working with a data set of Wellington City building outlines, published by Land Information New Zealand. You should be comfortable with basic terminal commands.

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
snow checkout --working-copy=../working-copy.gpkg --layer=wellington_building_outlines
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