Decision
-----------

* Too many library dependencies
  * No more external shared library dependency, except when there's a strong need
  * Additional rarely-used library ends up as larger Windows distribution file, most part of which are never used, and longer start-up time
* Support for more image formats
* Emphasizing features and customizability over quality and design.
* No polygon model

Protocol Restriction (.75/.76β Compatible Mode)
--------------------

* Show friendlies health / block count
  * Server doesn't send one


Technology Restriction
----------------------

* Translucent voxel
  * requires costly order independent transparency or volumetric rendering
  * use sprite instead
  * Possibly could use http://www.iquilezles.org/www/articles/volumesort/volumesort.htm , as the voxels are aligned to a grid, and ordered in a grid.
* Non-cubic voxel
  * Not supported by KV6, VXL nor VOXLAP
