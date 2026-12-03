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
local SPEED = 200
local AURA_RANGE = 60
local HOVER = 8

local SEA1 = {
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

local SEA2 = {
    {700,"Area1Quest",1,"Raider"},{725,"Area1Quest",2,"Mercenary"},
    {775,"Area2Quest",1,"Swan Pirate"},{800,"Area2Quest",2,"Factory Staff"},
    {875,"MarineQuest3",1,"Marine Lieutenant"},{900,"MarineQuest3",2,"Marine Captain"},
    {950,"ZombieQuest",1,"Zombie"},{975,"ZombieQuest",2,"Vampire"},
    {1000,"SnowMountainQuest",1,"Snow Trooper"},{1050,"SnowMountainQuest",2,"Winter Warrior"},
    {1100,"IceSideQuest",1,"Lab Subordinate"},{1125,"IceSideQuest",2,"Horned Warrior"},
    {1175,"FireSideQuest",1,"Magma Ninja"},{1200,"FireSideQuest",2,"Lava Pirate"},
    {1250,"ShipQuest1",1,"Ship Deckhand"},{1275,"ShipQuest1",2,"Ship Engineer"},
    {1300,"ShipQuest2",1,"Ship Steward"},{1325,"ShipQuest2",2,"Ship Officer"},
    {1350,"FrostQuest",1,"Arctic Warrior"},{1375,"FrostQuest",2,"Snow Lurker"},
    {1425,"ForgottenQuest",1,"Sea Soldier"},{1450,"ForgottenQuest",2,"Water Fighter"},
}

local QUESTS = (game.PlaceId == 4442272183) and SEA2 or SEA1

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

local function getMobs(name: string, from: Vector3)
    local list = {}
    local folder = workspace:FindFirstChild("Enemies")
    if not folder then return list end
    for _, m in ipairs(folder:GetChildren()) do
        local h = m:FindFirstChildOfClass("Humanoid")
        local r = m:FindFirstChild("HumanoidRootPart")
        if m.Name == name and h and r and h.Health > 0 then
            table.insert(list, {mob = m, hum = h, hrp = r, dist = (from - r.Position).Magnitude})
        end
    end
    table.sort(list, function(a, b) return a.dist < b.dist end)
    return list
end

-- ponto de spawn do mob (para carregar os inimigos quando estão longe)
local function findSpawn(name: string, from: Vector3)
    local origin = workspace:FindFirstChild("_WorldOrigin")
    local spawns = origin and origin:FindFirstChild("EnemySpawns")
    if not spawns then return end
    local best, bestD
    for _, s in ipairs(spawns:GetChildren()) do
        if s:IsA("BasePart") and string.find(s.Name, name, 1, true) then
            local d = (from - s.Position).Magnitude
            if not bestD or d < bestD then best, bestD = s, d end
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

table.insert(conns, Run.Stepped:Connect(function()
    if not farming then return end
    local char = plr.Character
    if not char then return end
    for _, p in ipairs(char:GetDescendants()) do
        if p:IsA("BasePart") and p.CanCollide then p.CanCollide = false end
    end
end))

local status
local function setStatus(t: string)
    if status then status.Text = t end
end

local function farmLoop()
    while farming do
        pcall(function()
            local char = plr.Character
            local root = char and char:FindFirstChild("HumanoidRootPart")
            local myHum = char and char:FindFirstChildOfClass("Humanoid")
            if not root or not myHum or myHum.Health <= 0 then
                setStatus("aguardando personagem")
                task.wait(1)
                return
            end

            local q = getQuest()

            if not questActive() then
                setStatus("pegando quest: " .. q[2])
                local sp = findSpawn(q[4], root.Position)
                if sp then moveTo(root, sp.CFrame * CFrame.new(0, HOVER, 0)) end
                local ok = pcall(function()
                    RS.Remotes.CommF_:InvokeServer("StartQuest", q[2], q[3])
                end)
                task.wait(0.6 + math.random() * 0.3)
                if not questActive() then
                    setStatus(ok and "quest nao iniciou (perto do NPC?)" or "erro no remote")
                end
            end

            local mobs = getMobs(q[4], root.Position)
            if #mobs == 0 then
                local sp = findSpawn(q[4], root.Position)
                if sp then
                    setStatus("indo ao spawn: " .. q[4])
                    moveTo(root, sp.CFrame * CFrame.new(0, HOVER, 0))
                    root.AssemblyLinearVelocity = Vector3.zero
                    task.wait(1)
                else
                    setStatus("spawn nao encontrado: " .. q[4])
                    task.wait(1)
                end
                return
            end

            while farming and root.Parent and myHum.Health > 0 do
                mobs = getMobs(q[4], root.Position)
                if #mobs == 0 or not questActive() then break end
                setStatus("farmando " .. q[4] .. " (" .. #mobs .. ")")

                local nearest = mobs[1]
                moveTo(root, nearest.hrp.CFrame * CFrame.new(0, HOVER, 0) * CFrame.Angles(math.rad(-90), 0, 0))
                root.AssemblyLinearVelocity = Vector3.zero

                local inRange = 0
                for _, e in ipairs(mobs) do
                    if (root.Position - e.hrp.Position).Magnitude <= AURA_RANGE then
                        inRange += 1
                    end
                end
                for _ = 1, math.max(1, inRange) do
                    attack()
                    task.wait(0.03 + math.random() * 0.03)
                end
                task.wait(0.04 + math.random() * 0.04)
            end
        end)
        task.wait(0.05)
    end
    setStatus("parado")
    if currentTween then currentTween:Cancel() end
end

table.insert(conns, plr.Idled:Connect(function()
    VU:CaptureController()
    VU:ClickButton2(Vector2.new())
end))

-- GUI
local gui = Instance.new("ScreenGui")
gui.Name = "HaizHub"
gui.ResetOnSpawn = false
if not pcall(function() gui.Parent = (gethui and gethui()) or game:GetService("CoreGui") end) then
    gui.Parent = plr:WaitForChild("PlayerGui")
end

local FULL, MINI = UDim2.fromOffset(230, 140), UDim2.fromOffset(230, 36)

local main = Instance.new("Frame")
main.Size = FULL
main.Position = UDim2.new(0.5, -115, 0.3, 0)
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

local body = Instance.new("Frame")
body.Size = UDim2.new(1, 0, 1, -36)
body.Position = UDim2.new(0, 0, 0, 36)
body.BackgroundTransparency = 1
body.Parent = main

local btn = Instance.new("TextButton")
btn.Size = UDim2.new(1, -24, 0, 44)
btn.Position = UDim2.new(0, 12, 0, 6)
btn.BackgroundColor3 = Color3.fromRGB(80, 30, 150)
btn.BackgroundTransparency = 0.25
btn.Text = "Auto Farm Level: OFF"
btn.Font = Enum.Font.GothamMedium
btn.TextSize = 14
btn.TextColor3 = Color3.new(1, 1, 1)
btn.BorderSizePixel = 0
btn.Parent = body
Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 8)

status = Instance.new("TextLabel")
status.Size = UDim2.new(1, -24, 0, 36)
status.Position = UDim2.new(0, 12, 0, 56)
status.BackgroundTransparency = 1
status.Text = "parado"
status.TextWrapped = true
status.TextXAlignment = Enum.TextXAlignment.Left
status.Font = Enum.Font.Gotham
status.TextSize = 12
status.TextColor3 = Color3.fromRGB(235, 220, 255)
status.Parent = body

local minimized = false
table.insert(conns, mini.Activated:Connect(function()
    minimized = not minimized
    body.Visible = not minimized
    main.Size = minimized and MINI or FULL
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
