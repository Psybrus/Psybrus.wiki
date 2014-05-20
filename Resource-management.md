OUT OF DATE NEED TO UPDATE

# Resource Management

## Overview

CsCore is the core interface to the resource system, it provides the means for requesting a resource to be loaded from data `CsCore::pImpl()->requestResource`, creating resources in code `CsCore::pImpl()->createResource`, finding existing resources `CsCore::pImpl()->findResource`, and also importing from raw JSON resource scripts (server builds only) `CsCore::pImpl()->importResource`.

The main interface methods in CsCore are templated, as they require the `CsResourceRef<>` wrapper to be used for reference counting of assets. This is only required when getting a resource from CsCore, and storing in objects in the game. It's safe to pass round raw pointers (`CsResourceRef<>` implicitly casts to a pointer), and is recommended to reduce the overhead of reference counting if not required.

The basic workflow is to create a JSON script to define a resource, and place this inside the "Dist/GameContent" folder. By running the ContentServer project with the working directory as "Dist", it will automatically scan for new content periodically, and reimport assets when they change (dependencies are also checked). This will pack them into the "Dist/PackedContent" folder (must exist, TODO automatically create folder, as well as "Dist/IntermediateContent") in a binary format ready for the game to load in and use.

## Loading/Unloading

When you wish to load a resource, you should be using `CsCore::pImpl()->requestResource` (See CsCore.h) to request a resource be loaded. This will either queue the load of a resource, or return an already existing instance of the resource. Due to the use of handles, the resource will be automatically unloaded when the last reference is lost. You don't have to do anything special for this, CsResourceRef<> will handle it, and every resource type has a `typedef CsResourceRef<Whatever> WhateverRef;` in it's header to handle this. It is recommended that custom resources also do this too to maintain consistency.

Because the resource handling is reference counted, you need to ensure that you don't hold unnecessary references, or have circular references - a small price to pay for consistent performance. A system for detecting where held references are is planned for debugging purposes for future implementations. There are better, but reference counting was chosen because there is no need to perform a global check on references - which can be a large performance hit if there are a large number of small resources loaded.

## CsResource

This is the base class for all resources. It contains a lot of voodoo and black magic to implement it's own RTTI mechanisms. This can be seen in CsResource.h. I won't go into detail right now, but the implementation of any CsResource based class can be looked at in any "Scn*.h/cpp" file.

## CsResourceRef

The class that was concocted to wrap up reference counting of CsResource objects. It's not required that you know it's ins and outs, but it should probably be explained. It takes 2 template parameters: "Type", and "IsWeakRef". "Type" is required for the most part, and will force type checking on casting and assignment. "IsWeakRef" is not required to be used, as normal users can simply cast to a pointer, and that is all it is intended to wrap up for internal engine use. When implemented, this can allow for advanced debugging of "who references what?".

## JSON Resource scripts

Instead of going into detail, examples for each resource supported will be listed. They should be saved as "name.type", as show in the parenthesis. Examples are straight from the Ludum Dare 22 game that used this engine. Reason for low amount of documentation here is that this will be hidden behind a GUI at some point soon.

### Shader (default2d.ScnShader)

	{
		"ScnShader" : {
			// Name of resource.
			"name"		: "default2d",
	
			// List of raw shaders to use.
			"shaders"	: {
				"vertex" 	: "EngineContent/ShaderSource/diffuse.glslv",
				"fragment" 	: "EngineContent/ShaderSource/diffuse.glslf"
			}
		}
	}
	
### Texture (default.ScnTexture)

	{ 
		"ScnTexture" : {
			// Name of resource.
			"name"		: "default",
	
			// Source texture file.
			"source"	: "EngineContent/TextureSource/default.png"
		}
	}
	
### Texture Atlas (bunny.ScnTextureAtlas)

	{ 
		"ScnTextureAtlas" : {
			// Name of resource.
			"name"		: "bunny",
	
			// List of textures to atlas into 1.
			"source"	: [
				"GameContent/Source/rabbit_foot_front_0.png",
				"GameContent/Source/rabbit_body.png",
				"GameContent/Source/rabbit_ears.png",
				"GameContent/Source/rabbit_head.png",
				"GameContent/Source/rabbit_nose.png",
					"GameContent/Source/rabbit_eyes.png",
				"GameContent/Source/rabbit_foot_front_1.png",
				"GameContent/Source/rabbit_foot_rear_0.png",
				"GameContent/Source/rabbit_tail.png"
			],
			
			// Should we convert this into a distance field? (OPTIONAL)
			"distancefield" : false
	
			// How many pixels to spread distance field out to. (OPTIONAL)
			"spread" : 0
	
			// Should we generate alpha for distance field calculation from intensity? (OPTIONAL)
			"alphafromintensity" : false
		}
	}

### Material (default.ScnMaterial)

	{ 
		"ScnMaterial" : {
			// Name of resource.
			"name"		: "default",
	
			// Shader resource.
			"shader"	: "default.ScnShader",
	
			// Texture resources.
			"textures"	: {
				"aDiffuseTex"			: "default.ScnTexture"
			},
	
			// State.
			"state"		: {
				"depth_write_enable" 		: 0,
				"depth_test_enable" 		: 1,
				"depth_test_compare" 		: "lessequal",
				"depth_bias" 			: 0,
				"alpha_test_enable" 		: 0,
				"alpha_test_compare" 		: "never",
				"alpha_test_threshold" 		: 0,
				"blend_mode" 			: "blend"
			}
		}
	}

### Font (default.ScnFont)

	{ 
		"ScnFont" : {
			// Resource name.
			"name"		: "default",
	
			// Source font (true type font)
			"source"	: "EngineContent/FontSource/srgt6pack.ttf",
	
			// Generate distance field atlas for font?
			"distancefield"	: true,
	
			// Nominal size per character (points I believe)
			"nominalsize"	: 64,
	
			// How many pixels to spread distance field out to.
			"spread"	: 16
		}
	}
	
### Sound (rabbithop3.ScnSound)

	{ 
		"ScnSound" : {
			// Resource name.
			"name"		: "rabbithop3",
	
			// Source file.
			"source"	: "GameContent/Source/rabbit_hop3.wav"
		}
	}
