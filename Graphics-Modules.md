# Vulkan Backend


# Shader Module Loading

In principle, ``SIByL::GFX`` supports loading any [SPIR-V](https://www.khronos.org/spir/) binary shader codes. Two shading language has been used in the SRenderer system: [SLANG](https://github.com/shader-slang/slang) and [GLSL](https://www.khronos.org/opengl/wiki/OpenGL_Shading_Language). As SLANG has compatibility with [HLSL](https://learn.microsoft.com/en-us/windows/win32/direct3dhlsl/dx-graphics-hlsl), any HLSL codes can also be loaded through SLANG interface.

In practice, these two shading languages have their pros and cons:
* ``GLSL`` has a seamless relationship with Vulkan and SPIR-V, though there are some notable areas of concern. Firstly, the inability to pass resources as function parameters poses a significant limitation. Additionally, the lack of a robust VSCode plugin for efficient syntax highlighting and support is a noticeable drawback.
* ``SLANG`` offers a pleasing development experience; however, both HLSL and SLANG have restrictions on the range of primitives they support. This issue becomes particularly evident when attempting to leverage newer capabilities such as atomic float operations, multi-indirect draw, and warp-level primitives. Unfortunately, there is a complete absence of support for these advanced features.

Therefore, ``SIByL::GFX`` simply supports both. It is the user's choice to decide which one to use.

Reflection is well supported (maybe). Any SPIR-V binary codes will automatically be reflected by [SPIRV-CROSS](https://github.com/KhronosGroup/SPIRV-Cross) and create their own pipeline and descriptor set layouts without any manual work. Additionally, SLANG codes will have an extra mapping from resource names to the binding location, provided by the [SLANG compiler](https://github.com/shader-slang/slang)). Notice that this information is actually lost in the SPIR-V code.

Loading a shader could be simple, this is an example of loading a compute shader from a precompiled spv code

```
  auto comp = GFX::GFXManager::get()->registerShaderModuleResource(
      "../Engine/Shaders/SRenderer/some-compute.spv",
      {nullptr, RHI::ShaderStages::COMPUTE});
```

Or load a compute shader from a slang source with defined macros.
```
  std::vector<std::pair<char const*, char const*>> macros;
  macros.emplace_back(std::make_pair("SOME_MACRO", "1"));

  auto [comp] = GFX::ShaderLoader_SLANG::load(
      "../Engine/Shaders/SRenderer/some-compute.slang",
      std::array<std::pair<std::string, RHI::ShaderStages>, 1>{
          std::make_pair("ComputeMain", RHI::ShaderStages::COMPUTE),
      },
      macros);
```

In SIByL, Render Dependency Graph is the principal choice for associating pipelines, so the creation of pipelines and resource updating are wrapped in RDG level, so please refer to [this page](https://github.com/SuikaSibyl/SIByLEngine2023/wiki/Render-Dependency-Graph) for more details. But it is still possible to directly use shader modules without RDG, as ``RHI::ShaderModule`` is essentially just a Vulkan shader module resource, and ``GFX::ShaderModule`` is just a pair of ``RHI::ShaderModule`` and its reflection information.