# Script-de-blox-fruit-local player = game.Players.LocalPlayer
local function getNearestEnemy()
    local nearestEnemy = nil
    local shortestDistance = math.huge

    for _, v in pairs(game:GetService("Workspace").Enemies:GetChildren()) do
        if v:FindFirstChild("HumanoidRootPart") and v:FindFirstChild("Humanoid") and v.Humanoid.Health > 0 then
            local distance = (v.HumanoidRootPart.Position - player.Character.HumanoidRootPart.Position).magnitude
            if distance < shortestDistance then
                shortestDistance = distance
                nearestEnemy = v
            end
        end
    end

    return nearestEnemy
end

while true do
    local enemy = getNearestEnemy()
    if enemy then
        repeat
            pcall(function()
                player.Character.HumanoidRootPart.CFrame = enemy.HumanoidRootPart.CFrame * CFrame.new(0, 10, 0)
                game:GetService("VirtualInputManager"):SendKeyEvent(true, "Z", false, game)
            end)
            wait(0.3)
        until enemy.Humanoid.Health <= 0 or not enemy.Parent
    else
        wait(1)
    end
end
