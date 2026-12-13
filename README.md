if _G._AutoX2TrainCleanup then
    pcall(_G._AutoX2TrainCleanup)
end

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")
local AfkStationGui = PlayerGui:WaitForChild("AfkStation")

local VirtualInputManager = not firesignal and game:GetService("VirtualInputManager") or nil
local running = true

local function clickTap(tapFrame)
    if not running or not AfkStationGui.Enabled or tapFrame.Name ~= "Tap" then
        return
    end

    local button = tapFrame:FindFirstChild("Button") or tapFrame:WaitForChild("Button", 1)
    if not button or not button:IsA("TextButton") then
        return
    end

    local delayTime = 0.4 + math.random() * 0.7
    task.wait(delayTime)

    if not running or not AfkStationGui.Enabled or not tapFrame.Parent or not button.Parent or not button.Active then
        return
    end

    if firesignal then
        firesignal(button.Activated)
    elseif VirtualInputManager then
        local pos = button.AbsolutePosition + (button.AbsoluteSize * 0.5)
        VirtualInputManager:SendMouseButtonEvent(pos.X, pos.Y, 0, true, game, 1)
        task.wait(0.05)
        VirtualInputManager:SendMouseButtonEvent(pos.X, pos.Y, 0, false, game, 1)
    end
end

local conn = AfkStationGui.ChildAdded:Connect(function(child)
    if running and child.Name == "Tap" then
        task.spawn(clickTap, child)
    end
end)

local existingTap = AfkStationGui:FindFirstChild("Tap")
if existingTap then
    task.spawn(clickTap, existingTap)
end

_G._AutoX2TrainCleanup = function()
    running = false
    if conn then
        conn:Disconnect()
        conn = nil
    end
end

print("[Auto x2 Train]", LocalPlayer.Name)
