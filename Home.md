**This is a Framework made to stop you from wasting your time, It contains more than alot.** It was also created to be easy to understand and out of the way as possible. Every Function Starts with **Auto**.

It has every function I have ever used that I deemed worthy enough to be included, its ever growing and will contuine to be added to. 

*Some things, mainly the UI functions can be broken in some ways, I will fix them when It becomes enough of a problem to annoy me, or maybe if it is demanded enough.*

I strongly recommend you to use this in combinination with VScode, the Lua Server Extention, and Thomasims's Teardown API LuaDoc.
You can setup the Thomasims's Teardown API LuaDoc (Which allows for Doccumented functions, and Autocompletion) here :
https://gist.github.com/Thomasims/87ae244a1456f543787b12aee91e2fe8

***

### Here is the update notes for version 2.0 :
`AutoClampLength(v, max)`
> Limits a value from going below the min and above the max

`AutoNormalize(table)`
> Normalizes all values in a table to have a magnitude of 1 - Scales every number to still represent the same "direction"

`AutoFlex(table, span, padding)`
> Takes a table of weights, like {1, 2, 0.5, 0.5}, and produces a table of how much space each weight would take up if it were to span over a given length.
> If given the weights {1, 2, 0.5, 0.5}, with a span length of 100, the resulting table would be = {25, 50, 12.5, 12.5}.
> A padding parameter can also be added which can be used to make Ui easier. Iterate through the resulting table, after each UiRect, move the width + the padding parameter

`AutoBias(...)`
> Takes in a variable number of arguments which are considered as weights. It returns a number, the index of the selected weight using a bias based on the weight values. Good for Biased Randomness.

`AutoVecRound(vec, r)`
> Return the Vector Rounded to a number

`AutoVecRotate(vec, axis, angle)`
> Rotates a vector around an axis by a given angle

Fixed All the `AutoVecSubsitute...()` functions that were previously not working as intended.

`AutoRegistryBindedTable(path)`
> Makes a table with Metadata that will basically convert `rbtable.a.b` to `GetString(rbtrootpath.a.b)`, same goes with setting.

Removed `AutoTimeline`, it was bad.

`AutoTableMerge(base, overwrite)`
> Merges two tables together, prioritizing `overwrite`s values over `bases`.

`AutoXmlToNumbers(xmlString)`
> Take a string of numbers separated by spaces and converts it to a table of numbers

`AutoTransformFwd(t, scale)`
`AutoTransformRight(t, scale)`
`AutoTransformUp(t, scale)`
>Shortcut for `TransformToParentVec(t, dir * scale)`

`AutoTransformWithEuler(transform)`
Makes a Transform but with `rot` being a vector/QuatEuluer.

`AutoCamelCase(str)`
>Makes Your Input String Look Like How I Am Writing This Message.

`AutoHSVToRGB(hue, sat, val)`
> Returns 3 values from HSV color space from RGB color space

`AutoRGBToHSV(r, g, b)`
> Returns 3 values from RGB color space from HSV color space

`AutoPrimaryMenuButton(title)`
> Usually, the Primary Menu Button only is suppose to work in the mod's level, this is a work around to have it work in any level.

`AutoDeleteHandles(t)`
> Goes through a table and performs Delete() on each element

`AutoGetBodyVoxels(body)`
> Goes through each shape on a body and adds up their voxel count

`AutoPointToAngle(point, fromtrans)`
> Gets the angle from a point to the forward direction of a transform

`AutoGetEnvironment()`
> Returns a table of every property of the current environment

`AutoSetEnvironment(Environment)`
> Sets every environment property of AutoGetEnvironment()

`AutoToString(t, indent)`
> Creates a neatly formatted table of a value, including tables.

`AutoInspect(...)`
> A Alternative to DebugPrint that uses AutoToString(), works with tables. Returns the Input.

`AutoInspectConsole(...)`
> AutoInspect that prints to console

Fixed a MAJOR issue with how stacking worked with my UI functions, that would cause the game to add to a table without deleting the previous - yknow what it is not worth explai - it is a really... really dumb mistake on my part.

`AutoTextInput(old, maxlength, allowlowercase, allowspecial, forcekey)`
> Given the current string, will return a modified string based on the input of the user. It's basically just a text box. Has a few options

