Welcome to the noa-plus-plugins wiki!
There will be stuff here soon about making plugins for now, try to base it off of ExamplePlugin.

# Using Plugins
Clone this repository and move the `all-plugins` folder into your project (Make sure you have [Noa Engine](https://github.com/andyhall/noa) installed in that same project!) then in the index.html file, add these lines of code **above bundle.js**:
```html
<script type="text/javascript" src="plugins/noa-plus-plugins-base.js"></script>
<script type="text/javascript" src="plugins/example-plugin.js"></script>
```
Yep! No `npm`! This is done to make it easier to develop plugins for noa-plus-plugins, because you don't have to compile it everytime!
To setup noa-plus-plugins, go into you index.js (that'll compile into your bundle.js) and add:
```js
// Init noa-plus-plugins
var nppb = new NoaPlusPlugins(noa, BABYLON);
  
// Add the ExamplePlugin and make it say "Hello World"
nppb.addPlugin(new ExamplePlugin("Hello World"));
```
More info about it here ___