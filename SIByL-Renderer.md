SIByL Renderer is an internal rendering module in SIByL Engine.

# Rasterizer Module

# Ray Tracing Module

**Algorithm Implemented**
- Unidirectional path tracing: [Ray Tracing in One Weekend](https://raytracing.github.io/books/RayTracingInOneWeekend.html)
- Bidirectional path tracing: [Chapter 10 - ROBUST MONTE CARLO METHODS FOR LIGHT TRANSPORT SIMULATION](https://graphics.stanford.edu/courses/cs348b-03/papers/veach-chapter10.pdf)
- Multipixel Metroplis light transport: [Multiplexed Metropolis Light Transport - Toshiya Hachisuka](https://cs.uwaterloo.ca/~thachisu/mmlt.pdf)


**Primitive Supported**
- Triangle Mesh: [A Fast and Robust Method for Avoiding Self-Intersection [Chapter6 - Ray Tracing Gems]](https://www.realtimerendering.com/raytracinggems/unofficial_RayTracingGems_v1.4.pdf)
- Sphere: [Precision Improvements for Ray/Sphere Intersection [Chapter7 - Ray Tracing Gems]](https://www.realtimerendering.com/raytracinggems/unofficial_RayTracingGems_v1.4.pdf)


**Materials Supported**
- Lambertian: [Photometria, sive De mensura et gradibus luminus, colorum et umbrae](https://archive.org/details/lambertsphotome00lambgoog)
- Disney Principled BSDF: [Physically Based Shading at Disney](https://media.disneyanimation.com/uploads/production/publication_asset/48/asset/s2012_pbs_disney_brdf_notes_v3.pdf)


**Backend Supported**
- GPU raytracing pipeline (NVIDIA) with glsl codebase and following designs:
  - Callable shader based polymorphism： [Callable Shader - Win32 apps | Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/direct3d12/callable-shader)
  - Resource aliasing based fake variant/union: [Is there a way to use an union in GLSL?](https://stackoverflow.com/questions/39939146/is-there-a-way-to-use-an-union-in-glsl)