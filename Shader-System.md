# Shader System

## Overview

Psybrus's shader system currently compiles D3D11 HLSL shaders, and uses HLSLCrossCompiler to convert them into GLSL. This allows us to have a reasonably uniform system that supports multiple APIs with little difficulty.

We're planning to implement other language support, including taking GLSL as source for shaders, but may not implement cross compilation for all shader backends.

## Shader Resource

An example shader resource looks like this:
```
		{
			"type"			: "ScnShader",
			"name"			: "default",
			"shader"		: "Content/Engine/default.hlsl",

			"codetypes"	: [
				"D3D11_4_0_level_9_3",
				"D3D11_4_0",
				"D3D11_4_1",
				"D3D11_5_0"
			],

			"entries"		: {
				"vertex" : 		"vertexMain",
				"pixel" :		"pixelMain"
			}
		},
