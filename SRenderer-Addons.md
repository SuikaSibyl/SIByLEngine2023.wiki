# VPL | Virtual Point Light

`VPL Addon` helps with spawning virtual point lights from light sources and visualizing VPLs.

- `VPLSpawnPass`: Generate light paths from all light sources and spawn VPL along every vertex along the paths.
- `VPLVisualizePass`: Visualize spawned VPLs, each VPL will be presented as an oriented hexagon.

> Alexander Keller. 1997. Instant radiosity. In Proceedings of the 24th annual conference on Computer graphics and interactive techniques (SIGGRAPH '97). ACM Press/Addison-Wesley Publishing Co., USA, 49–56. https://doi.org/10.1145/258734.258769

<p align="center">
  <img src="https://imagehost-suikasibyl-us.oss-us-west-1.aliyuncs.com/img/vpl.png" width="540">
  <br />
  <em>Visualization of VPLs in a direct illumination (1-bounce) case.</em>
</p>

> Alexander Keller. 1997. Instant radiosity. In Proceedings of the 24th annual conference on Computer graphics and interactive techniques (SIGGRAPH '97). ACM Press/Addison-Wesley Publishing Co., USA, 49–56. https://doi.org/10.1145/258734.258769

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


# RestirGI | ReSTIR GI

