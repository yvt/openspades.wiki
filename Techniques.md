Here's a list of techniques used in OpenSpades:

* [[Ocean Simulation]] - `r_water`
* [[Soft Sprite]] - `r_softSprite`
* [[Enhanced Blending]]
* Local Illumination
 * [[Shadow Maps]] - `r_modelShadows` for dynamic models
  * Cascaded Shadow Maps - [MSDN](http://tinyurl.com/CSMIsMyLife)
  * [[Sparse Shadow Maps]]
  * Variance Shadow Maps - [Paper](http://www.punkuser.net/vsm/)
 * Ray-traced Volumetric Light - `r_fogShadow`, [Nvidia's white paper](http://developer.download.nvidia.com/SDK/10.5/direct3d/Source/VolumeLight/doc/VolumeLight.pdf)
* [[Global Illumination]] - `r_radiosity`
 * [[Simple Ambient Occlusion]] - this is done even when `r_radiosity` is set to `0`
 * Ray-traced [[Ambient Occlusion]]
 * [[Reflective Shadow Maps]] - [Paper](http://www.vis.uni-stuttgart.de/~dachsbcn/download/rsm.pdf)
* Post Processing
 * [[Screen-Space Motion Blur]] - `r_cameraBlur`
 * [[Fast Approximate Anti-Aliasing]] - `r_fxaa`
 * [[Lens Simulation]] - `r_lens`