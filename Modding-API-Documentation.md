Welcome to The Modding API Documentation!

The modding API Consists of a namespace, the global `GDAPI` namespace.
Example mod accessing the gdmod namespace:
```js
let mymod = GDAPI.Mod();

mymod.preEvent = function(runtimeScene) {
    console.log("Hello World!");
}

GDAPI.loadMod(mymod);
```

This is an invalid API, just serving as example.