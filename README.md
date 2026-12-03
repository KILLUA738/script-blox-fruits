local cr = cloneref or function(x) return x end
local Players = cr(game:GetService("Players"))
local RS = cr(game:GetService("ReplicatedStorage"))
local UIS = cr(game:GetService("UserInputService"))
local VU = cr(game:GetService("VirtualUser"))
local TS = cr(game:GetService("TweenService"))
local Run = cr(game:GetService("RunService"))

local plr = Players.LocalPlayer
if getgenv().HaizHubCleanup then pcall(getgenv().HaizHubCleanup) end

local conns = {}
local farming = false
local SPEED = 200 -- studs/s (menor = mais seguro)

local QUESTS = {
    {1,"BanditQuest1",1,"Bandit"},{10,"JungleQuest",1,"Monkey"},
    {15,"JungleQuest",2,"Gorilla"},{30,"BuggyQuest1",1,"Pirate"},
    {40,"BuggyQuest1",2,"Brute"},{60,"DesertQuest",1,"Desert Bandit"},
    {75,"DesertQuest",2,"Desert Officer"},{90,"SnowQuest",1,"Snow Bandit"},
    {100,"SnowQuest",2,"Snowman"},{120,"MarineQuest2",1,"Chief Petty Officer"},
    {150,"SkyQuest",1,"Sky Bandit"},{175,"SkyQuest",2,"Dark Master"},
    {190,"PrisonerQuest",1,"Prisoner"},{210,"PrisonerQuest",2,"Dangerous Prisoner"},
    {225,"ColosseumQuest",1,"Toga Warrior"},{275,"ColosseumQuest",2,"Gladiator"},
    {300,"MagmaQuest",1,"Military Soldier"},{325,"MagmaQuest",2,"Military Spy"},
    {375,"FishmanQuest",1,"Fishman Warrior"},{400,"FishmanQuest",2,"Fishman Commando"},
    {450,"SkyExp1Quest",1,"God's Guard"},{475,"SkyExp1Quest",2,"Shanda"},
    {525,"SkyExp2Quest",1,"Royal Squad"},{550,"SkyExp2Quest",2,"Royal Soldier"},
    {625,"FountainQuest",1,"Galley Pirate"},{650,"FountainQuest",2,"Galley Captain"},
}

local function getLevel(): number
    local d = plr:FindFirstChild("Data")
    local l = d and d:FindFirstChild("Level")
    return l and l.Value or 1
end

local function getQuest()
    local lvl, pick = getLevel(), QUESTS[1]
    for _, q in ipairs(QUESTS) do if lvl >= q[1] then pick = q end end
    return pick
end

local function questActive(): boolean
    local g = plr:FindFirstChild("PlayerGui")
    local m = g and g:FindFirstChild("Main")
    local q = m and m:FindFirstChild("Quest")
    return q ~= nil and q.Visible
end

local currentTween
local function moveTo(root: BasePart, cf: CFrame)
    local dist = (root.Position - cf.Position).Magnitude
    if dist < 4 then return end
    if currentTween then currentTween:Cancel() end
    currentTween = TS:Create(root, TweenInfo.new(dist / SPEED, Enum.EasingStyle.Linear), {CFrame = cf})
    currentTween:Play()
    currentTween.Completed:Wait()
end

local function getTool()
    local char = plr.Character
    if not char then return end
    local equipped = char:FindFirstChildOfClass("Tool")
    if equipped then return equipped end
    local bp = plr:FindFirstChild("Backpack")
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not bp or not hum then return end
    local chosen
    for _, t in ipairs(bp:GetChildren()) do
        if t:IsA("Tool") then
            if t.ToolTip == "Melee" then chosen = t break end
            chosen = chosen or t
        end
    end
    if chosen then hum:EquipTool(chosen) end
    return chosen
end

local function findMob(name: string)
    local folder = workspace:FindFirstChild("Enemies")
    if not folder then return end
    local root = plr.Character and plr.Character:FindFirstChild("HumanoidRootPart")
    local best, bestD
    for _, m in ipairs(folder:GetChildren()) do
        local h = m:FindFirstChildOfClass("Humanoid")
        local r = m:FindFirstChild("HumanoidRootPart")
        if m.Name == name and h and r and h.Health > 0 then
            local d = root and (root.Position - r.Position).Magnitude or 0
            if not bestD or d < bestD then best, bestD = m, d end
        end
    end
    return best
end

local function attack()
    local tool = getTool()
    if tool and tool.Parent == plr.Character then
        pcall(function() tool:Activate() end)
    end
    pcall(function()
        VU:CaptureController()
        VU:Button1Down(Vector2.new(1280, 672))
        task.wait(0.03)
        VU:Button1Up(Vector2.new(1280, 672))
    end)
end

-- noclip só durante o farm
table.insert(conns, Run.Stepped:Connect(function()
    if not farming then return end
    local char = plr.Character
    if not char then return end
    for _, p in ipairs(char:GetDescendants()) do
        if p:IsA("BasePart") and p.CanCollide then p.CanCollide = false end
    end
end))

local function farmLoop()
    while farming do
        pcall(function()
            local char = plr.Character
            local root = char and char:FindFirstChild("HumanoidRootPart")
            if not root then task.wait(1) return end

            local q = getQuest()
            if not questActive() then
                RS.Remotes.CommF_:InvokeServer("StartQuest", q[2], q[3])
                task.wait(0.5 + math.random() * 0.3)
            end

            local mob = findMob(q[4])
            if not mob then task.wait(0.6) return end
            local hum = mob:FindFirstChildOfClass("Humanoid")
            local hrp = mob:FindFirstChild("HumanoidRootPart")

            while farming and hum and hum.Health > 0 and mob.Parent and root.Parent do
                local target = hrp.CFrame * CFrame.new(0, 8, 0) * CFrame.Angles(math.rad(-90), 0, 0)
                moveTo(root, target)
                root.AssemblyLinearVelocity = Vector3.zero
                attack()
                task.wait(0.05 + math.random() * 0.05)
                if not questActive() then break end
            end
        end)
        task.wait(0.05)
    end
    if currentTween then currentTween:Cancel() end
end

-- anti-afk
table.insert(conns, plr.Idled:Connect(function()
    VU:CaptureController()
    VU:ClickButton2(Vector2.new())
end))

-- GUI (mobile friendly)
local gui = Instance.new("ScreenGui")
gui.Name = "HaizHub"
gui.ResetOnSpawn = false
if not pcall(function() gui.Parent = (gethui and gethui()) or game:GetService("CoreGui") end) then
    gui.Parent = plr:WaitForChild("PlayerGui")
end

local main = Instance.new("Frame")
main.Size = UDim2.fromOffset(210, 115)
main.Position = UDim2.new(0.5, -105, 0.3, 0)
main.BackgroundColor3 = Color3.fromRGB(110, 50, 190)
main.BackgroundTransparency = 0.35
main.BorderSizePixel = 0
main.Parent = gui
Instance.new("UICorner", main).CornerRadius = UDim.new(0, 12)
local stroke = Instance.new("UIStroke", main)
stroke.Color = Color3.fromRGB(170, 110, 255)
stroke.Transparency = 0.3

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -40, 0, 36)
title.Position = UDim2.new(0, 10, 0, 0)
title.BackgroundTransparency = 1
title.Text = "Haiz Hub"
title.TextXAlignment = Enum.TextXAlignment.Left
title.Font = Enum.Font.GothamBold
title.TextSize = 18
title.TextColor3 = Color3.new(1, 1, 1)
title.Parent = main

local mini = Instance.new("TextButton")
mini.Size = UDim2.fromOffset(28, 28)
mini.Position = UDim2.new(1, -34, 0, 4)
mini.BackgroundColor3 = Color3.fromRGB(80, 30, 150)
mini.BackgroundTransparency = 0.25
mini.Text = "-"
mini.Font = Enum.Font.GothamBold
mini.TextSize = 18
mini.TextColor3 = Color3.new(1, 1, 1)
mini.BorderSizePixel = 0
mini.Parent = main
Instance.new("UICorner", mini).CornerRadius = UDim.new(0, 8)

local btn = Instance.new("TextButton")
btn.Size = UDim2.new(1, -24, 0, 44)
btn.Position = UDim2.new(0, 12, 0, 56)
btn.BackgroundColor3 = Color3.fromRGB(80, 30, 150)
btn.BackgroundTransparency = 0.25
btn.Text = "Auto Farm Level: OFF"
btn.Font = Enum.Font.GothamMedium
btn.TextSize = 14
btn.TextColor3 = Color3.new(1, 1, 1)
btn.BorderSizePixel = 0
btn.Parent = main
Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 8)

local minimized = false
table.insert(conns, mini.Activated:Connect(function()
    minimized = not minimized
    btn.Visible = not minimized
    main.Size = minimized and UDim2.fromOffset(210, 36) or UDim2.fromOffset(210, 115)
    mini.Text = minimized and "+" or "-"
end))

table.insert(conns, btn.Activated:Connect(function()
    farming = not farming
    btn.Text = "Auto Farm Level: " .. (farming and "ON" or "OFF")
    btn.BackgroundColor3 = farming and Color3.fromRGB(150, 70, 255) or Color3.fromRGB(80, 30, 150)
    if farming then task.spawn(farmLoop) end
end))

local dragging, dragStart, startPos
table.insert(conns, title.InputBegan:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        dragging, dragStart, startPos = true, i.Position, main.Position
    end
end))
table.insert(conns, UIS.InputChanged:Connect(function(i)
    if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
        local d = i.Position - dragStart
        main.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
    end
end))
table.insert(conns, UIS.InputEnded:Connect(function(i)
    if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
        dragging = false
    end
end))

getgenv().HaizHubCleanup = function()
    farming = false
    if currentTween then currentTween:Cancel() end
    for _, c in ipairs(conns) do pcall(function() c:Disconnect() end) end
    pcall(function() gui:Destroy() end)
end
