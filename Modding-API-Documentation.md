Welcome to the modding API Documentation!

The modding API consists of a namespace, the global `GDAPI` namespace.
Example code using GDAPI:
```js
var mymod = GDAPI.Mod();

mymod.preEvent = function(runtimeScene) {
    console.log("Hello World!");
}

return mymod;
```
or with more recent syntax:
```js
class myMod extends GDAPI.Mod {
    preEvent(runtimeScene) {
        console.log("Hello World!");
    };
}

return myMod;
```