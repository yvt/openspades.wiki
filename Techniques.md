Here's a list of techniques used in OpenSpades:

* [[Ocean Simulation]] - `r_water`
* [[Soft Sprite]] - `r_softSprite`
* Local Illumination
 * [[Shadow Maps]] - `r_modelShadows` for dynamic models
 * [[Ray-traced Volumetric Light Scattering]] - `r_fogShadow`
* [[Global Illumination]] - `r_radiosity` for extended computations
 * [[Ambient Occlusion]]
 * [[Reflective Shadow Maps]]
* Post Processing
 * [[Screen-Space Motion Blur]] - `r_cameraBlur`
 * [[Fast Approximate Anti-Aliasing]] - `r_fxaa`
 * [[Lens Simulation]] - `r_lens`