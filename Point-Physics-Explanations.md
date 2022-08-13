### What is this?
You can basically create points in the world and make them fall and collide with walls.

### How do I use it?
The First step is creating an Simulation Instance, basically a premade table containing all the functions you need. You can configure various settings 
 such as gravity from the `.Settings` Key. You can have as many Simulation Instances as you want, I used 5 in my Cast Iron Mod. Go Wild.
```lua
SIMULATION = AutoSimInstance()

-- Configure the Drag (basically makes particles lose some of their velocity over time)
SIMULATION.Settings.Drag = 2
```

A new Simulation Instance doesn't have any points that are being simulated however, you have to add them in, Which can be done with `:CreatePoint(position, velocity)`. Every point is just a pre-setup table, nothing special. The point gets added into a table (`.Points`).

`:CreatePoint()` returns the created point, which allows you to edit it however you please, change it's parameters, add variables to it. A full list of all the pre-set variables and their functionality is located at the bottom of the page.
```lua
local camera = GetCameraTransform()
local forward = TransformToParentVec(camera, Vec(0, 0, -1))
local velocity = VecScale(forward, 8)

local point = SIMULATION:CreatePoint(camera.pos, velocity)

point.mass = 8
point.reflectivity = 0.75
```

### Simulating the Points
Now that you have some point(s) created, you can simulate them by calling `:Simulate(dt)`. This will iterate through all of the points and will update their positions, check for collisions, and solve them accordingly. I recommend calling this from the update function.
```lua
function update(dt)
  -- :Simulate takes in a timestep parameter, you can put in whatever you want.
  -- Though usually it makes the most sense to use the delta time given by the update function though.
  -- (It also defaults to GetTimeStep())

  SIMULATION:Simulate(dt)
end
```

If you run this now, the point(s) will fall to the ground and everything should work as expected (crossing fingers), but there is one problem :
**They will be invisible!**
You can draw your point(s) however you please, whether it is by spawning particles, or mapping a spawned shape to the position, but one easy way is to use `:Draw()`. The draw function takes in an image path as it's first parameter, by default it is 'ui/common/dot.png', but if set to false it will draw a transform at the location of the point instead. The second parameter is a Size Multiplier, and the third is if the point should not be drawn if it is obscured by a wall or object, default is true.
```lua
function draw()
  SIMULATION:Draw(nil, 4.5)
end
```

You can iterate through all the points by using `for i, v in pairs(SIMULATION:Points) do` but an alternative and cleaner method is using `:Do(func)`. The given function is called on every point, with the input parameters of the current point, and it's index if needed.
```lua
  SIMULATION:Do(function (p, i)
    p.somevalue = p.somevalue + 1
  end)
```


### I need them to do something when they collide.
Also Easy, noticing a theme here? Just like AutoSimDo(), you can set point.collision to a function, and after the collision is resolved, it will call it, passing in the point, the index, the worldspace point of collision, the shape that was collided with, the dot product (the angle it collided at, 1 would be head on), and the delta time.
```lua
local point, index = AutoSimCreatePoint(hoseposition, velocity)
-- You can also put the function as the parameter of Collision for AutoSimCreatePoint, but I think this way looks better.
point.collision = function (point, index, col, shape, dot, dt)
  Paint(col, 0.25)
end
```
### What does a point store?
A point is just a table, nothing special. It looks like this :
```lua
point = {
  pos, -- the position of the point, Vec(x,y,z)
  vel, -- the velocity of the point, Vec(x,y,z)
  acc, -- the acceleration of the point, another Vec(x,y,z)

  radius, -- the radius in which the point checks for collision, a number
  mass, -- How heavy the point is, this effects how much it can push objects, and how much it is affected by drag, a number (default is 1)
  reflectivity, -- How much the point will bounce off of objects, 0 will make it lose all momentum, 1 will make it never lose speed when it bounces (default is 0)
  
  collision, -- If the point collides, Default is true, if set to a function, then the function will be called after a collision is resolved.
  simulated, -- If the point is simulated when calling AutoSimUpdate, if set to a function, then the function will be called after the point is updated.
}
```
### I want to add a lifetime to the points so they don't lag my game forever.
Easy, after creating a point do something like this.
```lua
point.lifetime = 0

point.simulated = function (p, index)
  p.lifetime = p.lifetime + GetTimeStep()

  if p.lifetime > 8 then
    table.remove(AutoSimulation, index)
  end
end
```
Remember, Points are just tables, do whatever you want with them. To see it's capabilities, or if you learn better by looking at code in use, check out [The Chemically Infused Airspray](https://steamcommunity.com/sharedfiles/filedetails/?id=2842089454)