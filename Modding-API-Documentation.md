# API Docs
Welcome to the modding API Documentation!  
The modding API is located in the `GDAPI` namespace.


## `GDAPI.Mod`
This class describes a GDMod mod that can be returned by the JavaScript code. Using it has advantages: 
1. Other mods can interract with yours.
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

#### `preEvent(runtimeScene)`
This is automatically called before running the event sheet code.

#### `postEvent(runtimeScene)`
This is automatically called after running the event sheet code.

#### `sceneChanged(runtimeScene)`
This is automatically called when the scene is changed. This is useful for recreating an object if it is supposed to always stay visible to the user. See the FPS template mod as example.

### Attributes:

### `metadata: Object`
The metadata attribute contains the base mods settings defined in the mod manifest for the mod manager.


## `GDAPI.CALLBACKS: Enum`
This is the list of possible registerable callbacks. Note that FIRST_SCENE_LOADED will never actually be called, as mods are 
always loaded after the game and the first scene.