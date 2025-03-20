This tool automates the renaming and renumbering involved in creating new overlays for the Sims 2. As the name indicates, it does so by cloning an existing package. It follows the steps of [TheMeasureOfASim’s Overlay Box tutorial](https://themeasureofasim.tumblr.com/post/652535001612795904/overlay-boxes-a-questionable-tutorial).


***


Overlay packages are required by the program to include the following resources:
* a single Collection (COLL) with the group instance 0x4F184AA9.
* a single 3D ID Referencing File (3IDR) with the group instance 0x4F184AA9.

They are also presumed to contain:
* a single Text Lists (STR#) with the overlay name as its first entry.
* one or more Property Sets (GZPS).
* one or more Texture Overlay XMLs (XTOL).
* one or more Binary Indices (BINX).
* multiple 3IDRs, matched with corresponding GPS, XTOL and BINX resources.
* one or more Material Definitions (TXMT)
* one or more Texture Images (TXTR)

It's preferable for TXMTs and TXTRs to contain their Group ID in their resource titles and references. For example, “##0x7f993437!uuface-overlayexample”. The program should be able to update materials' references to textures regardless, but it's not guaranteed.

While valid, references to external TXMTs and TXTRs won’t be updated. The cloned package will keep the original's.

***

![Program Window](https://github.com/RoxaneMorin/CrispsSims2Tools/blob/master/Images/OverlayCloner.png)

**Load Source Package** opens a load file dialog. The selected file is parsed and summarily validated. The package will stay open until another is loaded, or the program is closed.

**Clone Parameters**
* The _Package Name_ is given to the cloned file and used to generate its new Group and Family IDs. It cannot be null nor the same as the original, but can be overwritten upon saving.
* The _Overlay Name_ replaces the first entry in the Text List, the name presumably used by the game. It cannot be null nor the same as the original.
* The two fields of _Internal String Substitution_ represent a substring to _find_ and _replace_ in the package’s various resource entries. They can only contain letters, numbers, underscores (‘_’) and dashes (‘-’). Filling the first box but leaving the other blank will remove the substring without replacing it. Leaving it (or both) empty does nothing.

The [⟳] button resets this information to the source package’s.

**Clone and Save** opens a save file dialog. The cloning process takes place upon saving.

**Output**
* The _Group ID_ is assigned to the cloned package’s resources. For the COLL and first 3IDR, it’s used as the Instance ID instead. GZPSs, XTOLs, TXMTs and TXTRs resources are also retitled in consequence.
* The _Family_ replaces an ID internal to the GZPS and XTOL resources.

The Log box displays how resources were parsed and renamed, as well as any errors.

The final product should be an overlay package ready to use and independent from the original :)