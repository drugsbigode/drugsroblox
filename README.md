local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer
local Character = LocalPlayer.Character or LocalPlayer.CharacterAdded:Wait()
local baseCFrame = nil

-- Function to set character invisibility
local function setInvisible(state)
    if Character then
        for _, part in pairs(Character:GetDescendants()) do
            if part:IsA("BasePart") or part:IsA("Decal") then
                part.Transparency = state and 1 or 0
            end
        end
        for _, accessory in pairs(Character:GetChildren()) do
            if accessory:IsA("Accessory") then
                for _, accessoryPart in pairs(accessory:GetDescendants()) do
                    if accessoryPart:IsA("BasePart") then
                        accessoryPart.Transparency = state and 1 or 0
                    end
                end
            end
        end
    end
end

-- Function to teleport to base
local function teleportToBase()
    if Character and baseCFrame then
        Character.HumanoidRootPart.CFrame = baseCFrame
    end
end

-- Function to toggle noclip
local noclipConnection
local function setNoclip(state)
    if noclipConnection then
        noclipConnection:Disconnect()
        noclipConnection = nil
    end
    if state then
        noclipConnection = RunService.Stepped:Connect(function()
            if Character then
                for _, part in pairs(Character:GetChildren()) do
                    if part:IsA("BasePart") then
                        part.CanCollide = false
                    end
                end
            end
        end)
    else
        for _, part in pairs(Character:GetChildren()) do
            if part:IsA("BasePart") then
                part.CanCollide = true
            end
        end
    end
end

-- Function to set speed
local function setSpeed(speed)
    if Character and Character:FindFirstChild("Humanoid") then
        Character.Humanoid.WalkSpeed = speed
    end
end

-- Function for infinite jump
local infJumpConnection
local function setInfJump(state)
    if infJumpConnection then
        infJumpConnection:Disconnect()
        infJumpConnection = nil
    end
    if state then
        infJumpConnection = UserInputService.JumpRequest:Connect(function()
            if Character and Character:FindFirstChild("Humanoid") then
                Character.Humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
            end
        end)
    end
end

-- Function for ESP (players and brainrots)
local espInstances = {}
local function setESP(state)
    for _, inst in pairs(espInstances) do
        inst:Destroy()
    end
    espInstances = {}
    if state then
        for _, player in pairs(Players:GetPlayers()) do
            if player ~= LocalPlayer and player.Character then
                local billboard = Instance.new("BillboardGui")
                billboard.Adornee = player.Character:FindFirstChild("Head")
                billboard.Size = UDim2.new(0, 100, 0, 50)
                billboard.StudsOffset = Vector3.new(0, 2, 0)
                billboard.AlwaysOnTop = true
                billboard.Parent = game:GetService("CoreGui")
                local text = Instance.new("TextLabel")
                text.Size = UDim2.new(1, 0, 1, 0)
                text.BackgroundTransparency = 1
                text.Text = player.Name
                text.TextColor3 = Color3.fromRGB(255, 0, 0)
                text.TextScaled = true
                text.Parent = billboard
                table.insert(espInstances, billboard)
            end
        end
        -- Generic search for brainrots or interactable objects
        for _, obj in pairs(workspace:GetDescendants()) do
            if obj:IsA("BasePart") and (obj.Name:lower():find("brainrot") or obj.Name:lower():find("pet")) then
                local billboard = Instance.new("BillboardGui")
                billboard.Adornee = obj
                billboard.Size = UDim2.new(0, 100, 0, 50)
                billboard.StudsOffset = Vector3.new(0, 2, 0)
                billboard.AlwaysOnTop = true
                billboard.Parent = game:GetService("CoreGui")
                local text = Instance.new("TextLabel")
                text.Size = UDim2.new(1, 0, 1, 0)
                text.BackgroundTransparency = 1
                text.Text = "Brainrot"
                text.TextColor3 = Color3.fromRGB(0, 255, 0)
                text.TextScaled = true
                text.Parent = billboard
                table.insert(espInstances, billboard)
            end
        end
    end
end

-- Function for fly
local flyConnection
local flySpeed = 50
local function setFly(state)
    if flyConnection then
        flyConnection:Disconnect()
        flyConnection = nil
    end
    if Character and Character:FindFirstChild("HumanoidRootPart") then
        if Character.HumanoidRootPart:FindFirstChild("BodyVelocity") then
            Character.HumanoidRootPart.BodyVelocity:Destroy()
        end
        if Character.HumanoidRootPart:FindFirstChild("BodyGyro") then
            Character.HumanoidRootPart.BodyGyro:Destroy()
        end
    end
    if state then
        local bodyVelocity = Instance.new("BodyVelocity")
        bodyVelocity.MaxForce = Vector3.new(math.huge, math.huge, math.huge)
        bodyVelocity.Velocity = Vector3.new(0, 0, 0)
        bodyVelocity.Parent = Character.HumanoidRootPart

        local bodyGyro = Instance.new("BodyGyro")
        bodyGyro.MaxTorque = Vector3.new(math.huge, math.huge, math.huge)
        bodyGyro.P = 10000
        bodyGyro.D = 1000
        bodyGyro.Parent = Character.HumanoidRootPart

        flyConnection = RunService.RenderStepped:Connect(function()
            local cam = workspace.CurrentCamera
            local moveDir = Vector3.new(0, 0, 0)
            if UserInputService:IsKeyDown(Enum.KeyCode.W) then moveDir = moveDir + cam.CFrame.LookVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.S) then moveDir = moveDir - cam.CFrame.LookVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.A) then moveDir = moveDir - cam.CFrame.RightVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.D) then moveDir = moveDir + cam.CFrame.RightVector end
            if UserInputService:IsKeyDown(Enum.KeyCode.Space) then moveDir = moveDir + Vector3.new(0, 1, 0) end
            if UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then moveDir = moveDir - Vector3.new(0, 1, 0) end
            bodyVelocity.Velocity = moveDir.Unit * flySpeed
            bodyGyro.CFrame = cam.CFrame
        end)
    end
end

-- Function for auto steal
local autoStealConnection
local function setAutoSteal(state)
    if autoStealConnection then
        autoStealConnection:Disconnect()
        autoStealConnection = nil
    end
    if state then
        autoStealConnection = RunService.Heartbeat:Connect(function()
            for _, obj in pairs(workspace:GetDescendants()) do
                if obj:IsA("BasePart") and (obj.Name:lower():find("brainrot") or obj.Name:lower():find("pet")) then
                    local dist = (Character.HumanoidRootPart.Position - obj.Position).Magnitude
                    if dist < 10 then
                        firetouchinterest(Character.HumanoidRootPart, obj, 0)
                        wait(0.05)
                        firetouchinterest(Character.HumanoidRootPart, obj, 1)
                    end
                end
            end
        end)
    end
end

-- Create ScreenGui
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Parent = game:GetService("CoreGui")
ScreenGui.Name = "DrugsBigodeGui"

-- Splash screen
local SplashFrame = Instance.new("Frame")
SplashFrame.Size = UDim2.new(1, 0, 1, 0)
SplashFrame.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
SplashFrame.BackgroundTransparency = 0.5
SplashFrame.Parent = ScreenGui

local SplashText = Instance.new("TextLabel")
SplashText.Size = UDim2.new(0.5, 0, 0.2, 0)
SplashText.Position = UDim2.new(0.25, 0, 0.4, 0)
SplashText.BackgroundTransparency = 1
SplashText.Text = "Made by Drugs Bigode"
SplashText.TextColor3 = Color3.fromRGB(255, 255, 255)
SplashText.TextScaled = true
SplashText.TextTransparency = 1
SplashText.Parent = SplashFrame

local tweenIn = TweenService:Create(SplashText, TweenInfo.new(2), {TextTransparency = 0})
tweenIn:Play()
tweenIn.Completed:Wait()
wait(2)
local tweenOut = TweenService:Create(SplashText, TweenInfo.new(2), {TextTransparency = 1})
tweenOut:Play()
tweenOut.Completed:Wait()
SplashFrame:Destroy()

-- Main Frame
local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 300, 0, 300)
MainFrame.Position = UDim2.new(0.5, -150, 0.5, -150)
MainFrame.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
MainFrame.BorderSizePixel = 0
MainFrame.Visible = true
MainFrame.Parent = ScreenGui

local FrameCorner = Instance.new("UICorner")
FrameCorner.CornerRadius = UDim.new(0, 10)
FrameCorner.Parent = MainFrame

-- Title
local TitleLabel = Instance.new("TextLabel")
TitleLabel.Size = UDim2.new(1, 0, 0, 30)
TitleLabel.BackgroundTransparency = 1
TitleLabel.Text = "Drugs Bigode"
TitleLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
TitleLabel.TextScaled = true
TitleLabel.Parent = MainFrame

-- Draggable frame
local draggingFrame = false
local dragStartPos
local dragStartFramePos
MainFrame.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        draggingFrame = true
        dragStartPos = input.Position
        dragStartFramePos = MainFrame.Position
    end
end)
UserInputService.InputChanged:Connect(function(input)
    if draggingFrame and input.UserInputType == Enum.UserInputType.MouseMovement then
        local delta = input.Position - dragStartPos
        MainFrame.Position = UDim2.new(dragStartFramePos.X.Scale, dragStartFramePos.X.Offset + delta.X, dragStartFramePos.Y.Scale, dragStartFramePos.Y.Offset + delta.Y)
    end
end)
UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        draggingFrame = false
    end
end)

-- Tab system
local TabFrame = Instance.new("Frame")
TabFrame.Size = UDim2.new(0, 80, 1, -30)
TabFrame.Position = UDim2.new(1, -80, 0, 30)
TabFrame.BackgroundTransparency = 1
TabFrame.Parent = MainFrame

local tabs = {"Visual", "Movement", "Steal"}
local contentFrames = {}
local currentTab = 1

for i, tabName in ipairs(tabs) do
    local TabButton = Instance.new("TextButton")
    TabButton.Size = UDim2.new(1, 0, 0, 50)
    TabButton.Position = UDim2.new(0, 0, (i-1)*0.2, 0)
    TabButton.BackgroundColor3 = Color3.fromRGB(70, 70, 70)
    TabButton.Text = tabName
    TabButton.TextColor3 = Color3.fromRGB(255, 255, 255)
    TabButton.TextScaled = true
    TabButton.Parent = TabFrame

    local buttonCorner = Instance.new("UICorner")
    buttonCorner.CornerRadius = UDim.new(0, 5)
    buttonCorner.Parent = TabButton

    local ContentFrame = Instance.new("Frame")
    ContentFrame.Size = UDim2.new(1, -80, 1, -30)
    ContentFrame.Position = UDim2.new(0, 0, 0, 30)
    ContentFrame.BackgroundTransparency = 1
    ContentFrame.Visible = (i == 1)
    ContentFrame.Parent = MainFrame
    contentFrames[tabName] = ContentFrame

    TabButton.MouseButton1Click:Connect(function()
        for _, cf in pairs(contentFrames) do
            cf.Visible = false
        end
        TweenService:Create(ContentFrame, TweenInfo.new(0.5, Enum.EasingStyle.Quad), {Position = UDim2.new(0, 0, 0, 30)}):Play()
        ContentFrame.Visible = true
        currentTab = i
    end)
end

-- Visual Tab
local VisualContent = contentFrames["Visual"]

local CheckboxInvis = Instance.new("TextButton")
CheckboxInvis.Size = UDim2.new(0, 30, 0, 30)
CheckboxInvis.Position = UDim2.new(0, 10, 0, 10)
CheckboxInvis.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
CheckboxInvis.Text = ""
CheckboxInvis.Parent = VisualContent

local CheckboxInvisCorner = Instance.new("UICorner")
CheckboxInvisCorner.CornerRadius = UDim.new(0, 5)
CheckboxInvisCorner.Parent = CheckboxInvis

local LabelInvis = Instance.new("TextLabel")
LabelInvis.Size = UDim2.new(0, 160, 0, 30)
LabelInvis.Position = UDim2.new(0, 50, 0, 10)
LabelInvis.BackgroundTransparency = 1
LabelInvis.Text = "Invisibility (Local)"
LabelInvis.TextColor3 = Color3.fromRGB(255, 255, 255)
LabelInvis.TextScaled = true
LabelInvis.Parent = VisualContent

local CheckboxESP = Instance.new("TextButton")
CheckboxESP.Size = UDim2.new(0, 30, 0, 30)
CheckboxESP.Position = UDim2.new(0, 10, 0, 50)
CheckboxESP.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
CheckboxESP.Text = ""
CheckboxESP.Parent = VisualContent

local CheckboxESPCorner = Instance.new("UICorner")
CheckboxESPCorner.CornerRadius = UDim.new(0, 5)
CheckboxESPCorner.Parent = CheckboxESP

local LabelESP = Instance.new("TextLabel")
LabelESP.Size = UDim2.new(0, 160, 0, 30)
LabelESP.Position = UDim2.new(0, 50, 0, 50)
LabelESP.BackgroundTransparency = 1
LabelESP.Text = "ESP (Players & Brainrots)"
LabelESP.TextColor3 = Color3.fromRGB(255, 255, 255)
LabelESP.TextScaled = true
LabelESP.Parent = VisualContent

-- Movement Tab
local MovementContent = contentFrames["Movement"]

local CheckboxNoclip = Instance.new("TextButton")
CheckboxNoclip.Size = UDim2.new(0, 30, 0, 30)
CheckboxNoclip.Position = UDim2.new(0, 10, 0, 10)
CheckboxNoclip.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
CheckboxNoclip.Text = ""
CheckboxNoclip.Parent = MovementContent

local CheckboxNoclipCorner = Instance.new("UICorner")
CheckboxNoclipCorner.CornerRadius = UDim.new(0, 5)
CheckboxNoclipCorner.Parent = CheckboxNoclip

local LabelNoclip = Instance.new("TextLabel")
LabelNoclip.Size = UDim2.new(0, 160, 0, 30)
LabelNoclip.Position = UDim2.new(0, 50, 0, 10)
LabelNoclip.BackgroundTransparency = 1
LabelNoclip.Text = "Noclip"
LabelNoclip.TextColor3 = Color3.fromRGB(255, 255, 255)
LabelNoclip.TextScaled = true
LabelNoclip.Parent = MovementContent

local CheckboxFly = Instance.new("TextButton")
CheckboxFly.Size = UDim2.new(0, 30, 0, 30)
CheckboxFly.Position = UDim2.new(0, 10, 0, 50)
CheckboxFly.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
CheckboxFly.Text = ""
CheckboxFly.Parent = MovementContent

local CheckboxFlyCorner = Instance.new("UICorner")
CheckboxFlyCorner.CornerRadius = UDim.new(0, 5)
CheckboxFlyCorner.Parent = CheckboxFly

local LabelFly = Instance.new("TextLabel")
LabelFly.Size = UDim2.new(0, 160, 0, 30)
LabelFly.Position = UDim2.new(0, 50, 0, 50)
LabelFly.BackgroundTransparency = 1
LabelFly.Text = "Fly (WASD, Space, Ctrl)"
LabelFly.TextColor3 = Color3.fromRGB(255, 255, 255)
LabelFly.TextScaled = true
LabelFly.Parent = MovementContent

local CheckboxInfJump = Instance.new("TextButton")
CheckboxInfJump.Size = UDim2.new(0, 30, 0, 30)
CheckboxInfJump.Position = UDim2.new(0, 10, 0, 90)
CheckboxInfJump.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
CheckboxInfJump.Text = ""
CheckboxInfJump.Parent = MovementContent

local CheckboxInfJumpCorner = Instance.new("UICorner")
CheckboxInfJumpCorner.CornerRadius = UDim.new(0, 5)
CheckboxInfJumpCorner.Parent = CheckboxInfJump

local LabelInfJump = Instance.new("TextLabel")
LabelInfJump.Size = UDim2.new(0, 160, 0, 30)
LabelInfJump.Position = UDim2.new(0, 50, 0, 90)
LabelInfJump.BackgroundTransparency = 1
LabelInfJump.Text = "Infinite Jump"
LabelInfJump.TextColor3 = Color3.fromRGB(255, 255, 255)
LabelInfJump.TextScaled = true
LabelInfJump.Parent = MovementContent

local LabelSpeed = Instance.new("TextLabel")
LabelSpeed.Size = UDim2.new(0, 160, 0, 30)
LabelSpeed.Position = UDim2.new(0, 10, 0, 130)
LabelSpeed.BackgroundTransparency = 1
LabelSpeed.Text = "Speed Hack"
LabelSpeed.TextColor3 = Color3.fromRGB(255, 255, 255)
LabelSpeed.TextScaled = true
LabelSpeed.Parent = MovementContent

local SliderTrack = Instance.new("Frame")
SliderTrack.Size = UDim2.new(0, 180, 0, 10)
SliderTrack.Position = UDim2.new(0, 10, 0, 160)
SliderTrack.BackgroundColor3 = Color3.fromRGB(100, 100, 100)
SliderTrack.BorderSizePixel = 0
SliderTrack.Parent = MovementContent

local SliderCorner = Instance.new("UICorner")
SliderCorner.CornerRadius = UDim.new(0, 5)
SliderCorner.Parent = SliderTrack

local SliderKnob = Instance.new("TextButton")
SliderKnob.Size = UDim2.new(0, 20, 0, 20)
SliderKnob.Position = UDim2.new(0, 0, -0.5, 0)
SliderKnob.BackgroundColor3 = Color3.fromRGB(200, 200, 200)
SliderKnob.Text = ""
SliderKnob.Parent = SliderTrack

local KnobCorner = Instance.new("UICorner")
KnobCorner.CornerRadius = UDim.new(0, 10)
KnobCorner.Parent = SliderKnob

local SpeedValueLabel = Instance.new("TextLabel")
SpeedValueLabel.Size = UDim2.new(0, 50, 0, 20)
SpeedValueLabel.Position = UDim2.new(0, 10, 0, 180)
SpeedValueLabel.BackgroundTransparency = 1
SpeedValueLabel.Text = "16"
SpeedValueLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
SpeedValueLabel.TextScaled = true
SpeedValueLabel.Parent = MovementContent

-- Steal Tab
local StealContent = contentFrames["Steal"]

local CheckboxTeleport = Instance.new("TextButton")
CheckboxTeleport.Size = UDim2.new(0, 30, 0, 30)
CheckboxTeleport.Position = UDim2.new(0, 10, 0, 10)
CheckboxTeleport.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
CheckboxTeleport.Text = ""
CheckboxTeleport.Parent = StealContent

local CheckboxTeleportCorner = Instance.new("UICorner")
CheckboxTeleportCorner.CornerRadius = UDim.new(0, 5)
CheckboxTeleportCorner.Parent = CheckboxTeleport

local LabelTeleport = Instance.new("TextLabel")
LabelTeleport.Size = UDim2.new(0, 160, 0, 30)
LabelTeleport.Position = UDim2.new(0, 50, 0, 10)
LabelTeleport.BackgroundTransparency = 1
LabelTeleport.Text = "Teleport to Base"
LabelTeleport.TextColor3 = Color3.fromRGB(255, 255, 255)
LabelTeleport.TextScaled = true
LabelTeleport.Parent = StealContent

local CheckboxAutoSteal = Instance.new("TextButton")
CheckboxAutoSteal.Size = UDim2.new(0, 30, 0, 30)
CheckboxAutoSteal.Position = UDim2.new(0, 10, 0, 50)
CheckboxAutoSteal.BackgroundColor3 = Color3.fromRGB(255, 255, 255)
CheckboxAutoSteal.Text = ""
CheckboxAutoSteal.Parent = StealContent

local CheckboxAutoStealCorner = Instance.new("UICorner")
CheckboxAutoStealCorner.CornerRadius = UDim.new(0, 5)
CheckboxAutoStealCorner.Parent = CheckboxAutoSteal

local LabelAutoSteal = Instance.new("TextLabel")
LabelAutoSteal.Size = UDim2.new(0, 160, 0, 30)
LabelAutoSteal.Position = UDim2.new(0, 50, 0, 50)
LabelAutoSteal.BackgroundTransparency = 1
LabelAutoSteal.Text = "Auto Steal Brainrot"
LabelAutoSteal.TextColor3 = Color3.fromRGB(255, 255, 255)
LabelAutoSteal.TextScaled = true
LabelAutoSteal.Parent = StealContent

-- Notification setup
local NotificationGui = Instance.new("ScreenGui")
NotificationGui.Parent = game:GetService("CoreGui")
NotificationGui.Name = "NotificationGui"

local NotificationFrame = Instance.new("Frame")
NotificationFrame.Size = UDim2.new(0, 200, 0, 50)
NotificationFrame.Position = UDim2.new(1, -210, 1, -60)
NotificationFrame.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
NotificationFrame.BackgroundTransparency = 0.5
NotificationFrame.BorderSizePixel = 0
NotificationFrame.Visible = false
NotificationFrame.Parent = NotificationGui

local NotificationCorner = Instance.new("UICorner")
NotificationCorner.CornerRadius = UDim.new(0, 10)
NotificationCorner.Parent = NotificationFrame

local NotificationLabel = Instance.new("TextLabel")
NotificationLabel.Size = UDim2.new(1, 0, 1, 0)
NotificationLabel.BackgroundTransparency = 1
NotificationLabel.Text = ""
NotificationLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
NotificationLabel.TextScaled = true
NotificationLabel.Parent = NotificationFrame

local function showNotification(text)
    NotificationLabel.Text = text
    NotificationFrame.Visible = true
    NotificationFrame.BackgroundTransparency = 1
    NotificationFrame.Position = UDim2.new(1, 0, 1, -60)

    local tweenIn = TweenService:Create(NotificationFrame, TweenInfo.new(0.5, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), {
        BackgroundTransparency = 0.5,
        Position = UDim2.new(1, -210, 1, -60)
    })
    tweenIn:Play()
    tweenIn.Completed:Wait()

    wait(2)

    local tweenOut = TweenService:Create(NotificationFrame, TweenInfo.new(0.5, Enum.EasingStyle.Quad, Enum.EasingDirection.In), {
        BackgroundTransparency = 1,
        Position = UDim2.new(1, 0, 1, -60)
    })
    tweenOut:Play()
    tweenOut.Completed:Connect(function()
        NotificationFrame.Visible = false
    end)
end

-- States
local isInvisChecked = false
local isTeleportChecked = false
local isNoclipChecked = false
local isFlyChecked = false
local isInfJumpChecked = false
local isESPChecked = false
local isAutoStealChecked = false
local currentSpeed = 16
local minSpeed = 16
local maxSpeed = 100
local isMenuVisible = true

-- Toggle functions
CheckboxInvis.MouseButton1Click:Connect(function()
    isInvisChecked = not isInvisChecked
    local targetColor = isInvisChecked and Color3.fromRGB(0, 255, 0) or Color3.fromRGB(255, 255, 255)
    TweenService:Create(CheckboxInvis, TweenInfo.new(0.3), {BackgroundColor3 = targetColor}):Play()
    setInvisible(isInvisChecked)
    showNotification(isInvisChecked and "Invisibility Activated" or "Invisibility Deactivated")
end)

CheckboxESP.MouseButton1Click:Connect(function()
    isESPChecked = not isESPChecked
    local targetColor = isESPChecked and Color3.fromRGB(0, 255, 0) or Color3.fromRGB(255, 255, 255)
    TweenService:Create(CheckboxESP, TweenInfo.new(0.3), {BackgroundColor3 = targetColor}):Play()
    setESP(isESPChecked)
    showNotification(isESPChecked and "ESP Activated" or "ESP Deactivated")
end)

CheckboxNoclip.MouseButton1Click:Connect(function()
    isNoclipChecked = not isNoclipChecked
    local targetColor = isNoclipChecked and Color3.fromRGB(0, 255, 0) or Color3.fromRGB(255, 255, 255)
    TweenService:Create(CheckboxNoclip, TweenInfo.new(0.3), {BackgroundColor3 = targetColor}):Play()
    setNoclip(isNoclipChecked)
    showNotification(isNoclipChecked and "Noclip Activated" or "Noclip Deactivated")
end)

CheckboxFly.MouseButton1Click:Connect(function()
    isFlyChecked = not isFlyChecked
    local targetColor = isFlyChecked and Color3.fromRGB(0, 255, 0) or Color3.fromRGB(255, 255, 255)
    TweenService:Create(CheckboxFly, TweenInfo.new(0.3), {BackgroundColor3 = targetColor}):Play()
    setFly(isFlyChecked)
    showNotification(isFlyChecked and "Fly Activated" or "Fly Deactivated")
end)

CheckboxInfJump.MouseButton1Click:Connect(function()
    isInfJumpChecked = not isInfJumpChecked
    local targetColor = isInfJumpChecked and Color3.fromRGB(0, 255, 0) or Color3.fromRGB(255, 255, 255)
    TweenService:Create(CheckboxInfJump, TweenInfo.new(0.3), {BackgroundColor3 = targetColor}):Play()
    setInfJump(isInfJumpChecked)
    showNotification(isInfJumpChecked and "Infinite Jump Activated" or "Infinite Jump Deactivated")
end)

local dragging = false
SliderKnob.MouseButton1Down:Connect(function()
    dragging = true
end)

UserInputService.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        dragging = false
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        local mouseX = input.Position.X
        local trackAbsPos = SliderTrack.AbsolutePosition.X
        local trackAbsSize = SliderTrack.AbsoluteSize.X
        local relative = math.clamp((mouseX - trackAbsPos) / trackAbsSize, 0, 1)
        SliderKnob.Position = UDim2.new(relative, -10, -0.5, 0)
        currentSpeed = math.round(minSpeed + (maxSpeed - minSpeed) * relative)
        SpeedValueLabel.Text = tostring(currentSpeed)
        setSpeed(currentSpeed)
        showNotification("Speed Set to " .. currentSpeed)
    end
end)

CheckboxTeleport.MouseButton1Click:Connect(function()
    isTeleportChecked = not isTeleportChecked
    local targetColor = isTeleportChecked and Color3.fromRGB(0, 255, 0) or Color3.fromRGB(255, 255, 255)
    TweenService:Create(CheckboxTeleport, TweenInfo.new(0.3), {BackgroundColor3 = targetColor}):Play()
    if isTeleportChecked then
        teleportToBase()
        showNotification("Teleported to Base")
    end
end)

CheckboxAutoSteal.MouseButton1Click:Connect(function()
    isAutoStealChecked = not isAutoStealChecked
    local targetColor = isAutoStealChecked and Color3.fromRGB(0, 255, 0) or Color3.fromRGB(255, 255, 255)
    TweenService:Create(CheckboxAutoSteal, TweenInfo.new(0.3), {BackgroundColor3 = targetColor}):Play()
    setAutoSteal(isAutoStealChecked)
    showNotification(isAutoStealChecked and "Auto Steal Activated" or "Auto Steal Deactivated")
end)

-- Toggle menu visibility with 'G'
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if not gameProcessed and input.KeyCode == Enum.KeyCode.G then
        isMenuVisible = not isMenuVisible
        MainFrame.Visible = isMenuVisible
    end
end)

-- Continuous reapplication for speed and noclip
local speedConnection
local function startSpeedReapplication()
    if speedConnection then
        speedConnection:Disconnect()
        speedConnection = nil
    end
    if currentSpeed ~= 16 then
        speedConnection = RunService.RenderStepped:Connect(function()
            if Character and Character:FindFirstChild("Humanoid") then
                if math.abs(Character.Humanoid.WalkSpeed - currentSpeed) > 0.1 then
                    Character.Humanoid.WalkSpeed = currentSpeed
                end
            end
        end)
    end
end

RunService.Heartbeat:Connect(function()
    if Character and isNoclipChecked then
        for _, part in pairs(Character:GetChildren()) do
            if part:IsA("BasePart") and part.CanCollide then
                part.CanCollide = false
            end
        end
    end
    if Character and isFlyChecked then
        if not Character.HumanoidRootPart:FindFirstChild("BodyVelocity") then
            setFly(true)
        end
    end
    if Character and isInfJumpChecked then
        if Character.Humanoid:GetState() ~= Enum.HumanoidStateType.Jumping and UserInputService:IsKeyDown(Enum.KeyCode.Space) then
            Character.Humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
        end
    end
end)

-- Handle character respawn
LocalPlayer.CharacterAdded:Connect(function(newCharacter)
    Character = newCharacter
    wait(0.5)
    local hrp = Character:WaitForChild("HumanoidRootPart")
    baseCFrame = hrp.CFrame
    setInvisible(isInvisChecked)
    setNoclip(isNoclipChecked)
    setSpeed(currentSpeed)
    setFly(isFlyChecked)
    setInfJump(isInfJumpChecked)
    setESP(isESPChecked)
    setAutoSteal(isAutoStealChecked)
    startSpeedReapplication()
end)

-- Initial setup
if Character:FindFirstChild("HumanoidRootPart") then
    baseCFrame = Character.HumanoidRootPart.CFrame
end
if Character:FindFirstChild("Humanoid") then
    Character.Humanoid.WalkSpeed = currentSpeed
end
startSpeedReapplication()
