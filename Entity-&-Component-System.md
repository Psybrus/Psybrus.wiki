# Entity & Component System

## Overview

This system is designed for clean and efficient definition of game entities through composition. The idea is the entity is merely the container which you add to the scene, and the components are the actual logic that control everything.

ScnEntity is something you create directly using CsCore::createResource (see CsCore.h). You can then create components to add to the entity. Such components include:

- ScnCanvasComponent: A canvas for drawing and sorting 2D sprites, lines, and other 2D geometry easily and efficiently.
- ScnFontComponent: A child of ScnFont, used to render fonts to an ScnCanvasComponent.
- ScnMaterialComponent: A child of ScnMaterial, used to allow multiple instances of the same material to be used on different rendering components (ScnCanvasComponent, ScnModelComponent, etc).
- ScnViewComponent: Used to define a view in which the scene is rendered. Effectively the camera, and can also have ScnRenderTarget resources attached to it (WIP).


## Example
Todo
