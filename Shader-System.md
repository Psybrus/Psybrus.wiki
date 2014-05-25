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

## Utility Library
In "Psybrus/Dist/Content/Engine" is the Psybrus library for shaders. This includes all the "Psybrus*.hlsl" files. They handle all the basic mesh types we support, and lighting models allowed. Look at the source for full details on implementation.

Brief example here of one of the methods that can be used to handle the different mesh types easily is `PSY_MAKE_WORLD_SPACE_VERTEX( _output, _vertex, _properties )`. This takes a variable you wish to be an output vertex, and uses the shader permutation, `_vertex`, and `_properties` to transform it into world space for the given mesh type permutation. Example of usage:

```
VS_OUTPUT vertexMain( VS_INPUT i )
{
    VS_OUTPUT o = (VS_OUTPUT)0;
    float4 WorldPosition;
    PSY_MAKE_WORLD_SPACE_VERTEX( WorldPosition, i.Position_, i );
    o.Position_ = mul( uClipTransform, WorldPosition );
    return o;
}
```

## Preprocessor

To enable different behaviours for various code types and backends, a bunch of preprocessor macros are passed to the shader upon compilation. Code type macros basically indicate HLSL or GLSL versions. Backend macros indicate what they are intended to target post-conversion (D3D11, GLSL, GLSL ES, etc). The macros passed into the shaders for these are:
```
PSY_CODE_TYPE
PSY_BACKEND_TYPE
```

The value of `PSY_CODE_TYPE` will match the following accordingly:
```
PSY_CODE_TYPE_GLSL_150
PSY_CODE_TYPE_GLSL_330
PSY_CODE_TYPE_GLSL_400
PSY_CODE_TYPE_GLSL_410
PSY_CODE_TYPE_GLSL_420
PSY_CODE_TYPE_GLSL_430
PSY_CODE_TYPE_GLSL_440
PSY_CODE_TYPE_GLSL_ES_100
PSY_CODE_TYPE_GLSL_ES_300
PSY_CODE_TYPE_GLSL_ES_310
PSY_CODE_TYPE_D3D11_4_0_LEVEL_9_3
PSY_CODE_TYPE_D3D11_4_0
PSY_CODE_TYPE_D3D11_4_1
PSY_CODE_TYPE_D3D11_5_0
PSY_CODE_TYPE_D3D11_5_1
```

The value of `PSY_BACKEND_TYPE` will match the following accordingly:
```
PSY_BACKEND_TYPE_GLSL
PSY_BACKEND_TYPE_GLSL_ES
PSY_BACKEND_TYPE_D3D11
PSY_BACKEND_TYPE_D3D12
PSY_BACKEND_TYPE_MANTLE
```