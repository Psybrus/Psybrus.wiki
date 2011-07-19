# Current Tasks

## August 19th 2011

### Required
* System: Jobs blocked by mask need to be managed carefully to ensure execution order if locked to 1 worker.
* System: Callback system using BcDelegateCall to have callbacks performed on the main thread.
* Graphics: Shader permutations generated from templates and user shader code.
* Graphics: Shader templates for static mesh, skinned mesh, and 2D.
* Scripting: Improved APIs, and removal of old renderer bindings from previous Ludum Dare.
* Scene: Spacial graph and scene visitor functionality (Have code lying round for this already)
* Game: Component and game object system.

### Tentative
* Sound: Global & Emitter scoped automation parameters for sounds.
* Physics: Integrate Bullet as part of the component system.

## Beyond
* Strip out SDL dependency.
* Fully threaded systems using SysJobQueue interface.
* Linux port.