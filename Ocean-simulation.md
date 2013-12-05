When the option called Shader Effects is set to at least high or `r_water` is set to `1`, ocean simulation is enabled. This simulation is made of two phases:

 * Heightmap Calculation
 * Rendering

Heightmap Calculation
---------------------

This phase computes the height of each point of the ocean. To compute this, we have to solve the wave equation. This is done by synthesising all possible standing waves by using 2D Fourier transform.

We didn't choose Euler method to solve the wave equation because of the following reasons:

 * This method is progressive and computation error is accumulated, resulting in
   * Unconserved kinematic energy.
   * Divergence.
 * This method is apt to cause high-frequency noise.
 * Mathematical instability.

Rendering
---------

We simulates following properties of the ocean water:

 * Color (something like fog in an atmosphere)
 * Fresnel Reflection
 * Refraction

Currently only the sky color is considered in simulating reflection. In this case simulating reflection isn't a big deal.

Refraction is approximated (not physically accurate at all). It only shifts rendered pixels of objects in the water.

TODO: write detail

Water 2
-------

You can enables _Water Renderer 2_ by setting `r_water` to `2`. In this mode reflection is simulated using a popular approximate method.