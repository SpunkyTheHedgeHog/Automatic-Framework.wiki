### What is this?
You can basically create points in the world and make them fall and collide with walls.

### How do I use it?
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
### Congrats! They are falling, and colliding with things at a at times janky way!