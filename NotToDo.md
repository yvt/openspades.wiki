
* Adding too many library dependencies
  * No more external shared library dependency, except when there's a strong need
  * Additional rarely-used library ends up as larger Windows distribution file, most part of which are never used, and longer start-up time
* Support for more image formats
* Emphasizing features and customizability over quality and design.
* No polygon model

Gameplay (things that could be considered cheating)
--------------------------------------------------

* Showing others' (especially the other team members') weapons in the scoreboard
* Reducing weapon spreads (As of the version 0.1.1 OpenSpades' spread/recoil pattern is mostly identical to that of that of the original client.)
* Rendering cartoon-like outlines around objects.

Protocol Restrictions (.75/.76β Compatible Mode)
---------------------

* Showing friendlies' health / block count
  * Server doesn't send one


Technical Restrictions
----------------------

* Physically-based translucent voxels
  * Requires costly order independent transparency or volumetric rendering
  * Alternatives: (a) sprites (b) `ModelRenderParams::ghost`
  * That being said...
    * Possibly could use http://www.iquilezles.org/www/articles/volumesort/volumesort.htm , as the voxels are aligned to a grid, and ordered in a grid.
    * Or any cheap OIT
* Non-cubic voxel
  * Not supported by KV6, VXL nor VOXLAP

Other Restrictions
------------------

* Adding an anti-cheat system like VAC or PunkBuster
  * Commercial solutions cost too much for a nonprofit project.
  * They're inapplicable to open-source projects.
