SimpleMouse is a module I made to simplify the access to the UserInputService of Roblox.
It is based on the (almost backwards compatible) mouse module that attempts to copy the behaviour of the [Mouse class](https://developer.roblox.com/en-us/api-reference/class/Mouse) using new services.
That module can be downloaded [here](https://devforum.roblox.com/t/release-mouse-module-v2/1850705)

But SimpleMouse takes this a step further and introduces more methods and control. The goal is to make your development with mouse interactions easier.

# Showcase
## Detecting left mouse button clicks and creating explosions at the 3D position of the mouse.
https://user-images.githubusercontent.com/35202343/176704853-4606a5d4-dd2a-4503-a2dc-c91b28f87654.mp4

<details>
  <summary>The code to achieve the result shown in the video</summary>

  ```lua

  -- Loads a service that is used to remove parts after a certain period of time
  local Debris = game:GetService("Debris")

  -- Loads the simple mouse module
  local SimpleMouse = require(script.SimpleMouse)

  -- Creates a new instance for the mouse module
  local mouse = SimpleMouse.new()

  -- Detects when the left mouse button is pressed, and runs the function when detected.
  mouse.Signals.LeftButtonDown:Connect(function()
  -- Checks if the mouse has a target position to hit
  if mouse.Properties.Position then
    -- Creates a new explosion
    local e = Instance.new("Explosion")
		-- Sets the position of the explosion to the 3D position of the mouse
		e.Position = mouse.Properties.Position
		-- Makes it so the explosion won't kill any player
		e.BlastRadius = 0
		-- Sets the parent of the explosion to workspace
		e.Parent = workspace
		-- Removes the explosion from workspace after 1 second
		Debris:AddItem(e, 1)
	end
end)
```
</details>

## Detecting mouse movement using the middle mouse button as a toggle

https://user-images.githubusercontent.com/35202343/176738559-42c213de-59d5-4bb0-b53e-67ca548452df.mp4

<details>
  <summary>The code to achieve the result shown in the video</summary>
  
  ```lua
  -- Loads a service that is used to remove parts after a certain period of time
  local Debris = game:GetService("Debris")

  -- Loads the mouse module
  local SimpleMouse = require(script.SimpleMouse)

  -- Creates a new instance for the mouse module
  local mouse = SimpleMouse.new()

  -- Whether the middle mouse button is pressed or not
  local isMiddleButtonPressed = false

  -- Detects when the middle mouse button is pressed
  mouse.Signals.MiddleButtonDown:Connect(function()
    isMiddleButtonPressed = true
  end)

  -- Detects when the middle mouse button is released
  mouse.Signals.MiddleButtonUp:Connect(function()
    isMiddleButtonPressed = false
  end)

  -- Detects when the mouse position changes
  mouse.Signals.Move:Connect(function()
    -- Check if the mouse has a target position in 3D
    if mouse.Properties.Position and isMiddleButtonPressed then
      -- Create a new part instance
      local p = Instance.new("Part")
      -- Makes sure the part is not affected by gravity.
      p.Anchored = true
      -- Makes sure other parts do not collide with this part
      p.CanCollide = false
      -- Changes the material of the part to smooth plastic
      p.Material = Enum.Material.SmoothPlastic
      -- Changes the size of the part to a block
      p.Size = Vector3.new(1, 1, 1)
      -- Sets the color of the part to red
      p.Color = Color3.fromRGB(200, 90, 90)
      -- Sets the position of the part
      p.CFrame = CFrame.new(mouse.Properties.Position)
      -- Add the part to the workspace
      p.Parent = workspace
      -- Remove the part from workspace after 1 second
      Debris:AddItem(p, 1)
    end
  end)
  ```
</details>
