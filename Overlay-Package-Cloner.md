This tool automates the renaming and renumbering involved in creating new overlays for the Sims 2. As the name indicates, it does so by cloning an existing package. It follows the steps of [TheMeasureOfASim’s Overlay Box tutorial](https://themeasureofasim.tumblr.com/post/652535001612795904/overlay-boxes-a-questionable-tutorial).


***


Overlay packages are required by the program to contain the following resources:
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

(While valid, references to external TXMTs and TXTRs won’t be updated by the program.)


It's preferable for TXMTs and TXTRs to contain their Group ID in their resource titles and references. For example, “##0x7f993437!uuface-overlayexample”. The program should be able to update materials' references to textures regardless, but it's not guaranteed.



***

