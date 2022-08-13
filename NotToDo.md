
* Adding too many library dependencies
  * No more external shared library dependency, except when there's a strong need
  * Additional rarely-used library ends up as larger Windows distribution file, most part of which are never used, and longer start-up time
* Support for more image formats
* Emphasizing features and customizability over quality and aesthetics
* No polygonal models

## Gameplay (things that could be considered cheating)

* Showing others' (especially those of the opponents) weapons in the scoreboard
* Reducing weapon spreads (As of the version 0.1.1 OpenSpades' spread/recoil pattern is mostly identical to that of that of the original client.)
* Rendering cartoon-like outlines around objects

## Protocol Restrictions (.75/.76β Compatible Mode)

* Showing your teammate's health or block count (The piqueserver/pyspades servers don't send them.)

## Technical Restrictions

* Physically-based translucent voxels
  * Requires costly order independent transparency or volumetric rendering
  * Alternatives: (a) sprites (b) `ModelRenderParams::ghost`
  * That being said...
    * Possibly could use http://www.iquilezles.org/www/articles/volumesort/volumesort.htm , as the voxels are aligned to a grid, and ordered in a grid.
    * Or any cheap OIT
* Non-cubic voxels (Unsupported by KV6, VXL nor VOXLAP)

## Other Restrictions

* Adding an anti-cheat system like VAC or PunkBuster (Commercial solutions cost too much for a nonprofit project, and it's very likely that they're unusable in open-source projects.)
