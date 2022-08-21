There are two different types of Graphs you can use, a Function Graph, or a Continuous Graph.
### Function Graph
This graph will display a return value from a given function, with the input of values within a given range.

`AutoGraphFunction` can have 5 arguments. The first one is a string that is the id of the Graph, all graphs are stored in a table called `AutoGraphs`, so the id is the equivalent to `AutoGraphs[id]`. The Second and Third parameter is the range that will be graphed, so in the example below, the shown range will be numbers from `0` to `1`. The fourth argument is the function that is graphed, the function is given a number (from the min to the max), the returned value of the function is stored in the graph. The last argument is the steps, how many values are stored, if `steps` is set to 100, then 100 values will be stored, ranging from the minimum to the maximum, by default this is 100.

To graph a function like `math.sin(x * 8 + GetTime() * 2)`, that would translate into :
```lua
-- Creates a table (stored by AutoGraphs['sinewave'])
AutoGraphFunction('sinewave', 0, 1 function (x) return math.sin(x * 8 + GetTime() * 2) end)
```

### Continuous Graph
This graph will doesn't require a range, instead, it will store a given value every time it is called.

`AutoGraphContinuous` takes 3 parameters. First is the id, second is the value to graph, and last is the range. The range is how many values the graph can store, a smalle number like 32 will make it fill up really fast, and a large number like 256 will make it fill up slow.

```lua
function tick(dt)
  AutoGraphContinuous('velocity', VecLength(GetPlayerVelocity()), 128)
end
```

### Drawing the Graph

To draw a graph, it is as easy as doing :
```lua
AutoGraphDraw(id)
```
The function can also take in 6 parameters though. First is the id of course. Second and third are the size on the x and the y, default is 128 and 64. Third and fourth is the range that is graphed, if not left nil, then the graph will automatically stretch the values to fill the top and bottom of the graph, but if you assign these, it will show the range instead. Last is the line width in pixels, by default it is 2, which I find to look the best, but it can be changed to whatever.