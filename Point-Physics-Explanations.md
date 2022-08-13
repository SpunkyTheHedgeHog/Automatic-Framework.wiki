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

To Create a point, you use AutoSimCreatePoint(). This function takes in 5 parameters, though you really only need one. The first parameter is the position in worldspace that the point is created at. The second is it's starting velocity. The third is it's radius, by default it is 0. The fourth and fifth is whether it calculates collisions and if it is even simulated. The function returns the created point and the index it was created at.
```lua
function tick(dt)
  local hoseposition = GetBodyTransform(hose).pos
  local velocity = Vec(0.25, 2, 0)
  
  local point, index = AutoSimCreatePoint(hoseposition, velocity)
end
```
### I've created a point and now it just floats in the air
That's because you need update the points. Its as simple as calling AutoSimUpdate() somewhere
```lua
function update(dt)
  AutoSimUpdate()
end
```
### Congrats! They are falling, and colliding with things at a at times janky way! But they are Invisible...
Easy fix, just call AutoSimDraw(). It can take in 3 parameters, a size multiplier (Default is 3.5), check for Occlusion (Hide the points if they are behind walls, Default is true), and a mode to draw transforms instead of circles (Default is false).
```lua
function draw()
  AutoSimDraw()
end
```
### I need to iterate through all the points and modify them in some way of fashion!
Easy, I made a function called AutoSimDo() that takes in a function, and executes it on all points.
```lua
function YeetThemPointsIntoTheSky()
  AutoSimDo(function (point, index)
    point.vel = VecAdd(point.vel, Vec(0, 100, 0))
  end)
end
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