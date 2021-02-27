# API Docs
Welcome to the modding API Documentation!  
The modding API is located in the `GDAPI` namespace.

## Attributes:
## `GDAPI.currentScene: gdjs.RuntimeScene`
A reference to the [gdjs.RuntimeScene](https://docs.gdevelop-app.com/GDJS%20Runtime%20Documentation/gdjs.RuntimeScene.html) instance.

## `GDAPI.game: gdjs.RuntimeGame`
A reference to the [gdjs.RuntimeGame](https://docs.gdevelop-app.com/GDJS%20Runtime%20Documentation/gdjs.RuntimeGame.html) instance.

## Methods:
## `GDAPI.registerCallback: (callbackType: GDAPI.CALLBACKS, callbackFunction: (runtimeScene: gdjs.RuntimeScene) => void) => void`
Registers a callback for a specific lifetime event.

## `GDAPI.unregisterCallback: (callbackType: GDAPI.CALLBACKS, callbackFunction: (runtimeScene: gdjs.RuntimeScene) => void) => void`
Unregisters a previously registered callback for a specific lifetime event.

## `GDAPI.ModManager.get: (modID: string) => GDAPI.Mod | undefined`
Returns a loaded Mod instance or undefined if it not loaded or not existing.

## `GDAPI.ModManager.has: (modID: string) => boolean`
Returns true if the manager contains a mod with the uid passed.

## `GDAPI.ModManager.unload: (modID: string) => void`
Unloads a mod by its uid.

## `GDAPI.ModManager.getAllMods: () => GDAPI.Mod[]`
Returns an array with all loaded Mod instances.

## `GDAPI.extTools.loadExtension: (extensionName: string) => void`
Hot loads a GDevelop extension, so that you can use all GDevelop functionality even if that feature wasn't exported.

## `GDAPI.SceneTools.addObjectToScene: (runtimeObject: gdjs.RuntimeObject) => void`
Adds an object instance to the current scene.

## Classes:
## `GDAPI.Mod`
This class describes a GDMod mod that can be returned by the JavaScript code. Using it has advantages: 
1. Other mods can interact with yours.
2. The mod can be managed by GDMod, allowing for more control by the user and therefore a better UX.
3. Hopefully a better modding experience.

Here is a basic example on how to use that class:

```js
class myMod extends GDAPI.Mod {
    preEvent(runtimeScene) {
        console.log("Hello World!");
    };
}

return myMod;
```

1. Make a subclass
2. Override runtime methods
3. Return the class

### Runtime methods:

#### `preEvent: (runtimeScene: gdjs.RuntimeScene) => void`
This is automatically called before running the event sheet code.

#### `postEvent: (runtimeScene: gdjs.RuntimeScene) => void`
This is automatically called after running the event sheet code.

#### `sceneChanged: (runtimeScene: gdjs.RuntimeScene) => void`
This is automatically called when the scene is changed. This is useful for recreating an object if it is supposed to always stay visible to the user. See the FPS template mod as example.

## `unload: () => void`
This is called when the mod is being unloaded to allow additional cleanup to be done.

## `GDAPI.CALLBACKS: Enum`
This is the list of possible registerable callbacks. Note that FIRST_SCENE_LOADED will never actually be called, as mods are 
always loaded after the game and the first scene.
- `FIRST_SCENE_LOADED`
- `SCENE_LOADED`
- `PRE_EVENTS`
- `POST_EVENTS`
- `SCENE_PAUSED`
- `SCENE_RESUMED`
- `SCENE_UNLOADING`
- `SCENE_UNLOADED`
- `OBJECT_DELETED_FROM_SCENE`