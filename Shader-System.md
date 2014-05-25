# Shader System

## Overview

Psybrus's shader system currently compiles D3D11 HLSL shaders, and uses HLSLCrossCompiler to convert them into GLSL. This allows us to have a reasonably uniform system that supports multiple APIs with little difficulty.

We're planning to implement other language support, including taking GLSL as source for shaders, but may not implement cross compilation for all shader backends.

Each shader that is fed into the system will end up being preprocessed into many different versions of the shader for supporting different render pipelines (forward, deferred, etc), different geometry types (static, skinned, etc), and various other possible permutations. This approach eliminates the need for branching within shaders and produces compact shaders without the need for writing many different versions.

## Shader Resource

An example shader resource looks like this:
```
{
    // Resource type.
    "type"    : "ScnShader",

    // Resource name
    "name"    : "default",

    // Raw shader to load and process.
    "shader"  : "Content/Engine/default.hlsl",

    // Code types we should process the raw shader as.
    "codetypes"	: [
        "D3D11_4_0_level_9_3",
        "D3D11_4_0",
        "D3D11_4_1",
        "D3D11_5_0"
    ],

    // Functions within the raw shader for different shader types.
    "entries"		: {
        "vertex" :  "vertexMain",
        "pixel" :   "pixelMain"
    }
}
```

The "codetypes" property defines what code types to process the shader as. This is useful for supporting a range of hardware. The raw shader can be programmed in such a way using preprocessor defines as documented later that they can take advantage of different shader model levels.

## Permutations

From each shader specified, currently the importer will preprocess the input shader to support a variety of different possible permutations. The different permutations are currently split into groups as follows:

* Pipeline
    * Forward Rendering (PERM_RENDER_FORWARD)
    * Deferred Rendering (PERM_RENDER_DEFERRED)
    * Forward Plus Rendering (PERM_RENDER_FORWARD_PLUS)
    * Post Process Rendering (PERM_RENDER_POST_PROCESS)

* Mesh Type
    * Static 2D (PERM_MESH_STATIC_2D)
    * Static 3D (PERM_MESH_STATIC_3D)
    * Skinned 3D (PERM_MESH_SKINNED_3D)
    * Particle 3D (PERM_MESH_PARTICLE_3D)
    * Instanced 3D (PERM_MESH_INSTANCED_3D)

* Lighting Type
    * None (PERM_LIGHTING_NONE)
    * Diffuse (PERM_LIGHTING_DIFFUSE)

This is done through a combination of macros that are passed into the shader compiler to toggle different behaviours at build time. Any shader that matches a previously generated one will simply reference the original, saving memory usage and load times.