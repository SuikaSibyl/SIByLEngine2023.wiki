Welcome to the SIByLEngine2023 wiki!

# Implementation List

## Primitive
  - Accurate Intersection
    - ```Triangle Intersection Offset```: [A Fast and Robust Method for Avoiding Self-Intersection [Chapter6 - Ray Tracing Gems]](https://www.realtimerendering.com/raytracinggems/unofficial_RayTracingGems_v1.4.pdf)
    - ```Sphere Intersection Query```: [Precision Improvements for Ray/Sphere Intersection [Chapter7 - Ray Tracing Gems]](https://www.realtimerendering.com/raytracinggems/unofficial_RayTracingGems_v1.4.pdf)
  - Effect Sampling
    - ```Spherical Rectangle Sampling```: 

## Material
- Lambertian: [Photometria, sive De mensura et gradibus luminus, colorum et umbrae](https://archive.org/details/lambertsphotome00lambgoog)
- RoughPlastic:
- RoughDielectric: 
- Disney Principled BSDF: [Physically Based Shading at Disney](https://media.disneyanimation.com/uploads/production/publication_asset/48/asset/s2012_pbs_disney_brdf_notes_v3.pdf)


## Light Transport
 - Path Tracing with different formulation
    - ```Unidirectional Path Tracing```
    - ```Bidirectional Path Tracing``` [Chapter 10 - ROBUST MONTE CARLO METHODS FOR LIGHT TRANSPORT SIMULATION](https://graphics.stanford.edu/courses/cs348b-03/papers/veach-chapter10.pdf)
    - ```Multiplexed Metropolis Light Transport```
 - Importance sampling for efficient light transport
    - ```Screen-Space Path Guiding```
    - ```Neural Importance Sampling```
    - ```ReSTIR GI (Global Illumination)```

## Many Lights
  - ```Real-time Stochastic Lightcuts```
  - ```Stochastic Substitute Tree```
  - ```ReSTIR DI (Direct Lighting)```

## Denoiser
  - Realtime Local Frequency Analysis Based Approaches [[summary](https://suikasibyl.github.io/CSE274-RealtimeDenoiser-WebPage/)] (*legacy*)
    - ```AAF Softshadow```: [Axis-Aligned Filtering for Interactive Sampled Soft Shadows](http://graphics.berkeley.edu/papers/UdayMehta-AAF-2012-12/)
    - ```AAF Global Illumination```: [Axis-Aligned Filtering for Interactive Physically-Based Diffuse Indirect Lighting](https://cseweb.ucsd.edu/~ravir/filtering_GI_final.pdf)
    - ```MAAF Combined Effects```: [Multiple Axis-Aligned Filters for Rendering of Combined
Distribution Effects](https://cseweb.ucsd.edu/~ravir/paper_maaf.pdf)
 - Spatial-Temporal Reuse Based Approaches With Moment Estimation
    - ```SVGF Denoiser```: [Spatiotemporal Variance-Guided Filtering: Real-Time Reconstruction for Path-Traced Global Illumination](https://research.nvidia.com/publication/2017-07_Spatiotemporal-Variance-Guided-Filtering%3A)
    - ```A-SVGF Denoiser```: [Gradient Estimation for Real-Time Adaptive Temporal Filtering](https://cg.ivd.kit.edu/atf.php)

## Global Illumination
  - Biased Tricks
    - DDGI
    - VXGI
  - Unbiased Methods

## Utility
  - Sorting Algorithms
    - ```Parallel Bitonic Sort```
    - ```A Faster Parallel Radix Sort```: [A Faster Radix Sort Implementation](https://developer.download.nvidia.com/video/gputechconf/gtc/2020/presentations/s21572-a-faster-radix-sort-implementation.pdf)
  - Screen Space Utils and Effects
    - ```G-Buffer```: [Comprehensible rendering of 3-D shapes](https://dl.acm.org/doi/pdf/10.1145/97880.97901)
    - ```V-Buffer```: [The Visibility Buffer: A Cache-Friendly Approach to Deferred Shading](https://jcgt.org/published/0002/02/04/paper.pdf)
    - ```gSLICr Superpixel Segmentation```: [gSLICr: SLIC superpixels at over 250Hz](https://www.robots.ox.ac.uk/~victor/gslicr/)