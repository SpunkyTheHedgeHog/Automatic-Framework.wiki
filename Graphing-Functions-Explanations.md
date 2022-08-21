There are two different types of Graphs you can use, a Function Graph, or a Continuous Graph.
### Function Graph
To graph a function like `math.sin(x * 8 + GetTime() * 2)`, that would translate into :
```lua
AutoGraphFunction('sinewave', 0, 1 function (x) return math.sin(x * 8 + GetTime() * 2) end)
```