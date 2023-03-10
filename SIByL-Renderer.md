SIByL Renderer is an internal rendering module in SIByL Engine.

# Rasterizer Module

# Ray Tracing Module

**Primitive Supported**
- Triangle Mesh: [A Fast and Robust Method for Avoiding Self-Intersection [Chapter6 - Ray Tracing Gems]](https://www.realtimerendering.com/raytracinggems/unofficial_RayTracingGems_v1.4.pdf)
- Sphere: [Precision Improvements for Ray/Sphere Intersection [Chapter7 - Ray Tracing Gems]](https://www.realtimerendering.com/raytracinggems/unofficial_RayTracingGems_v1.4.pdf)


**Materials Supported**
- Lambertian: [Photometria, sive De mensura et gradibus luminus, colorum et umbrae](https://archive.org/details/lambertsphotome00lambgoog)
- Disney Principled BSDF: [Physically Based Shading at Disney](https://media.disneyanimation.com/uploads/production/publication_asset/48/asset/s2012_pbs_disney_brdf_notes_v3.pdf)


**Backend Supported**
- GPU raytracing pipeline (NVIDIA)
  - Callable shader based polymorphism： [Callable Shader - Win32 apps | Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/direct3d12/callable-shader)