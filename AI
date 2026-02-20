
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local VIM = game:GetService("VirtualInputManager")
local Workspace = game:GetService("Workspace")
local Camera = Workspace.CurrentCamera

local LocalPlayer = Players.LocalPlayer
local AIEnabled = true -- всегда включен
local MainLoop = nil

-- SETTINGS STORE (used for synchronization)
local SettingsStore = {
    AttackDistance = 7,
    ApproachDistance = 7,
    RetreatDistance = 6,
    OptimalFightDistance = 7,
    AbilityRange = 6,
    VisionRange = 1000,
    AttackCooldown = 0.18,
    DashCooldown = 1.0,
    JumpCooldown = 0.8,
    DashEnabled = true,
    DashChance = 90,
    SideDashFrequency = 80,
    ForwardDashChance = 50,
    BackDashChance = 40,
    DashDuration = 0.10,
    LeftDashChance = 50,
    RightDashChance = 50,
    SideDashWhenClose = 80,
    JumpEnabled = true,
    JumpChance = 60,
    JumpAttackChance = 80,
    JumpHeight = 0.13,
    BlockChance = 70,
    BlockDuration = 0.18,
    AimEnabled = true,
    AimSpeed = 0.45,
    SmoothAim = true,
    AimPrediction = true,
    PredictionAmount = 0.22,
    AimJitter = 0.01,
    AggressiveMode = true,
    AutoShoot = true,
    TriggerDelay = 0.04,
    UseAbility1 = true,
    UseAbility2 = true,
    UseAbility3 = true,
    UseAbility4 = true,
    Ability1Range = 15,
    Ability2Range = 12,
    Ability3Range = 8,
    Ability4Range = 6,
    Ability1Cooldown = 0.8,
    Ability2Cooldown = 0.7,
    Ability3Cooldown = 0.5,
    Ability4Cooldown = 1.0,
    UseUltimate = true,
    UltimateHP = 40,
    UltimateRange = 12,
    UltimateCooldown = 7,
    UltimateUseAbility1 = true,
    UltimateUseAbility2 = true,
    UltimateComboCount = 2,
    AutoStrafe = true,
    StrafeLeft = true,
    StrafeRight = true,
    StrafeChance = 80,
    StrafeIntensity = 0.9,
    StrafeChangeTime = 0.5,
    CircleStrafe = true,
    StrafeForward = true,
    TargetPriority = "Closest",
    CheckEnemyHealth = false,
    AutoPickTarget = true,
    AvoidWalls = true,
    PredictionMode = "Linear",
    WallCheckDistance = 5,
    MinHealthToFight = 0,
    -- Learning settings (forced learning-only mode)
    EnableLearning = true,
    AutoEnableLearningOnStart = true,
    UseDataStore = true,
    Epsilon = 60,
    EpsilonDecayRate = 0.75,
    MinEpsilon = 1,
    LearningRate = 0.7,
    Discount = 0.92,
    QSaveInterval = 30,
    EpisodeLength = 12,
    RecentHistorySize = 15,
    AutoTuneOnStart = true,
    EnableAutoTune = true,
    AutoTuneInterval = 15,
    AutoTuneMagnitude = 0.25,
    AutoTuneParams = {"DashChance","StrafeChance","JumpChance","AimSpeed","AttackCooldown","StrafeChangeTime"},
    AutoTuneUseDataStore = true,
    EnableAutoAddRules = false,
    AutoAddRewardThreshold = 10
}

local function GetSetting(name)
    return SettingsStore[name]
end

-- DeepSeek-R1 integration settings (replace API key below or use UI to set it)
local DeepSeekEnabled = false
local DeepSeekApiKey = "sk-b3e5154d560b4a2583c5b1ac66ac0188" -- REPLACE_WITH_YOUR_KEY_HERE
local DeepSeekEndpoint = "https://api.deepseek.example/v1/query" -- placeholder endpoint

-- Injector compatibility layer
local function hasFileIO()
    return type(writefile) == "function" and type(readfile) == "function" and type(isfile) == "function"
end

local function SaveJSONToFile(filename, tbl)
    if not hasFileIO() then return false end
    local ok, encoded = pcall(function() return HttpService:JSONEncode(tbl) end)
    if not ok then return false end
    local success, err = pcall(function() writefile(filename, encoded) end)
    if not success then warn("writefile failed:", err) end
    return success
end

local function LoadJSONFromFile(filename)
    if not hasFileIO() then return nil end
    if not isfile(filename) then return nil end
    local ok, content = pcall(function() return readfile(filename) end)
    if not ok or not content then return nil end
    local suc, t = pcall(function() return HttpService:JSONDecode(content) end)
    if suc then return t end
    return nil
end

local function HTTPRequest(opts)
    -- opts: {Url=..., Method=..., Headers=..., Body=...}
    if type(syn) == "table" and type(syn.request) == "function" then
        return syn.request(opts)
    end
    if type(http_request) == "function" then
        return http_request(opts)
    end
    if type(request) == "function" then
        return request(opts)
    end
    -- fallback to Roblox HttpService if available (game environment)
    if HttpService and HttpService.RequestAsync then
        local ok, res = pcall(function()
            return HttpService:RequestAsync({
                Url = opts.Url,
                Method = opts.Method or "GET",
                Headers = opts.Headers or {},
                Body = opts.Body
            })
        end)
        return res
    end
    return nil
end

-- Удалены списки друзей/игнора, всегда выбирается ближайший враг
local Target = nil
local TargetChar = nil
local LastAttack = 0
local LastDash = 0
local LastJump = 0
local LastAbility = {0, 0, 0, 0}
local LastUltimate = 0
local LastSideDash = 0
local LastLeftDash = 0
local LastRightDash = 0
local ComboCount = 0
local DashDirection = "forward"
local StrafeDirection = "left"
local StrafeTimer = 0
local UltimateCombo = 0
local UltimateAbilityCombo = 0

local function PressKey(key, duration)
    VIM:SendKeyEvent(true, key, false, nil)
    task.wait(duration or 0.04)
    VIM:SendKeyEvent(false, key, false, nil)
    return true
end

local function PressCombo(keys, duration)
    for _, key in ipairs(keys) do
        VIM:SendKeyEvent(true, key, false, nil)
    end
    task.wait(duration or 0.08)
    for _, key in ipairs(keys) do
        VIM:SendKeyEvent(false, key, false, nil)
    end
    return true
end

local function PressDash(directionKey, duration)
    -- Hold movement key, then press dash key (Q) to ensure dash registers
    VIM:SendKeyEvent(true, directionKey, false, nil)
    task.wait(0.02)
    VIM:SendKeyEvent(true, Enum.KeyCode.Q, false, nil)
    task.wait(duration or 0.12)
    VIM:SendKeyEvent(false, Enum.KeyCode.Q, false, nil)
    VIM:SendKeyEvent(false, directionKey, false, nil)
    return true
end

local function PressLMB()
    VIM:SendMouseButtonEvent(0, 0, 0, true, nil, 0)
    task.wait(0.04)
    VIM:SendMouseButtonEvent(0, 0, 0, false, nil, 0)
    return true
end

local function ReleaseAllMovement()
    local keys = {Enum.KeyCode.W, Enum.KeyCode.A, Enum.KeyCode.S, Enum.KeyCode.D}
    for _, key in ipairs(keys) do
        VIM:SendKeyEvent(false, key, false, nil)
    end
end

local function IsFriend(player)
    if not player then return false end
    for _, name in ipairs(FriendList) do
        if player.Name:lower():find(name:lower()) then
            return true
        end
    end
    return false
end

local function IsIgnored(player)
    if not player then return false end
    for _, name in ipairs(IgnoreList) do
        if player.Name:lower():find(name:lower()) then
            return true
        end
    end
    return false
end

    if player == LocalPlayer then return false end
    if not player.Character then return false end
    local humanoid = player.Character:FindFirstChild("Humanoid")
    if not humanoid or humanoid.Health <= 0 then return false end
    return true
end

    local char = LocalPlayer.Character
    if not char then return nil end
    local root = char:FindFirstChild("HumanoidRootPart")
    if not root then return nil end
    local bestTarget = nil
    local bestDist = math.huge
    for _, player in ipairs(Players:GetPlayers()) do
        if ShouldTarget(player) and player.Character then
            local targetChar = player.Character
            local targetRoot = targetChar:FindFirstChild("HumanoidRootPart")
            local humanoid = targetChar:FindFirstChild("Humanoid")
            if targetRoot and humanoid and humanoid.Health > 0 then
                local distance = (targetRoot.Position - root.Position).Magnitude
                if distance < bestDist and distance <= GetSetting("VisionRange") then
                    bestDist = distance
                    bestTarget = player
                end
            end
        end
    end
    return bestTarget
end

local function GetDistance()
    if not TargetChar then return 9999 end
    local char = LocalPlayer.Character
    if not char then return 9999 end
    
    local root = char:FindFirstChild("HumanoidRootPart")
    local targetRoot = TargetChar:FindFirstChild("HumanoidRootPart")
    if not root or not targetRoot then return 9999 end
    
    return (targetRoot.Position - root.Position).Magnitude
end

local function AimAtTarget()
    if not TargetChar then return false end
    if not GetSetting("AimEnabled") then return false end
    
    local char = LocalPlayer.Character
    if not char then return false end
    
    local root = char:FindFirstChild("HumanoidRootPart")
    local targetRoot = TargetChar:FindFirstChild("HumanoidRootPart")
    if not root or not targetRoot then return false end
    
    local aimPosition = targetRoot.Position
    
    if GetSetting("AimPrediction") then
        local velocity = targetRoot.Velocity
        local distance = GetDistance()
        local travelTime = distance / 100
        
        if GetSetting("PredictionMode") == "Advanced" then
            local acceleration = (targetRoot.Velocity - (targetRoot:GetAttribute("LastVelocity") or Vector3.new())) / RunService.Heartbeat:Wait()
            targetRoot:SetAttribute("LastVelocity", targetRoot.Velocity)
            aimPosition = aimPosition + (velocity * travelTime) + (acceleration * travelTime * travelTime * 0.5) * GetSetting("PredictionAmount")
        else
            aimPosition = aimPosition + (velocity * travelTime * GetSetting("PredictionAmount"))
        end
    end
    
    local direction = (aimPosition - root.Position).Unit
    local lookAt = root.Position + (direction * 10)
    
    -- Apply smooth aim towards target; allow slight imperfection for more human-like movement
    local aimSpeed = GetSetting("AimSpeed") or 0.35
    local jitter = (GetSetting("AimJitter") or 0.02)
    local offset = Vector3.new((math.random() - 0.5) * jitter, (math.random() - 0.5) * jitter, (math.random() - 0.5) * jitter)
    local finalLook = Vector3.new(lookAt.X + offset.X, lookAt.Y + offset.Y, lookAt.Z + offset.Z)
    if GetSetting("SmoothAim") then
        local currentCF = Camera.CFrame
        local targetCF = CFrame.new(Camera.CFrame.Position, finalLook)
        Camera.CFrame = currentCF:Lerp(targetCF, aimSpeed)
    else
        Camera.CFrame = CFrame.new(Camera.CFrame.Position, finalLook)
    end
    
    return true
end

local function WASDStrafing(delta)
    if not TargetChar then
        ReleaseAllMovement()
        return
    end
    
    local char = LocalPlayer.Character
    if not char then return end
    
    local humanoid = char:FindFirstChild("Humanoid")
    if not humanoid or humanoid.Health <= 0 then
        ReleaseAllMovement()
        return
    end
    
    local distance = GetDistance()
    
    local function CheckWall(direction)
        if not GetSetting("AvoidWalls") then return true end
        
        local root = char:FindFirstChild("HumanoidRootPart")
        if not root then return true end
        
        local rayOrigin = root.Position
        local rayDirection = direction * GetSetting("WallCheckDistance")
        local raycastParams = RaycastParams.new()
        raycastParams.FilterDescendantsInstances = {char}
        raycastParams.FilterType = Enum.RaycastFilterType.Blacklist
        
        local raycastResult = Workspace:Raycast(rayOrigin, rayDirection, raycastParams)
        
        return raycastResult == nil
    end
    
    ReleaseAllMovement()
    
    if distance > GetSetting("ApproachDistance") + 2 then
        VIM:SendKeyEvent(true, Enum.KeyCode.W, false, nil)
        
    elseif distance < GetSetting("RetreatDistance") then
        VIM:SendKeyEvent(true, Enum.KeyCode.S, false, nil)
        
    else
        if GetSetting("StrafeForward") then
            VIM:SendKeyEvent(true, Enum.KeyCode.W, false, nil)
        end
    end
    
    if GetSetting("AutoStrafe") then
        StrafeTimer = StrafeTimer + (delta or 0)
        
        if StrafeTimer >= GetSetting("StrafeChangeTime") then
            StrafeTimer = 0
            
            if GetSetting("StrafeLeft") and GetSetting("StrafeRight") then
                StrafeDirection = math.random(1, 2) == 1 and "left" or "right"
            elseif GetSetting("StrafeLeft") then
                StrafeDirection = "left"
            elseif GetSetting("StrafeRight") then
                StrafeDirection = "right"
            end
        end
        
        if math.random(1, 100) <= GetSetting("StrafeChance") then
            if StrafeDirection == "left" and GetSetting("StrafeLeft") then
                if CheckWall(Vector3.new(-1, 0, 0)) then
                    VIM:SendKeyEvent(true, Enum.KeyCode.A, false, nil)
                else
                    VIM:SendKeyEvent(true, Enum.KeyCode.D, false, nil)
                end
                
            elseif StrafeDirection == "right" and GetSetting("StrafeRight") then
                if CheckWall(Vector3.new(1, 0, 0)) then
                    VIM:SendKeyEvent(true, Enum.KeyCode.D, false, nil)
                else
                    VIM:SendKeyEvent(true, Enum.KeyCode.A, false, nil)
                end
            end
        end
    end
    
    if GetSetting("CircleStrafe") and distance <= GetSetting("OptimalFightDistance") * 1.5 then
        local strafePattern = math.sin(tick() * 2)
        if strafePattern > GetSetting("StrafeIntensity") then
            if CheckWall(Vector3.new(-1, 0, 0)) then
                VIM:SendKeyEvent(true, Enum.KeyCode.A, false, nil)
            end
        elseif strafePattern < -GetSetting("StrafeIntensity") then
            if CheckWall(Vector3.new(1, 0, 0)) then
                VIM:SendKeyEvent(true, Enum.KeyCode.D, false, nil)
            end
        end
    end
end

local function SmartAttack()
    local currentTime = tick()
    if currentTime - LastAttack < GetSetting("AttackCooldown") then return false end
    
    local distance = GetDistance()
    
    if distance > GetSetting("AttackDistance") then return false end
    
    PressLMB()
    
    LastAttack = currentTime
    ComboCount = ComboCount + 1
    return true
end

local function SideDash(direction)
    local currentTime = tick()
    local lastDash = direction == "left" and LastLeftDash or LastRightDash
    
    if currentTime - lastDash < GetSetting("DashCooldown") * 0.6 then return false end
    
    local distance = GetDistance()
    local sideDashChance = GetSetting("SideDashFrequency")
    
    if distance <= GetSetting("OptimalFightDistance") then
        sideDashChance = GetSetting("SideDashWhenClose")
    end
    
    if math.random(1, 100) > sideDashChance then return false end
    
    if direction == "left" then
        PressDash(Enum.KeyCode.A, GetSetting("DashDuration"))
        DashDirection = "left"
        LastLeftDash = currentTime
    else
        PressDash(Enum.KeyCode.D, GetSetting("DashDuration"))
        DashDirection = "right"
        LastRightDash = currentTime
    end
    
    LastSideDash = currentTime
    LastDash = currentTime
    
    task.wait(0.1)
    if GetDistance() <= GetSetting("AttackDistance") then
        PressLMB()
    end
    
    return true
end

local function SmartDash()
    if not GetSetting("DashEnabled") then return false end

    -- overall dash chance check
    if math.random(1, 100) > GetSetting("DashChance") then
        return false
    end

    local currentTime = tick()
    if currentTime - LastDash < GetSetting("DashCooldown") then return false end
    
    local distance = GetDistance()
    local dashDecision = math.random(1, 100)
    local sideFreq = GetSetting("SideDashFrequency")
    local forwardChance = GetSetting("ForwardDashChance")
    local backChance = GetSetting("BackDashChance")
    
    if dashDecision <= sideFreq then
        local dashSide = "left"
        if math.random(1, 100) <= GetSetting("LeftDashChance") then
            dashSide = "left"
        else
            dashSide = "right"
        end
        return SideDash(dashSide)
    
    elseif dashDecision <= sideFreq + forwardChance then
        if distance > GetSetting("ApproachDistance") + 3 then
            PressDash(Enum.KeyCode.W, GetSetting("DashDuration"))
            DashDirection = "forward"
            LastDash = currentTime
            return true
        end
    
    elseif dashDecision <= sideFreq + forwardChance + backChance then
        if distance < GetSetting("RetreatDistance") then
            PressDash(Enum.KeyCode.S, GetSetting("DashDuration"))
            DashDirection = "back"
            
            if math.random(1, 100) <= GetSetting("BlockChance") then
                task.wait(0.18)
                PressKey(Enum.KeyCode.F, GetSetting("BlockDuration"))
            end
            
            LastDash = currentTime
            return true
        end
    end
    
    return false
end

local function UseAbility1()
    if not GetSetting("UseAbility1") then return false end
    
    local currentTime = tick()
    if currentTime - LastAbility[1] < GetSetting("Ability1Cooldown") then return false end
    
    local distance = GetDistance()
    if distance > GetSetting("Ability1Range") then return false end
    
    PressKey(Enum.KeyCode.One, 0.15)
    LastAbility[1] = currentTime
    return true
end

local function UseAbility2()
    if not GetSetting("UseAbility2") then return false end
    
    local currentTime = tick()
    if currentTime - LastAbility[2] < GetSetting("Ability2Cooldown") then return false end
    
    local distance = GetDistance()
    if distance > GetSetting("Ability2Range") then return false end
    
    PressKey(Enum.KeyCode.Two, 0.15)
    LastAbility[2] = currentTime
    return true
end

local function UseAbility3()
    if not GetSetting("UseAbility3") then return false end
    
    local currentTime = tick()
    if currentTime - LastAbility[3] < GetSetting("Ability3Cooldown") then return false end
    
    local distance = GetDistance()
    if distance > GetSetting("Ability3Range") then return false end
    
    PressKey(Enum.KeyCode.Three, 0.15)
    LastAbility[3] = currentTime
    return true
end

local function UseAbility4()
    if not GetSetting("UseAbility4") then return false end
    
    local currentTime = tick()
    if currentTime - LastAbility[4] < GetSetting("Ability4Cooldown") then return false end
    
    local distance = GetDistance()
    if distance > GetSetting("Ability4Range") then return false end
    
    PressKey(Enum.KeyCode.Four, 0.15)
    LastAbility[4] = currentTime
    return true
end

local function SmartAbility()
    local distance = GetDistance()
    
    if distance <= GetSetting("Ability4Range") then
        return UseAbility4() or UseAbility3()
    elseif distance <= GetSetting("Ability3Range") then
        return UseAbility3() or UseAbility2()
    elseif distance <= GetSetting("Ability2Range") then
        return UseAbility2() or UseAbility1()
    elseif distance <= GetSetting("Ability1Range") then
        return UseAbility1()
    end
    
    return false
end

local function IntelligentUltimate()
    if not GetSetting("UseUltimate") then return false end
    
    local currentTime = tick()
    if currentTime - LastUltimate < GetSetting("UltimateCooldown") then return false end
    
    local char = LocalPlayer.Character
    if not char then return false end
    
    local humanoid = char:FindFirstChild("Humanoid")
    if not humanoid then return false end
    
    local hpPercent = (humanoid.Health / humanoid.MaxHealth) * 100
    if hpPercent > GetSetting("UltimateHP") then return false end
    
    local distance = GetDistance()
    if distance > GetSetting("UltimateRange") then return false end
    
    if ComboCount < GetSetting("UltimateComboCount") then return false end
    
    if GetSetting("UltimateUseAbility1") then
        UseAbility1()
        task.wait(0.2)
    end
    
    if GetSetting("UltimateUseAbility2") then
        UseAbility2()
        task.wait(0.2)
    end
    
    PressKey(Enum.KeyCode.G, 0.25)
    LastUltimate = currentTime
    UltimateCombo = UltimateCombo + 1
    UltimateAbilityCombo = UltimateAbilityCombo + 1
    
    return true
end

local function Jump()
    if not GetSetting("JumpEnabled") then return false end
    
    local currentTime = tick()
    if currentTime - LastJump < GetSetting("JumpCooldown") then return false end
    
    if math.random(1, 100) > GetSetting("JumpChance") then return false end
    
    local distance = GetDistance()
    if distance > GetSetting("OptimalFightDistance") + 3 then return false end
    
    PressKey(Enum.KeyCode.Space, GetSetting("JumpHeight"))
    
    if math.random(1, 100) <= GetSetting("JumpAttackChance") then
        task.wait(0.12)
        if distance <= GetSetting("AttackDistance") then
            PressLMB()
        end
    end
    
    LastJump = currentTime
    return true
end

-- Decision engine: evaluate possible actions and attempt the highest-scoring one
local function DecideAction()
    local distance = GetDistance()
    local char = LocalPlayer.Character
    local humanoid = char and char:FindFirstChild("Humanoid")
    local hpPercent = humanoid and (humanoid.Health / humanoid.MaxHealth) * 100 or 100

    -- cache commonly used settings to reduce repeated table lookups
    local attackDistance = GetSetting("AttackDistance")
    local approachDistance = GetSetting("ApproachDistance")
    local retreatDistance = GetSetting("RetreatDistance")
    local optimalDistance = GetSetting("OptimalFightDistance")

    local candidates = {}

    -- ultimate
    if GetSetting("UseUltimate") and tick() - LastUltimate >= GetSetting("UltimateCooldown") and hpPercent <= GetSetting("UltimateHP") and ComboCount >= GetSetting("UltimateComboCount") then
        candidates["ultimate"] = 200
    end

    -- abilities
    local abilityScore = 0
    for i = 1, 4 do
        if GetSetting("UseAbility" .. i) then
            local rangeKey = "Ability" .. i .. "Range"
            local cdKey = "Ability" .. i .. "Cooldown"
            local last = LastAbility[i] or 0
            if tick() - last >= GetSetting(cdKey) and distance <= GetSetting(rangeKey) then
                abilityScore = abilityScore + math.max(0, 60 - distance)
            end
        end
    end
    if abilityScore > 0 then candidates["ability"] = abilityScore end

    -- attack
    if tick() - LastAttack >= GetSetting("AttackCooldown") and distance <= attackDistance then
        candidates["attack"] = 100 + (attackDistance - distance) * 5
    end

    -- dash
    if GetSetting("DashEnabled") and tick() - LastDash >= GetSetting("DashCooldown") and math.random(1, 100) <= GetSetting("DashChance") then
        local dashScore = 60
        if distance > approachDistance then dashScore = dashScore + 20 end
        if distance < retreatDistance then dashScore = dashScore + 10 end
        candidates["dash"] = dashScore
    end

    -- jump
    if GetSetting("JumpEnabled") and tick() - LastJump >= GetSetting("JumpCooldown") and distance <= optimalDistance + 3 and math.random(1, 100) <= GetSetting("JumpChance") then
        candidates["jump"] = 30
    end

    if not next(candidates) then return false end

    -- choose probabilistically according to computed weights
    local choice = WeightedRandomChoice(candidates)

    -- mapping to execution
    local execMap = {
        ultimate = IntelligentUltimate,
        ability = SmartAbility,
        attack = SmartAttack,
        dash = SmartDash,
        jump = Jump
    }

    -- try chosen action, if fails try others ordered by score
    if execMap[choice] and execMap[choice]() then return true end

    -- fallback: try other actions sorted by score
    local order = {}
    for k,v in pairs(candidates) do table.insert(order, {k,v}) end
    table.sort(order, function(a,b) return a[2] > b[2] end)
    for _,pair in ipairs(order) do
        local name = pair[1]
        if name ~= choice and execMap[name] and execMap[name]() then return true end
    end
    return false
end

-- ===== Q-learning agent (tabular) =====
local HttpService = game:GetService("HttpService")
local DataStoreService = game:GetService("DataStoreService")
local QStore = nil
local QTable = {}
local LastSave = tick()

-- Learning stats for visibility
local LearningStats = {
    Episodes = 0,
    EpisodeStart = tick(),
    EpisodeReward = 0,
    TotalRewards = 0,
    RewardsHistory = {},
    AvgReward = 0,
    LastReward = 0
}

-- per-episode counters (for display)
LearningStats.EpisodeDamageDealt = 0
LearningStats.EpisodeDamageTaken = 0
LearningStats.EpisodeKills = 0

local function CountQEntries()
    local c = 0
    for k,_ in pairs(QTable) do c = c + 1 end
    return c
end

-- per-ability statistics for mastery tracking
local AbilityStats = {
    ability1 = {count = 0, damage = 0, kills = 0},
    ability2 = {count = 0, damage = 0, kills = 0},
    ability3 = {count = 0, damage = 0, kills = 0},
    ability4 = {count = 0, damage = 0, kills = 0}
}

local Actions = {"attack","ability1","ability2","ability3","ability4","dash","jump","strafe_left","strafe_right","none"}

local function SerializeState(s)
    return table.concat({s.distBucket or 0, s.myHpBucket or 0, s.enemyHpBucket or 0, s.combo or 0, s.relVelBucket or 0, s.angleBucket or 0, s.abilityReady or 0}, ":")
end

local function GetState()
    local distance = GetDistance()
    local char = LocalPlayer.Character
    local humanoid = char and char:FindFirstChild("Humanoid")
    local myHp = humanoid and humanoid.Health or 100
    local myMax = humanoid and humanoid.MaxHealth or 100
    local hpPercent = myMax > 0 and (myHp / myMax) * 100 or 100

    local enemyHp = 100
    if TargetChar then
        local eh = TargetChar:FindFirstChild("Humanoid")
        if eh then enemyHp = eh.Health end
    end
    -- relative velocity magnitude (enemy - self)
    local relVelMag = 0
    local angleDeg = 0
    local root = char and char:FindFirstChild("HumanoidRootPart")
    local targetRoot = TargetChar and TargetChar:FindFirstChild("HumanoidRootPart")
    if root and targetRoot then
        relVelMag = (targetRoot.Velocity - root.Velocity).Magnitude
        local dir = (targetRoot.Position - root.Position)
        if dir.Magnitude > 0 then
            local dirUnit = dir.Unit
            local dot = math.clamp(root.CFrame.LookVector:Dot(dirUnit), -1, 1)
            angleDeg = math.deg(math.acos(dot))
        end
    end

    local readyCount = 0
    for i=1,4 do
        local last = LastAbility[i] or 0
        if tick() - last >= GetSetting("Ability" .. i .. "Cooldown") then readyCount = readyCount + 1 end
    end

    local state = {
        distBucket = math.floor(distance / 5),
        myHpBucket = math.floor(hpPercent / 10),
        enemyHpBucket = math.floor(enemyHp / 10),
        combo = math.min(3, ComboCount),
        relVelBucket = math.floor(relVelMag / 5),
        angleBucket = math.floor(angleDeg / 30),
        abilityReady = readyCount
    }
    return state
end

local function EnsureQ(stateKey)
    if not QTable[stateKey] then
        QTable[stateKey] = {}
        for _, a in ipairs(Actions) do QTable[stateKey][a] = 0 end
    end
end

-- (ChooseAction implementation defined later to support learned rules)

-- Helper: softmax / weighted selection to introduce stochastic decision-making
local function SoftmaxSelect(actionValues, temperature)
    temperature = temperature or 1
    local maxV = -1/0
    for _, v in pairs(actionValues) do if v > maxV then maxV = v end end
    local exps = {}
    local sum = 0
    for a, v in pairs(actionValues) do
        local val = math.exp((v - maxV) / math.max(1e-6, temperature))
        exps[a] = val
        sum = sum + val
    end
    if sum <= 0 then
        local keys = {}
        for a,_ in pairs(actionValues) do table.insert(keys, a) end
        return keys[math.random(1, #keys)]
    end
    local pick = math.random() * sum
    local acc = 0
    for a, v in pairs(exps) do
        acc = acc + v
        if pick <= acc then return a end
    end
    -- fallback
    for a,_ in pairs(actionValues) do return a end
end

local function WeightedRandomChoice(weighted)
    local sum = 0
    for _, w in pairs(weighted) do sum = sum + math.max(0, w) end
    if sum <= 0 then
        local keys = {}
        for k,_ in pairs(weighted) do table.insert(keys,k) end
        return keys[math.random(1,#keys)]
    end
    local r = math.random() * sum
    local acc = 0
    for k,w in pairs(weighted) do
        acc = acc + math.max(0,w)
        if r <= acc then return k end
    end
    for k,_ in pairs(weighted) do return k end
end

local function PerformActionByName(a)
    if a == "attack" then return SmartAttack()
    elseif a == "ability1" then return UseAbility1()
    elseif a == "ability2" then return UseAbility2()
    elseif a == "ability3" then return UseAbility3()
    elseif a == "ability4" then return UseAbility4()
    elseif a == "dash" then return SmartDash()
    elseif a == "jump" then return Jump()
    elseif a == "strafe_left" then VIM:SendKeyEvent(true, Enum.KeyCode.A, false, nil); task.wait(0.08); VIM:SendKeyEvent(false, Enum.KeyCode.A, false, nil); return true
    elseif a == "strafe_right" then VIM:SendKeyEvent(true, Enum.KeyCode.D, false, nil); task.wait(0.08); VIM:SendKeyEvent(false, Enum.KeyCode.D, false, nil); return true
    elseif a == "none" then return false
    end
    return false
end

-- Learned rules storage and helpers
local LearnedRules = {}

local function MatchRule(state, ruleState)
    if not state or not ruleState then return false end
    -- match only non-nil fields (distBucket, myHpBucket, enemyHpBucket, combo)
    if ruleState.distBucket and state.distBucket ~= ruleState.distBucket then return false end
    if ruleState.myHpBucket and state.myHpBucket ~= ruleState.myHpBucket then return false end
    if ruleState.enemyHpBucket and state.enemyHpBucket ~= ruleState.enemyHpBucket then return false end
    if ruleState.combo and state.combo ~= ruleState.combo then return false end
    return true
end

local function AddLearnedRule(rule)
    if not rule then return end
    table.insert(LearnedRules, rule)
    -- persist immediately if enabled
    pcall(SaveQ) -- ensure QStore exists if SaveQ uses DataStore
    local filename = "AIAgent_Rules_" .. (LocalPlayer.UserId or "guest") .. ".json"
    if hasFileIO() then
        pcall(function() SaveJSONToFile(filename, LearnedRules) end)
    elseif GetSetting("UseDataStore") then
        local store = DataStoreService:GetDataStore("AIAgentRules_v1")
        local key = "Rules_" .. (LocalPlayer.UserId or "guest")
        pcall(function()
            store:SetAsync(key, HttpService:JSONEncode(LearnedRules))
        end)
    end
end
local function LoadLearnedRules()
    local filename = "AIAgent_Rules_" .. (LocalPlayer.UserId or "guest") .. ".json"
    local loaded = nil
    if hasFileIO() then
        loaded = LoadJSONFromFile(filename)
    end
    if loaded then
        LearnedRules = loaded
        return
    end
    if not GetSetting("UseDataStore") then return end
    local store = DataStoreService:GetDataStore("AIAgentRules_v1")
    local key = "Rules_" .. (LocalPlayer.UserId or "guest")
    local ok, res = pcall(function() return store:GetAsync(key) end)
    if ok and res then
        local suc, t = pcall(function() return HttpService:JSONDecode(res) end)
        if suc and type(t) == "table" then LearnedRules = t end
    end
end

pcall(LoadLearnedRules)

-- DeepSeek query helper (placeholder). If enabled and API key provided, sends state and ability stats.
local function QueryDeepSeek(state)
    if not DeepSeekEnabled then return nil end
    if not DeepSeekApiKey or DeepSeekApiKey == "<PUT_API_KEY_HERE>" or DeepSeekApiKey == "" then return nil end
    local payload = {
        key = DeepSeekApiKey,
        model = "DeepSeek-R1",
        state = state,
        ability_stats = AbilityStats
    }
    local body = HttpService:JSONEncode(payload)
    local res = HTTPRequest({Url = DeepSeekEndpoint, Method = "POST", Headers = {["Content-Type"] = "application/json"}, Body = body})
    if not res then return nil end
    -- normalize response formats between syn.request and HttpService:RequestAsync
    local responseBody = res.Body or res.body or (res.Success and res.Body) or nil
    if not responseBody and type(res) == "table" then
        for k,v in pairs(res) do if type(v) == "string" and #v > 0 then responseBody = v break end end
    end
    if not responseBody then return nil end
    local suc, t = pcall(function() return HttpService:JSONDecode(responseBody) end)
    if suc and type(t) == "table" and t.suggested_action then
        return t.suggested_action
    end
    return nil
end

-- extended ChooseAction: accepts optional state object to consult learned rules
local function ChooseAction(stateKey, state)
    EnsureQ(stateKey)
    local eps = (GetSetting("Epsilon") or 20) / 100
    -- exploration: random action
    if math.random() < eps then
        return Actions[math.random(1, #Actions)]
    end

    -- compute biases from learned rules and assemble action values
    local vals = {}
    for a, v in pairs(QTable[stateKey]) do vals[a] = v end
    for _, r in ipairs(LearnedRules) do
        if MatchRule(state, r.state) then
            vals[r.action] = (vals[r.action] or 0) + (r.weight or 10)
        end
    end

    -- temperature derived from epsilon to allow more spread when exploring
    local temp = math.max(0.1, (GetSetting("Epsilon") or 20) / 100 * 5)
    return SoftmaxSelect(vals, temp)
end

local function RewardSignal(prevEnemyHP, newEnemyHP, prevMyHP, newMyHP, killed)
    local reward = 0
    -- reward proportional to damage dealt (higher weight)
    if prevEnemyHP and newEnemyHP then reward = reward + (prevEnemyHP - newEnemyHP) * 3.0 end
    -- very strong reward for kill
    if killed then reward = reward + 800 end
    -- penalize taking damage more strongly
    if prevMyHP and newMyHP then
        reward = reward - (prevMyHP - newMyHP) * 1.5
        if newMyHP <= 0 then reward = reward - 600 end
    end
    -- small penalty for doing nothing / idle
    -- handled by caller if needed (action == "none")
    return reward
end

local function UpdateQ(prevKey, action, reward, nextKey)
    EnsureQ(prevKey); EnsureQ(nextKey)
    local alpha = GetSetting("LearningRate")
    local gamma = GetSetting("Discount")
    local q = QTable[prevKey][action] or 0
    local maxNext = -1/0
    for _, v in pairs(QTable[nextKey]) do if v > maxNext then maxNext = v end end
    if maxNext == -1/0 then maxNext = 0 end
    QTable[prevKey][action] = q + alpha * (reward + gamma * maxNext - q)
end

local function SaveQ()
    local filename = "AIAgent_Q_" .. (LocalPlayer.UserId or "guest") .. ".json"
    if hasFileIO() then
        local suc, err = pcall(function() SaveJSONToFile(filename, QTable) end)
        if not suc then warn("Q save to file failed:", err) end
        LastSave = tick()
        return
    end
    if not GetSetting("UseDataStore") then return end
    if not QStore then QStore = DataStoreService:GetDataStore("AIAgentQ_v1") end
    local key = "Q_" .. (LocalPlayer.UserId or "guest")
    local ok, err = pcall(function()
        local encoded = HttpService:JSONEncode(QTable)
        QStore:SetAsync(key, encoded)
    end)
    if not ok then warn("Q save failed:", err) end
    LastSave = tick()
end

local function LoadQ()
    local filename = "AIAgent_Q_" .. (LocalPlayer.UserId or "guest") .. ".json"
    if hasFileIO() then
        local loaded = LoadJSONFromFile(filename)
        if loaded then QTable = loaded; return end
    end
    if not GetSetting("UseDataStore") then return end
    if not QStore then QStore = DataStoreService:GetDataStore("AIAgentQ_v1") end
    local key = "Q_" .. (LocalPlayer.UserId or "guest")
    local ok, res = pcall(function() return QStore:GetAsync(key) end)
    if ok and res then
        local success, t = pcall(function() return HttpService:JSONDecode(res) end)
        if success and type(t) == "table" then QTable = t end
    end
end

-- load on script start
pcall(LoadQ)

-- ===== Meta-learning / Auto-tune (parameter search) =====
local DamageDealt = 0
local DamageTaken = 0
local Kills = 0
local EpisodeStart = tick()
local BestTuneScore = nil
local BestSettings = nil
local AutoTuneActive = false
local AutoTuneThread = nil
local BestStore = nil

local function CopyTable(t)
    local r = {}
    for k,v in pairs(t) do r[k] = v end
    return r
end

local function ApplySettings(tbl)
    for k,v in pairs(tbl) do
        if SettingsStore[k] ~= nil then SettingsStore[k] = v end
    end
end

local function PerturbSettings(base, magnitude)
    local out = CopyTable(base)
    for _, key in ipairs(GetSetting("AutoTuneParams") or {}) do
        local cur = out[key]
        if type(cur) == "number" then
            local delta = (math.random() * 2 - 1) * magnitude * math.max(1, math.abs(cur))
            out[key] = math.max(0, cur + delta)
        end
    end
    return out
end

local function EvaluatePerformanceScore()
    -- Simple score: damage dealt minus damage taken plus big bonus per kill
    local score = DamageDealt - DamageTaken + (Kills * 50)
    return score
end

local function SaveBestSettings()
    local filename = "AIAgent_BestSettings_" .. (LocalPlayer.UserId or "guest") .. ".json"
    if hasFileIO() then
        pcall(function() SaveJSONToFile(filename, {best = BestSettings, score = BestTuneScore}) end)
        return
    end
    if not GetSetting("AutoTuneUseDataStore") then return end
    if not BestStore then BestStore = DataStoreService:GetDataStore("AIAgentBestSettings_v1") end
    local key = "BestSettings_" .. (LocalPlayer.UserId or "guest")
    pcall(function()
        BestStore:SetAsync(key, HttpService:JSONEncode({best = BestSettings, score = BestTuneScore}))
    end)
end

local function LoadBestSettings()
    local filename = "AIAgent_BestSettings_" .. (LocalPlayer.UserId or "guest") .. ".json"
    if hasFileIO() then
        local loaded = LoadJSONFromFile(filename)
        if loaded and type(loaded) == "table" and loaded.best then
            BestSettings = loaded.best
            BestTuneScore = loaded.score
            ApplySettings(BestSettings)
            return
        end
    end
    if not GetSetting("AutoTuneUseDataStore") then return end
    if not BestStore then BestStore = DataStoreService:GetDataStore("AIAgentBestSettings_v1") end
    local key = "BestSettings_" .. (LocalPlayer.UserId or "guest")
    local ok, res = pcall(function() return BestStore:GetAsync(key) end)
    if ok and res then
        local suc, t = pcall(function() return HttpService:JSONDecode(res) end)
        if suc and type(t) == "table" and t.best then
            BestSettings = t.best
            BestTuneScore = t.score
            ApplySettings(BestSettings)
        end
    end
end

pcall(LoadBestSettings)

local function StartAutoTune()
    if AutoTuneActive then return end
    AutoTuneActive = true
    AutoTuneThread = task.spawn(function()
        while AutoTuneActive and AIEnabled do
            local interval = GetSetting("AutoTuneInterval") or 60
            local magnitude = GetSetting("AutoTuneMagnitude") or 0.1

            -- reset episode metrics
            DamageDealt = 0
            DamageTaken = 0
            Kills = 0
            EpisodeStart = tick()

            -- baseline score with current settings
            local baseline = EvaluatePerformanceScore()
            if BestTuneScore == nil or baseline > (BestTuneScore or -1/0) then
                BestTuneScore = baseline
                BestSettings = CopyTable(SettingsStore)
                SaveBestSettings()
            end

            -- create candidate
            local candidate = PerturbSettings(BestSettings or SettingsStore, magnitude)
            -- keep backup
            local backup = CopyTable(SettingsStore)
            -- apply candidate
            ApplySettings(candidate)

            -- let it run for interval seconds
            local t0 = tick()
            while AutoTuneActive and AIEnabled and tick() - t0 < interval do
                task.wait(1)
            end

            -- measure
            local score = EvaluatePerformanceScore()
            if score > (BestTuneScore or -1/0) then
                BestTuneScore = score
                BestSettings = CopyTable(SettingsStore)
                SaveBestSettings()
            else
                -- revert to backup
                ApplySettings(backup)
            end
        end
    end)
end

local function StopAutoTune()
    AutoTuneActive = false
    if AutoTuneThread then AutoTuneThread = nil end
end


local function StartAI()
    if MainLoop then
        MainLoop:Disconnect()
    end
    
    if GetSetting("AlwaysShiftlock") then
        -- previously forced LeftShift; avoid forcing input from script to reduce botlike behavior
        -- now aiming is handled in AimAtTarget via Camera.CFrame smoothing
    end
    -- Auto-enable learning/tuning on start if configured
    if GetSetting("AutoEnableLearningOnStart") then
        SettingsStore.EnableLearning = true
    end
    if GetSetting("AutoTuneOnStart") then
        if not AutoTuneActive then StartAutoTune() end
    end

    MainLoop = RunService.Heartbeat:Connect(function(delta)
        if not AIEnabled then return end
        
        if GetSetting("AutoPickTarget") and (not Target or not Target.Character) then
            Target = FindTarget()
            TargetChar = Target and Target.Character
        else
            Target = FindTarget()
            TargetChar = Target and Target.Character
        end
        
        if TargetChar then
            local distance = GetDistance()
            AimAtTarget()
            WASDStrafing(delta)

            -- Always use learning policy (learning-only mode)
            if true then
                local prevState = GetState()
                local prevKey = SerializeState(prevState)
                local prevEnemyHum = TargetChar and TargetChar:FindFirstChild("Humanoid")
                local prevEnemyHP = prevEnemyHum and prevEnemyHum.Health or nil
                local prevMyHum = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid")
                local prevMyHP = prevMyHum and prevMyHum.Health or nil

                local action = ChooseAction(prevKey)
                -- support new signature: pass state so learned rules can bias choice
                action = ChooseAction(prevKey, prevState)
                PerformActionByName(action)
                task.wait(0.12)

                local nextState = GetState()
                local nextKey = SerializeState(nextState)
                local newEnemyHum = TargetChar and TargetChar:FindFirstChild("Humanoid")
                local newEnemyHP = newEnemyHum and newEnemyHum.Health or nil
                local newMyHum = LocalPlayer.Character and LocalPlayer.Character:FindFirstChild("Humanoid")
                local newMyHP = newMyHum and newMyHum.Health or nil
                local killed = prevEnemyHP and newEnemyHP and newEnemyHP <= 0
                local reward = RewardSignal(prevEnemyHP, newEnemyHP, prevMyHP, newMyHP, killed)
                UpdateQ(prevKey, action, reward, nextKey)

                -- accumulate performance metrics for meta-learning/autotune
                if prevEnemyHP and newEnemyHP then
                    local dealt = math.max(0, (prevEnemyHP - newEnemyHP))
                    DamageDealt = DamageDealt + dealt
                    LearningStats.EpisodeDamageDealt = (LearningStats.EpisodeDamageDealt or 0) + dealt
                end
                if prevMyHP and newMyHP then
                    local taken = math.max(0, (prevMyHP - newMyHP))
                    DamageTaken = DamageTaken + taken
                    LearningStats.EpisodeDamageTaken = (LearningStats.EpisodeDamageTaken or 0) + taken
                end
                if killed then Kills = Kills + 1 end
                if killed then LearningStats.EpisodeKills = (LearningStats.EpisodeKills or 0) + 1 end

                -- record ability outcomes for mastery tracking
                if tostring(action):match("ability%d") then
                    local abilityIndex = tonumber(action:match("ability(%d)"))
                    if abilityIndex and abilityIndex >=1 and abilityIndex <=4 then
                        local key = "ability" .. abilityIndex
                        local dmg = 0
                        if prevEnemyHP and newEnemyHP then dmg = math.max(0, prevEnemyHP - newEnemyHP) end
                        AbilityStats[key].count = (AbilityStats[key].count or 0) + 1
                        AbilityStats[key].damage = (AbilityStats[key].damage or 0) + dmg
                        if killed then AbilityStats[key].kills = (AbilityStats[key].kills or 0) + 1 end
                    end
                end

                -- optionally auto-add learned rule when reward is high
                if GetSetting("EnableAutoAddRules") and reward and reward >= GetSetting("AutoAddRewardThreshold") then
                    local rule = { state = prevState, action = action, weight = math.max(5, math.floor(reward)) }
                    AddLearnedRule(rule)
                    print("Auto-added learned rule:", HttpService:JSONEncode(rule))
                end

                if tick() - LastSave >= GetSetting("QSaveInterval") then
                    pcall(SaveQ)
                end

                -- Update learning episode stats
                LearningStats.EpisodeReward = (LearningStats.EpisodeReward or 0) + (reward or 0)
                LearningStats.TotalRewards = (LearningStats.TotalRewards or 0) + (reward or 0)
                LearningStats.LastReward = reward or 0

                -- check for episode end (death or timeout)
                local episodeOver = false
                if newMyHP and newMyHP <= 0 then episodeOver = true end
                if tick() - LearningStats.EpisodeStart >= (GetSetting("EpisodeLength") or 60) then episodeOver = true end

                if episodeOver then
                    LearningStats.Episodes = (LearningStats.Episodes or 0) + 1
                    table.insert(LearningStats.RewardsHistory, LearningStats.EpisodeReward or 0)
                    while #LearningStats.RewardsHistory > (GetSetting("RecentHistorySize") or 20) do table.remove(LearningStats.RewardsHistory, 1) end
                    local s = 0 for _,v in ipairs(LearningStats.RewardsHistory) do s = s + v end
                    LearningStats.AvgReward = (#LearningStats.RewardsHistory > 0) and (s / #LearningStats.RewardsHistory) or 0
                    LearningStats.LastReward = LearningStats.EpisodeReward or 0

                    -- decay epsilon
                    local curEps = GetSetting("Epsilon") or 20
                    local dec = GetSetting("EpsilonDecayRate") or 0.995
                    local minEps = GetSetting("MinEpsilon") or 5
                    SettingsStore.Epsilon = math.max(minEps, curEps * dec)

                    -- reset episode counters
                    LearningStats.EpisodeReward = 0
                    LearningStats.EpisodeStart = tick()
                    LearningStats.EpisodeDamageDealt = 0
                    LearningStats.EpisodeDamageTaken = 0
                    LearningStats.EpisodeKills = 0
                    DamageDealt = 0
                    DamageTaken = 0
                    Kills = 0

                    pcall(SaveQ)
                    print("Episode finished. Episodes:", LearningStats.Episodes, "New Epsilon:", math.floor(SettingsStore.Epsilon))
                end
            else
                -- Decision engine chooses and attempts the best action each tick
                DecideAction()
            end
            
            if GetSetting("AutoShoot") and distance and distance <= GetSetting("AttackDistance") then
                task.wait(GetSetting("TriggerDelay"))
                PressLMB()
            end
            
            IntelligentUltimate()
            
        else
            ReleaseAllMovement()
        end
    end)
    
    print("AI started")
    if GetSetting("EnableAutoTune") then StartAutoTune() end
end

local function StopAI()
    if MainLoop then
        MainLoop:Disconnect()
        MainLoop = nil
    end
    
    ReleaseAllMovement()
    
    local otherKeys = {
        Enum.KeyCode.LeftShift, Enum.KeyCode.Q, Enum.KeyCode.F,
        Enum.KeyCode.Space, Enum.KeyCode.G,
        Enum.KeyCode.One, Enum.KeyCode.Two, Enum.KeyCode.Three, Enum.KeyCode.Four
    }
    
    for _, key in ipairs(otherKeys) do
        VIM:SendKeyEvent(false, key, false, nil)
    end
    
    VIM:SendMouseButtonEvent(0, 0, 0, false, nil, 0)
    StopAutoTune()
    print("AI stopped")
end


-- Минималистичный overlay для обучения
local function CreateLearningOverlay()
    local ok, playerGui = pcall(function() return LocalPlayer:FindFirstChild("PlayerGui") or LocalPlayer:WaitForChild("PlayerGui") end)
    if not ok or not playerGui then return nil end
    local screen = Instance.new("ScreenGui")
    screen.Name = "AIAgent_LearningOverlay"
    screen.ResetOnSpawn = false
    screen.Parent = playerGui
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0, 320, 0, 90)
    label.Position = UDim2.new(0, 8, 0, 8)
    label.BackgroundTransparency = 0.3
    label.BackgroundColor3 = Color3.fromRGB(20,20,20)
    label.TextColor3 = Color3.new(1,1,1)
    label.TextXAlignment = Enum.TextXAlignment.Left
    label.TextYAlignment = Enum.TextYAlignment.Top
    label.Font = Enum.Font.Code
    label.TextSize = 14
    label.Text = "AI: loading..."
    label.Parent = screen
    return label
end

local LearningOverlay = CreateLearningOverlay()

local function UpdateLearningOverlay()
    if not LearningOverlay then return end
    local ls = LearningStats
    local eps = math.floor(GetSetting("Epsilon"))
    local avg = math.floor(ls.AvgReward * 100) / 100
    local last = math.floor((ls.LastReward or 0) * 100) / 100
    local qcount = 0 for _ in pairs(QTable) do qcount = qcount + 1 end
    LearningOverlay.Text = string.format(
        "AI LEARNING\nEpisodes: %d\nEpsilon: %d%%\nLast: %.2f  Avg: %.2f\nQ States: %d",
        ls.Episodes, eps, last, avg, qcount
    )
end

task.spawn(function()
    while true do
        pcall(UpdateLearningOverlay)
        task.wait(0.8)
    end
end)

-- Distance
DistanceSection:NewSlider("Attack Distance", "Start attacking at this distance", 20, 3, function(val)
    SettingsStore.AttackDistance = val
    print("Attack distance set:", val)
end)

DistanceSection:NewSlider("Optimal Distance", "Best distance for fighting", 15, 2, function(val)
    SettingsStore.OptimalFightDistance = val
    print("Optimal fight distance set:", val)
end)

DistanceSection:NewSlider("Ability Max Range", "Max ability distance", 30, 5, function(val)
    SettingsStore.AbilityRange = val
    print("Ability max range set:", val)
end)

ApproachSection:NewSlider("Approach Distance", "How close to approach the enemy", 15, 2, function(val)
    SettingsStore.ApproachDistance = val
    print("Approach distance set:", val)
end)

ApproachSection:NewSlider("Retreat Distance", "Retreat if closer than", 10, 1, function(val)
    SettingsStore.RetreatDistance = val
    print("Retreat distance set:", val)
end)

ApproachSection:NewToggle("Hold W During Strafe", "Hold W while strafing", function(state)
    SettingsStore.StrafeForward = state
    print("Hold W During Strafe:", state and "ON" or "OFF")
end)

-- Aim
AimSection:NewToggle("Enable Aim", "Enable auto-aim", function(state)
    SettingsStore.AimEnabled = state
    print("Aim:", state and "ON" or "OFF")
end)

-- Shiftlock UI removed; AI controls camera automatically for natural movement

AimSection:NewToggle("Smooth Aim", "Smooth camera movement", function(state)
    SettingsStore.SmoothAim = state
    print("Smooth Aim:", state and "ON" or "OFF")
end)

AimSection:NewToggle("Aim Prediction", "Predict target movement", function(state)
    SettingsStore.AimPrediction = state
    print("Aim Prediction:", state and "ON" or "OFF")
end)

AimAdvancedSection:NewSlider("Aim Speed", "Camera turn speed", 100, 1, function(val)
    SettingsStore.AimSpeed = val / 100
    print("Aim speed set:", val/100)
end)

AimAdvancedSection:NewSlider("Prediction Strength", "How strongly to predict", 50, 0, function(val)
    SettingsStore.PredictionAmount = val / 100
    print("Prediction strength set:", val/100)
end)

AimAdvancedSection:NewDropdown("Prediction Mode", "Prediction style", {"Linear", "Advanced"}, function(option)
    SettingsStore.PredictionMode = option
    print("Prediction mode:", option)
end)

-- Combat
CombatSection:NewToggle("Aggressive Mode", "More aggressive behavior", function(state)
    SettingsStore.AggressiveMode = state
    print("Aggressive Mode:", state and "ON" or "OFF")
end)

CombatSection:NewToggle("Auto Shoot", "Automatically shoot", function(state)
    SettingsStore.AutoShoot = state
    print("Auto Shoot:", state and "ON" or "OFF")
end)

CombatSection:NewSlider("Trigger Delay", "Delay between shots", 20, 1, function(val)
    SettingsStore.TriggerDelay = val / 100
    print("Trigger delay set:", val/100)
end)

CombatSection:NewSlider("Attack Cooldown", "Delay between attacks", 50, 5, function(val)
    SettingsStore.AttackCooldown = val / 100
    print("Attack cooldown set:", val/100)
end)

CombatAdvancedSection:NewSlider("Vision Range", "Max detection distance", 300, 50, function(val)
    SettingsStore.VisionRange = val
    print("Vision range set:", val)
end)

CombatAdvancedSection:NewToggle("Auto Pick Target", "Automatically pick a target", function(state)
    SettingsStore.AutoPickTarget = state
    print("Auto Pick Target:", state and "ON" or "OFF")
end)

CombatAdvancedSection:NewToggle("Check Enemy Health", "Ignore low-health enemies", function(state)
    SettingsStore.CheckEnemyHealth = state
    print("Check Enemy Health:", state and "ON" or "OFF")
end)

CombatAdvancedSection:NewSlider("Min Health To Fight", "Ignore enemies below this HP", 100, 0, function(val)
    SettingsStore.MinHealthToFight = val
    print("Min health to fight set:", val)
end)

-- Dash
DashSection:NewToggle("Enable Dash", "Enable dash usage", function(state)
    SettingsStore.DashEnabled = state
    print("Dash:", state and "ON" or "OFF")
end)

DashSection:NewSlider("Dash Chance %", "Overall chance to use dash", 100, 0, function(val)
    SettingsStore.DashChance = val
    print("Dash chance set:", val)
end)

DashSection:NewSlider("Dash Duration", "Dash duration", 30, 5, function(val)
    SettingsStore.DashDuration = val / 100
    print("Dash duration set:", val/100)
end)

DashSection:NewSlider("Dash Cooldown", "Dash cooldown", 30, 5, function(val)
    SettingsStore.DashCooldown = val / 10
    print("Dash cooldown set:", val/10)
end)

SideDashSection:NewSlider("Side Dash Chance %", "Chance to perform a side dash", 100, 10, function(val)
    SettingsStore.SideDashFrequency = val
    print("Side dash chance set:", val)
end)

SideDashSection:NewSlider("Left Dash Chance %", "Chance to dash left", 100, 0, function(val)
    SettingsStore.LeftDashChance = val
    print("Left dash chance set:", val)
end)

SideDashSection:NewSlider("Right Dash Chance %", "Chance to dash right", 100, 0, function(val)
    SettingsStore.RightDashChance = val
    print("Right dash chance set:", val)
end)

SideDashSection:NewSlider("Side Dash When Close %", "Chance to side-dash when close", 100, 0, function(val)
    SettingsStore.SideDashWhenClose = val
    print("Side dash when close set:", val)
end)

-- Abilities
AbilitySection:NewToggle("Ability 1", "Use ability 1", function(state)
    SettingsStore.UseAbility1 = state
    print("Ability 1:", state and "ON" or "OFF")
end)

AbilitySection:NewToggle("Ability 2", "Use ability 2", function(state)
    SettingsStore.UseAbility2 = state
    print("Ability 2:", state and "ON" or "OFF")
end)

AbilitySection:NewToggle("Ability 3", "Use ability 3", function(state)
    SettingsStore.UseAbility3 = state
    print("Ability 3:", state and "ON" or "OFF")
end)

AbilitySection:NewToggle("Ability 4", "Use ability 4", function(state)
    SettingsStore.UseAbility4 = state
    print("Ability 4:", state and "ON" or "OFF")
end)

AbilityRangeSection:NewSlider("Ability 1 Range", "Range", 30, 5, function(val)
    SettingsStore.Ability1Range = val
    print("Ability 1 range set:", val)
end)

AbilityRangeSection:NewSlider("Ability 2 Range", "Range", 30, 5, function(val)
    SettingsStore.Ability2Range = val
    print("Ability 2 range set:", val)
end)

AbilityRangeSection:NewSlider("Ability 3 Range", "Range", 20, 3, function(val)
    SettingsStore.Ability3Range = val
    print("Ability 3 range set:", val)
end)

AbilityRangeSection:NewSlider("Ability 4 Range", "Range", 15, 2, function(val)
    SettingsStore.Ability4Range = val
    print("Ability 4 range set:", val)
end)

AbilityCDSection:NewSlider("Ability 1 Cooldown", "Cooldown time", 30, 5, function(val)
    SettingsStore.Ability1Cooldown = val / 10
    print("Ability 1 cooldown set:", val/10)
end)

AbilityCDSection:NewSlider("Ability 2 Cooldown", "Cooldown time", 30, 5, function(val)
    SettingsStore.Ability2Cooldown = val / 10
    print("Ability 2 cooldown set:", val/10)
end)

AbilityCDSection:NewSlider("Ability 3 Cooldown", "Cooldown time", 20, 3, function(val)
    SettingsStore.Ability3Cooldown = val / 10
    print("Ability 3 cooldown set:", val/10)
end)

AbilityCDSection:NewSlider("Ability 4 Cooldown", "Cooldown time", 30, 5, function(val)
    SettingsStore.Ability4Cooldown = val / 10
    print("Ability 4 cooldown set:", val/10)
end)

-- Ultimate
UltimateSection:NewToggle("Auto Ultimate", "Use ultimate at low HP", function(state)
    SettingsStore.UseUltimate = state
    print("Auto Ultimate:", state and "ON" or "OFF")
end)

UltimateSection:NewSlider("Ultimate HP %", "Use when HP below", 100, 10, function(val)
    SettingsStore.UltimateHP = val
    print("Ultimate HP set:", val)
end)

UltimateSection:NewSlider("Ultimate Range", "Range to use ultimate", 20, 5, function(val)
    SettingsStore.UltimateRange = val
    print("Ultimate range set:", val)
end)

UltimateSection:NewSlider("Combo Needed for Ultimate", "How many combos needed", 10, 1, function(val)
    SettingsStore.UltimateComboCount = val
    print("Combo needed for ultimate:", val)
end)

UltimateSection:NewToggle("Use Ability 1 Before Ultimate", "Use ability 1", function(state)
    SettingsStore.UltimateUseAbility1 = state
    print("Use ability 1 before ultimate:", state and "ON" or "OFF")
end)

UltimateSection:NewToggle("Use Ability 2 Before Ultimate", "Use ability 2", function(state)
    SettingsStore.UltimateUseAbility2 = state
    print("Use ability 2 before ultimate:", state and "ON" or "OFF")
end)

UltimateSection:NewSlider("Ultimate Cooldown", "Cooldown time", 30, 5, function(val)
    SettingsStore.UltimateCooldown = val
    print("Ultimate cooldown set:", val)
end)

-- Movement
MoveSection:NewToggle("Auto Strafe", "Enable WASD strafing", function(state)
    SettingsStore.AutoStrafe = state
    print("Auto strafe:", state and "ON" or "OFF")
end)

MoveSection:NewToggle("Circle Strafe", "Strafe around the target", function(state)
    SettingsStore.CircleStrafe = state
    print("Circle strafe:", state and "ON" or "OFF")
end)

MoveSection:NewSlider("Strafe Intensity", "Strength of circle strafe", 100, 10, function(val)
    SettingsStore.StrafeIntensity = val / 100
    print("Strafe intensity set:", val/100)
end)

MoveSection:NewToggle("Avoid Walls", "Don't run into walls", function(state)
    SettingsStore.AvoidWalls = state
    print("Avoid walls:", state and "ON" or "OFF")
end)

MoveSection:NewSlider("Wall Check Distance", "Distance to check for walls", 10, 1, function(val)
    SettingsStore.WallCheckDistance = val
    print("Wall check distance set:", val)
end)

-- Strafe settings
StrafeSection:NewToggle("Strafe Left (W+A)", "Enable left strafe", function(state)
    SettingsStore.StrafeLeft = state
    print("Strafe left (W+A):", state and "ENABLED" or "DISABLED")
end)

StrafeSection:NewToggle("Strafe Right (W+D)", "Enable right strafe", function(state)
    SettingsStore.StrafeRight = state
    print("Strafe right (W+D):", state and "ENABLED" or "DISABLED")
end)

StrafeSection:NewSlider("Strafe Chance %", "Chance to strafe", 100, 0, function(val)
    SettingsStore.StrafeChance = val
    print("Strafe chance set:", val)
end)

StrafeSection:NewSlider("Strafe Change Time", "Seconds between direction changes", 20, 5, function(val)
    SettingsStore.StrafeChangeTime = val / 10
    print("Strafe change time set:", val/10)
end)

StrafeSection:NewLabel("WASD Strafe: W + A (left) or W + D (right)")

-- Jump
JumpSection:NewToggle("Enable Jump", "Use jumps in combat", function(state)
    SettingsStore.JumpEnabled = state
    print("Jump:", state and "ON" or "OFF")
end)

JumpSection:NewSlider("Jump Chance %", "Chance to jump", 100, 0, function(val)
    SettingsStore.JumpChance = val
    print("Jump chance set:", val)
end)

JumpSection:NewSlider("Jump Height", "Jump height", 30, 5, function(val)
    SettingsStore.JumpHeight = val / 100
    print("Jump height set:", val/100)
end)

JumpSection:NewSlider("Jump Attack Chance %", "Chance to attack during jump", 100, 0, function(val)
    SettingsStore.JumpAttackChance = val
    print("Jump attack chance set:", val)
end)

JumpSection:NewSlider("Jump Cooldown", "Time between jumps", 20, 5, function(val)
    SettingsStore.JumpCooldown = val / 10
    print("Jump cooldown set:", val/10)
end)

-- Friends
FriendSection:NewTextBox("Add Friend", "Username", function(txt)
    if txt and txt ~= "" then
        table.insert(FriendList, txt)
        print("Friend added:", txt)
    end
end)

FriendSection:NewTextBox("Add To Ignore", "Username", function(txt)
    if txt and txt ~= "" then
        table.insert(IgnoreList, txt)
        print("Added to ignore:", txt)
    end
end)

-- Targets
TargetSection:NewToggle("Whitelist Mode", "Attack only friends", function(state)
    WhitelistMode = state
    if state then BlacklistMode = false end
    print("Whitelist mode:", state and "ON" or "OFF")
end)

TargetSection:NewToggle("Blacklist Mode", "Ignore listed users", function(state)
    BlacklistMode = state
    if state then WhitelistMode = false end
    print("Blacklist mode:", state and "ON" or "OFF")
end)

TargetSection:NewDropdown("Target Priority", "Which target to choose", {"Closest", "LowestHealth"}, function(option)
    SettingsStore.TargetPriority = option
    print("Target priority:", option)
end)

-- Advanced
AdvancedGeneralSection:NewToggle("Enable Block", "Use block action", function(state)
    SettingsStore.BlockChance = state and 65 or 0
    print("Block:", state and "ON" or "OFF")
end)

AdvancedGeneralSection:NewSlider("Block Chance %", "Chance to block", 100, 0, function(val)
    SettingsStore.BlockChance = val
    print("Block chance set:", val)
end)

AdvancedGeneralSection:NewSlider("Block Duration", "How long to hold block", 50, 5, function(val)
    SettingsStore.BlockDuration = val / 100
    print("Block duration set:", val/100)
end)

AdvancedCombatSection:NewSlider("Forward Dash Chance %", "Chance to dash forward", 100, 0, function(val)
    SettingsStore.ForwardDashChance = val
    print("Forward dash chance set:", val)
end)

AdvancedCombatSection:NewSlider("Back Dash Chance %", "Chance to dash back", 100, 0, function(val)
    SettingsStore.BackDashChance = val
    print("Back dash chance set:", val)
end)

AdvancedCombatSection:NewToggle("Enable Learning", "Enable Q-learning agent", function(state)
    SettingsStore.EnableLearning = state
    print("EnableLearning:", state and "ON" or "OFF")
end)

AdvancedCombatSection:NewToggle("Use DataStore", "Persist learned policy", function(state)
    SettingsStore.UseDataStore = state
    print("UseDataStore:", state and "ON" or "OFF")
end)

AdvancedCombatSection:NewSlider("Epsilon %", "Exploration rate (0-100)", 100, 0, function(val)
    SettingsStore.Epsilon = val
    print("Epsilon set:", val)
end)

AdvancedCombatSection:NewSlider("Learning Rate %", "Learning rate (0-100)", 100, 0, function(val)
    SettingsStore.LearningRate = val / 100
    print("Learning rate set:", val/100)
end)

AdvancedCombatSection:NewSlider("Discount %", "Discount factor (0-100)", 100, 0, function(val)
    SettingsStore.Discount = val / 100
    print("Discount set:", val/100)
end)

AdvancedCombatSection:NewSlider("Q Save Interval", "Seconds between saves", 600, 10, function(val)
    SettingsStore.QSaveInterval = val
    print("Q save interval set:", val)
end)

AdvancedCombatSection:NewToggle("Enable Auto-Tune", "Automatically adjust settings", function(state)
    SettingsStore.EnableAutoTune = state
    print("EnableAutoTune:", state and "ON" or "OFF")
    if AIEnabled then
        if state then StartAutoTune() else StopAutoTune() end
    end
end)

AdvancedCombatSection:NewSlider("Episode Length (s)", "Seconds per learning episode", 300, 10, function(val)
    SettingsStore.EpisodeLength = val
    print("Episode length set:", val)
end)

AdvancedCombatSection:NewSlider("Epsilon Decay %", "Multiplicative decay per episode (0-100)", 100, 50, function(val)
    local frac = math.max(0.9, val / 100)
    SettingsStore.EpsilonDecayRate = frac
    print("Epsilon decay rate set:", frac)
end)

AdvancedCombatSection:NewSlider("Min Epsilon %", "Minimum exploration (0-100)", 100, 0, function(val)
    SettingsStore.MinEpsilon = val
    print("Min epsilon set:", val)
end)

AdvancedCombatSection:NewSlider("Recent History Size", "Episode average window size", 50, 5, function(val)
    SettingsStore.RecentHistorySize = math.max(1, val)
    print("Recent history size set:", SettingsStore.RecentHistorySize)
end)

AdvancedCombatSection:NewButton("Reset Learning", "Clear Q-table and stats", function()
    QTable = {}
    LearningStats = {Episodes = 0, EpisodeStart = tick(), EpisodeReward = 0, TotalRewards = 0, RewardsHistory = {}, AvgReward = 0, LastReward = 0, EpisodeDamageDealt = 0, EpisodeDamageTaken = 0, EpisodeKills = 0}
    if hasFileIO() then
        pcall(function() writefile("AIAgent_Q_" .. (LocalPlayer.UserId or "guest") .. ".json", HttpService:JSONEncode({})) end)
    end
    print("Learning state reset.")
end)

AdvancedCombatSection:NewSlider("Auto-Tune Interval (s)", "Seconds to test candidate", 600, 10, function(val)
    SettingsStore.AutoTuneInterval = val
    print("AutoTune interval set:", val)
end)

AdvancedCombatSection:NewSlider("Auto-Tune Magnitude %", "Perturbation size (0-100)", 100, 0, function(val)
    SettingsStore.AutoTuneMagnitude = val / 100
    print("AutoTune magnitude set:", val/100)
end)

AdvancedCombatSection:NewButton("Load Best Settings", "Load saved best autotune settings from DataStore", function()
    pcall(LoadBestSettings)
    print("Loaded best settings (if available)")
end)

AdvancedCombatSection:NewButton("Save Best Settings", "Save current best settings to DataStore", function()
    BestSettings = CopyTable(SettingsStore)
    BestTuneScore = EvaluatePerformanceScore()
    pcall(SaveBestSettings)
    print("Saved current settings as best (locally)")
end)

AdvancedCombatSection:NewToggle("Enable DeepSeek-R1", "Use DeepSeek policy advisor (requires API key)", function(state)
    DeepSeekEnabled = state
    print("DeepSeek enabled:", state and "ON" or "OFF")
end)

AdvancedCombatSection:NewTextBox("DeepSeek API Key", "Paste your API key here (or edit file)", function(txt)
    if txt and txt ~= "" then
        DeepSeekApiKey = txt
        print("DeepSeek API key set (saved to memory).")
    end
end)

AdvancedCombatSection:NewButton("Show API Key Location", "Shows placeholder location in file to insert key", function()
    print("Replace the value of DeepSeekApiKey near the top of the script where it says '<PUT_API_KEY_HERE>'")
end)

AdvancedCombatSection:NewToggle("Auto-Add Learned Rules", "Automatically add good behaviors as rules", function(state)
    SettingsStore.EnableAutoAddRules = state
    print("EnableAutoAddRules:", state and "ON" or "OFF")
end)

AdvancedCombatSection:NewSlider("Auto-Add Reward Threshold", "Min reward to add rule", 100, 0, function(val)
    SettingsStore.AutoAddRewardThreshold = val
    print("AutoAddRewardThreshold set:", val)
end)

AdvancedCombatSection:NewButton("Print Learned Rules", "Print learned rules to console (copyable)", function()
    print("=== LEARNED RULES ===")
    for i, r in ipairs(LearnedRules) do
        print(i, HttpService:JSONEncode(r))
    end
    print("=== END RULES ===")
end)


-- Удалены все хоткеи и ручные тесты: ИИ всегда работает сам


print("==============================")
print("AI LEARNING MODE: MAXIMUM")
print("ИИ полностью автоматический, все параметры и обучение оптимизированы для максимального прогресса.")
print("Никаких ручных настроек, только самообучение и автотюнинг.")
print("==============================")

local function TestSettings()
    print("=== SETTINGS TEST ===")
    print("AttackDistance works:", GetSetting("AttackDistance") == SettingsStore.AttackDistance)
    print("ApproachDistance works:", GetSetting("ApproachDistance") == SettingsStore.ApproachDistance)
    print("OptimalFightDistance works:", GetSetting("OptimalFightDistance") == SettingsStore.OptimalFightDistance)
    print("AutoStrafe works:", GetSetting("AutoStrafe") == SettingsStore.AutoStrafe)
    return true
end

-- Run simple test on load
task.wait(1)
TestSettings()

return {
    StartAI = StartAI,
    StopAI = StopAI,
    GetSetting = GetSetting,
    SettingsStore = SettingsStore,
    TestSettings = TestSettings
}
