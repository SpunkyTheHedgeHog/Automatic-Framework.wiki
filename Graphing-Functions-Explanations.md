There are two different types of Graphs you can use, a Function Graph, or a Continuous Graph.
### Function Graph
`AutoGraphFunction` can have 5 arguments. The first one is a string that is the id of the Graph, all graphs are stored in a table called `AutoGraphs`, so the id is the equivalent to `AutoGraphs[id]`. The Second and Third parameter is the range that will be graphed, so in the example below, the shown range will be numbers from `0` to `1`. The fourth argument is the function that is graphed, the function is given a number (from the min to the max), the returned value of the function is stored in the graph. The last argument is the steps, how many values are stored, if `steps` is set to 100, then 100 values will be stored, ranging from the minimum to the maximum, by default this is 100
To graph a function like `math.sin(x * 8 + GetTime() * 2)`, that would translate into :
```lua
AutoGraphFunction('sinewave', 0, 1 function (x) return math.sin(x * 8 + GetTime() * 2) end)
```