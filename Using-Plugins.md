### This is a list of all plugins and how to use them. It also includes how to setup noa-plus-plugins.
* [Setup](#setup)
* [Using NoaPlusPluginsBase](#using-noapluspluginsbase)
* [Using ExamplePlugin](#using-exampleplugin)

<hr>

# Setup
Clone this repository and move the `all-plugins` folder into your project (Make sure you have [Noa Engine](https://github.com/andyhall/noa) installed in that same project!) then in the index.html file, add these lines of code **above bundle.js**:
```html
<script type="text/javascript" src="all-plugins/noa-plus-plugins-base.js"></script>
<script type="text/javascript" src="all-plugins/example-plugin.js"></script>
```
Yep! No `npm`! This is done to make it easier to develop plugins for noa-plus-plugins, because you don't have to compile it everytime!
To setup noa-plus-plugins, go into you index.js (that'll compile into your bundle.js) and add:
```js
// Init noa-plus-plugins
var nppb = new NoaPlusPlugins(noa, BABYLON);
  
// Add the ExamplePlugin and make it say "Hello World" (You can delete this)
var examplePlugin = new ExamplePlugin("Hello World!");
nppb.addPlugin(examplePlugin);

// Add any other plugins here
```
Note that `BABYLON` is the legacy `BABYLON` variable, and can be gotten like this:
```js
import * as BABYLON from '@babylonjs/core/Legacy/legacy'
```

# Using NoaPlusPluginsBase
NoaPlusPluginsBase, is a object you created when doing:
```js
var nppb = new NoaPlusPlugins(noa, BABYLON);
```
It comes with some extra features that are really useful! For example the new block registry system!
Let's say you have a block, but you want all blocks to... Have a nickname, I guess. Now normally you'd have to modify the engine or create a array, but that's all done for you! So **instead** of this:
```js
var dirtID = noa.registry.registerBlock(1, { material: "dirt" });
```
Do this:
```js
var dirtID = nppb.registerBlock(1, { material: "dirt" }, { nickname: "Mr. Dirt" });
```
Now it looks pretty much the same, except for a extra array at the end. That array can have anything you want in it. To get info from that array is simple. Just do this:
```js
console.log(nppb.getBlockCustomOptions(dirtID, "nickname"));
``` 
In this case, we are just printing what the nickname of dirt is. But you can do whatever you want with this. How is this useful? Well every block can have a nickname and when you click on it, it says its nickname in the console. A more practical thing would be hardness. Every block would have a hardness, and if you break a block it takes longer depending on how much the hardness is.
> Remember that this is per block ID not per block. So every dirt block will have the same properties.

# Using ExamplePlugin
ExamplePlugin is a super small plugin that prints out what you pass in. It makes sure that noa-plus-plugins is working!
To add it type:
```js
var examplePlugin = new ExamplePlugin("MESSAGE");
nppb.addPlugin(examplePlugin);
```
`"MESSAGE"` is what it writes in the console.
If you want it to type things in the console on demand, use this:
```js
examplePlugin.say("MESSAGE");
```
Again, `"MESSAGE"` is what it writes in the console.
