### AutoLogistic
Logistic function, Can be used for juicy UI and smooth easing among other things. https://www.desmos.com/calculator/cmmwrjtyit?invertedColors

Usage : 
```lua
function draw()
    -- animation goes from ≈0 to ≈16 on a curve. Curve looks like https://www.desmos.com/calculator/flk0yr5cjz?invertedColors
    local animation = AutoLogistic(GetTime(), 16, -2.5, 3.5)
end
```

<details>
    <summary>Function's Code</summary>

```lua
---@param v number|nil Input number, if nil then it will be a Random number between 0 and 1
---@param max number The Maximum value
---@param steep number How steep the curve is
---@param offset number The horizontal offset of the middle of the curve
---@return number
function AutoLogistic(v, max, steep, offset)
	v = AutoDefault(v, math.random(0, 10000) / 10000)
	return max / (1 + math.exp((v - offset) * steep))
end
```
    
</details>

### AutoLogisticScaled
Logistic function followed by a mapping function, guarantees that the return value will be between 0 and 1

Usage : 
```lua
function tick(dt)
    t = t + dt
end

function draw()
    -- Is guaranteed to go from 0 to 1 on a curve.
    -- Stretches the function from 0 and 4 to a 0 to 1 range
    local animation = AutoLogistic(t, 1, 2, 2, 0, 4)
end
```

<details>
    <summary>Function's Code</summary>

```lua
---@param v number|nil Random number between 0 and 1
---@param max number The Maximum value
---@param steep number How steep the curve is
---@param offset number The horizontal offset of the middle of the curve
---@param rangemin number Maps this number to 0
---@param rangemax number Maps this numver to 1
---@return number
function AutoLogisticScaled(v, max, steep, offset, rangemin, rangemax)
	v = AutoLogistic(v, max, steep, offset)
	local a = AutoLogistic(rangemin, max, steep, offset)
	local b = AutoLogistic(rangemax, max, steep, offset)
	local mapped = AutoMap(v, a, b, 0, 1)
	return AutoClamp(mapped, 0, 1)
end
```
    
</details>

### AutoRound
This was a Challenge by @TallTim and @1ssnl to make the smallest rounding function, but I expanded it to make it easier to read and a little more efficent

Usage : 
```lua
AutoRound(3.14159) -- Output 3
AutoRound(3.14159, 1) -- Output 3
AutoRound(5.652, 0.5) -- Output 5.5
AutoRound(2.159, 0.5) -- Output 2
AutoRound(2, 10) -- Output 0
AutoRound(49, 10) -- Output 50
AutoRound(80, 25) -- Output 75
```

<details>
    <summary>Function's Code</summary>

```lua
---@param v number Input number
---@param increment number|nil The lowest increment. A Step of 1 will round the number to 1, A step of 5 will round it to the closest increment of 5, A step of 0.1 will round to the tenth. Default is 1
---@return number
function AutoRound(v, increment)
	increment = AutoDefault(increment, 1)
	if increment == 0 then return v end
	s = 1 / increment
	return math.floor(v * s + 0.5) / s
end
```
    
</details>

### AutoMap
Maps a value from range a1-a2 to range b1-b2

Usage : 
```lua
AutoMap(x, -1, 1, 0, 1) -- x = -1 will be 0, x = 0 will be 0.5
AutoMap(x, 0, 1, 20, 100) -- x = 0 will be 20, x = 1 will be 100
```

<details>
    <summary>Function's Code</summary>

```lua
---@param v number Input number
---@param a1 number Goes from the range of number a1
---@param a2 number To number a2
---@param b1 number To the range of b1
---@param b2 number To number b2
---@return number
function AutoMap(v, a1, a2, b1, b2)
	if a1 == a2 then return b2 end
	return b1 + ((v - a1) * (b2 - b1)) / (a2 - a1)
end
```
    
</details>

### AutoClamp
Limits a value from going below the min and above the max

Usage : 
```lua
-- you don't need examples for this one...
```

<details>
    <summary>Function's Code</summary>

```lua
---@param v number The number to clamp
---@param min number|nil The minimum the number can be, Default is 0
---@param max number|nil The maximum the number can be, Default is 1
---@return number
function AutoClamp(v, min, max)
	min = AutoDefault(min, 0)
	max = AutoDefault(max, 1)
	if v < min then
		return min
	elseif v > max then
		return max
	else
		return v
	end
end
```
    
</details>

### AutoWrap
Wraps a value inbetween a range

Usage : 
```lua
AutoWrap(7, 2, 5) -- Outputs 3
AutoWrap(-4, 1, 8) -- Outputs 5
```

<details>
    <summary>Function's Code</summary>

```lua
---@param v number The number to wrap
---@param min number|nil The minimum range
---@param max number|nil The maximum range
---@return number
function AutoWrap(v, min, max)
	min = AutoDefault(min, 0)
	max = AutoDefault(max, 1)

	AutoMap(v, min, max, 0, 1)
	v = v % 1
	return AutoMap(v, 0, 1, min, max)
end
```
    
</details>

### AutoLerpUnclamped
Lerp function, Is not clamped meaning it if t is above 1 then it will 'overshoot'

Usage : 
```lua
-- Its just a lerping function, look it up
```

<details>
    <summary>Function's Code</summary>

```lua
---@param a number Goes from number A
---@param b number To number B
---@param t number Interpolated by T
---@return number
function AutoLerpUnclamped(a, b, t)
	return (1 - t) * a + t * b
end
```
    
</details>

### AutoMove
Moves a towards b by t

Usage : 
```lua
-- It's just lerp but you give it the value to move by instead of a percentage
```

<details>
    <summary>Function's Code</summary>

```lua
---@param a number Goes from number A
---@param b number To number B
---@param t number Moved by T
---@return number
function AutoMove(a, b, t)
	output = a
	if a == b then
		return a
	elseif a > b then
		output = math.max(a - t, b)
	else
		output = math.min(a + t, b)
	end

	return output
end
```
    
</details>

### AutoDist
Return the Distance between the numbers a and b

Usage : 
```lua
AutoDist(7, 5) -- Outputs 2
```

<details>
    <summary>Function's Code</summary>

```lua
---@param a number
---@param b number
---@return number
function AutoDist(a, b)
	return math.abs(a - b)
end
```
    
</details>