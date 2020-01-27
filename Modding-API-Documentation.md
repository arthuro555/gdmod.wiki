Welcome to The Modding API Documentation!

The modding API Consists of a namespace, the global `gdmod` namespace.
Example mod accessing the gdmod namespace:
```js
let mymod = gdmod.Mod(
    "Hello",
    "1.2.3",
    ["example", "API"]
);

gdmod.registerMod(mymod);

mymod.on("sceneChange", (scene) => {
  let object = scene
    .addObject("testObject", new gdjs.RuntimeObject());

  object.setX(0)
});
```

This is an invalid API, just serving as example.