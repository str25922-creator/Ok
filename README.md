local player = game.Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoid = character:WaitForChild("Humanoid")

local invisible = false

while true do
	wait(0.2)

	if humanoid.MoveDirection.Magnitude == 0 then
		if not invisible then
			invisible = true
			
			for _,v in pairs(character:GetDescendants()) do
				if v:IsA("BasePart") then
					v.Transparency = 1
				end
			end
		end
	else
		if invisible then
			invisible = false
			
			for _,v in pairs(character:GetDescendants()) do
				if v:IsA("BasePart") then
					v.Transparency = 0
				end
			end
		end
	end
end
