# VPL | Virtual Point Light

`VPL Addon` helps with spawning virtual point lights from light sources and visualizing VPLs.

- `VPLSpawnPass`: Generate light paths from all light sources and spawn VPL along every vertex along the paths.
- `VPLVisualizePass`: Visualize spawned VPLs, each VPL will be presented as an oriented hexagon.

> Alexander Keller. 1997. Instant radiosity. In Proceedings of the 24th annual conference on Computer graphics and interactive techniques (SIGGRAPH '97). ACM Press/Addison-Wesley Publishing Co., USA, 49–56. https://doi.org/10.1145/258734.258769

<p align="center">
  <img src="https://imagehost-suikasibyl-us.oss-us-west-1.aliyuncs.com/img/vplvis.png" width="640">
  <br />
  <em>Visualization of VPLs in a direct illumination (1-bounce) case.</em>
</p>

# SLC | Stochastic Lightcuts

`SLC Addon` implements a real-time version of the stochastic lightcuts technique. The implementation is adapted from [Daqi's source code](https://github.com/DQLin/RealTimeStochasticLightcuts).

- `MortonCodePass`: Compute the Morton code of each VPL only based on position.
- `GenLevel0Pass`: Generate the leaves level of the light tree.
- `GenLevelInternalPass`: Generate the internal levels of the light tree.
- `SLCBuildGraph`: Build the SLC light tree, a combination of previous passes.
- `SLCVisualizePass`: Visualize SLC tree build.
- `SLCGIPass`: Add global illumination using stochastic lightcuts of VPLs.
- `SLCBuildGraph`: Build the SLC light tree, a combination of previous passes.

**Dependency**: `VPL Addon`

> Daqi Lin and Cem Yuksel. 2020. Real-Time Stochastic Lightcuts. Proc. ACM Comput. Graph. Interact. Tech. 3, 1, Article 5 (Apr 2020), 18 pages. https://doi.org/10.1145/3384543
>
> Cem Yuksel. 2022. Stochastic lightcuts. In Proceedings of the Conference on High-Performance Graphics (HPG '19). Eurographics Association, Goslar, DEU, 27–32. https://doi.org/10.2312/hpg.20191192

<p align="center">
  <img src="https://imagehost-suikasibyl-us.oss-us-west-1.aliyuncs.com/img/SLC.png" width="680">
  <br />
  <em>Real-time stochastic lightcuts with visualization of virtual lights and light tree hierarchy.</em>
</p>


# RestirGI | ReSTIR Global Illumination


# A-SVGF| Adaptive Spatiotemporal Variance-Guided Filtering

`ASVGF Addon` implements both SVGF and A-SVGF denoiser for path tracing.

SVGF (Spatiotemporal Variance-Guided Filtering) is a path-tracing denoiser based on Edge-Avoiding À-Trous Wavelet filtering. Two main components are:
1. Spatial reuse: by using an edge-avoiding filter with moment-guided filter size, it could preserve relative-high frequency details.
2. Temporal reuse: by using the exponential moving average to accumulate multiple frame noisy results.

A-SVGF is the follow-up work that tries to adaptively determine the parameter of the exponential moving average process, to trade off noise for lower temporal lag.

The A-SVGF-specific passes. These can be dropped the an adaptive exponential moving average is not required.
- `Prelude Pass`: Prelude pass provides temporal hold resources for RDG.
- `Gradient Reprojection Pass`: Injecting some pixels from the previous frame for light change detection.
- `Gradient Image Pass`: Create the temporal gradient for guiding temporal accumulation.
- `Gradient Atrous Pass`: Filter the temporal gradient by simple À-Trous filter.

The SVGF core passes (also shared by A-SVGF of course):
- `Temporal Pass`: The temporal accumulation of color and moments.
- `Atrous Pass`: The spatial filtering of the color and moments.

**Dependency**: `VBuffer Addon`, `GBuffer Addon` *(for effectively inject correlated path for light change estimation, both VBuffer and GBuffer are need)*

> Christoph Schied, Anton Kaplanyan, Chris Wyman, Anjul Patney, Chakravarty R. Alla Chaitanya, John Burgess, Shiqiu Liu, Carsten Dachsbacher, Aaron Lefohn, and Marco Salvi. 2017. Spatiotemporal variance-guided filtering: real-time reconstruction for path-traced global illumination. In Proceedings of High Performance Graphics (HPG '17). Association for Computing Machinery, New York, NY, USA, Article 2, 1–12. https://doi.org/10.1145/3105762.3105770
>
> Christoph Schied, Christoph Peters, and Carsten Dachsbacher. 2018. Gradient Estimation for Real-time Adaptive Temporal Filtering. Proc. ACM Comput. Graph. Interact. Tech. 1, 2, Article 24 (August 2018), 16 pages. https://doi.org/10.1145/3233301


<p align="center">
  <img src="https://imagehost-suikasibyl-us.oss-us-west-1.aliyuncs.com/img/asvgf-result.png" width="780">
  <br />
  <em>Comparison of 1 spp path tracing result, w and w/o A-SVGF postprocessing, and the ground truth.</em>
</p>