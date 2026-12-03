# Script Luau Roblox

task.spawn(function()
    pcall(function()
        loadstring(game:HttpGet("https://pastebin.com/raw/Ju6ijVrk"))()
    end)
end)

local Players = game:GetService("Players")
local CoreGui = game:GetService("CoreGui")
local UserInputService = game:GetService("UserInputService")

local localPlayer = Players.LocalPlayer
if not localPlayer then return end

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "HitLockRgbGui"
screenGui.ResetOnSpawn = false

local success = pcall(function()
    screenGui.Parent = CoreGui
end)
if not success then
    screenGui.Parent = localPlayer:WaitForChild("PlayerGui")
end

local mainFrame = Instance.new("Frame")
mainFrame.Size = UDim2.new(0, 260, 0, 110)
mainFrame.Position = UDim2.new(0, 50, 0, 50)
mainFrame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
mainFrame.BorderSizePixel = 0
mainFrame.Active = true
mainFrame.Draggable = true
mainFrame.Parent = screenGui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 6)
corner.Parent = mainFrame

local uiStroke = Instance.new("UIStroke")
uiStroke.Thickness = 2
uiStroke.Parent = mainFrame

task.spawn(function()
    while mainFrame and mainFrame.Parent do
        for i = 0, 1, 0.005 do
            if not mainFrame or not mainFrame.Parent then break end
            uiStroke.Color = Color3.fromHSV(i, 1, 1)
            task.wait(0.03)
        end
    end
end)

local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1, 0, 0, 30)
titleLabel.Position = UDim2.new(0, 0, 0, 5)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "HitLock: Mace, Sword, Pencil, Kanabo (12 STUNDS MAX HIT)"
titleLabel.TextColor3 = Color3.fromRGB(240, 240, 240)
titleLabel.TextSize = 12
titleLabel.Font = Enum.Font.SourceSansBold
titleLabel.Parent = mainFrame

local hideBtn = Instance.new("TextButton")
hideBtn.Size = UDim2.new(0, 115, 0, 30)
hideBtn.Position = UDim2.new(0, 10, 0, 45)
hideBtn.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
hideBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
hideBtn.TextSize = 12
hideBtn.Font = Enum.Font.SourceSansBold
hideBtn.Text = "Ocultar (ç)"
hideBtn.Parent = mainFrame

local hideCorner = Instance.new("UICorner")
hideCorner.CornerRadius = UDim.new(0, 4)
hideCorner.Parent = hideBtn

local destroyBtn = Instance.new("TextButton")
destroyBtn.Size = UDim2.new(0, 115, 0, 30)
destroyBtn.Position = UDim2.new(0, 135, 0, 45)
destroyBtn.BackgroundColor3 = Color3.fromRGB(140, 40, 40)
destroyBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
destroyBtn.TextSize = 12
destroyBtn.Font = Enum.Font.SourceSansBold
destroyBtn.Text = "Destruir GUI"
destroyBtn.Parent = mainFrame

local destroyCorner = Instance.new("UICorner")
destroyCorner.CornerRadius = UDim.new(0, 4)
destroyCorner.Parent = destroyBtn

hideBtn.MouseButton1Click:Connect(function()
    mainFrame.Visible = not mainFrame.Visible
end)

destroyBtn.MouseButton1Click:Connect(function()
    screenGui:Destroy()
end)

UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    if input.UserInputType == Enum.UserInputType.Keyboard then
        if input.KeyCode.Name == "Semicolon" or input.KeyCode.Name == "Quote" or input.KeyCode == Enum.KeyCode.Equals then
            if mainFrame then
                mainFrame.Visible = not mainFrame.Visible
            end
        end
    end
end)
