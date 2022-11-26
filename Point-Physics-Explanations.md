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

### Other Functions
You can iterate through all the points by using `for i, v in pairs(SIMULATION:Points) do` but an alternative and cleaner method is using `:Do(func)`. The given function is called on every point, with the input parameters of the current point, and it's index if needed.
```lua
  SIMULATION:Do(function (p, i)
    p.somevalue = p.somevalue + 1
  end)
```

If you want to remove a point, I recommend you don't use `table.remove(SIMULATION.Points, i)`, and instead use this :
```lua
-- This also calls point.remove if it is a function or table of functions.
-- This can be useful for making explosions when a point is removed or spawning stuff
SIMULATION:Remove(point_index)
```
Deprecated method, before 1.9 versions of the framework use the point
```lua
SIMULATION:Remove(pointtoremove)
```

### Cool Tricks and stuff that you should be aware of
Remember Points are just tables, you can add any variable you want to them, a common thing that you might be doing is giving a point a lifetime. This can be achieved like this :
```lua
local point = SIMULATION:CreatePoint(pos, vel)

-- Creates a new variable inside the point.
point.life = 4

-- point.simulate is called at the end of the processing for a point
-- after it's positions and collisions are solved.
-- The given function takes in the point, it's index, and the delta time used in :Simulate(dt)
point.simulate = function (p, i, dt)
  p.life = p.life - dt
  if p.life <= 0 then
    SIMULATION:Remove(p)
  end
end
```

If you want to do something when a point collides with anything you can use `point.collision` in the same way you can use `point.simulate`. (This is called after the new positions have been calculated, but before point.simulate)
```lua
-- data is a table that contains information about the collision.
-- data = {
--    location, (A Vector representing where the point collided in worldspace)
--    normal, (A Vector representing the normal in worldspace)
--    shape, (A handle to the collided shape)
--    incoming, (A -1 to 1 value representing the angle in which the point collided. A shallow angle would be around 0.2, colliding head on would be 1.0)
-- }
point.collision = function (p, i, data)
  Explosion(data.location, 0.5)
  SIMULATION:Remove(p)
end
```

If you want your simulation to be more accurate, or if your points are traveling at high velocities, it is very useful to change the Steps of the simulation. The Default is 1
```lua
SIMULATION.Settings.Steps = 16

-- This is the equivalent of calling SIMULATION:Simulate(dt / 16) 16 times per update.
```

If you want to ignore collision with QueryReject/QueryRequire functions putting them in presimulate is what you want
```lua
point.presimulate = function (p, i, dt)
  QueryRejectBody(body)
end
```

### Point Data Structure
```lua
New_Point = {
  pos = Given_Position -- Default is Vec(0, 0, 0)
  vel = Given_Velocity -- Default is Vec(0, 0, 0)
  acc = Vec(0, 0, 0)

  radius = 0 -- A much extra the raycast overshoots, while in no way perfect, it can give the point a illusion of having size
  mass = 1 -- The mass, affects drag, and how much force is exerted into bodies upon collision if the Setting 'PointsAffectBodies' is true
  reflectivity = 0 -- How much the point velocity is retained when a point bounces, a value of 0 will make the point fall flat, a value of 1 will make the point endlessly bounce

  -- For these variables, if they are set to a function, or a table of functions, they will called when the according event happens, check source code for more specific info.
  collision = true -- If false, the point will not check for collision. Called after a collision is solved
  simulate = true -- If false, the point will not simulate. Called after a point solves for it's position and collisions.
  presimulate = nil -- Called before a point solves for it's position and collisions.
  draw = true -- If false, the point will not drawn, Called after a point is drawn with :Draw()
  remove = nil -- Called when the point is removed via :Remove()
		
  color = { 1, 1, 1, 1 } -- The UiColor that is used when a point is drawn
}
```