-- Lemons | Tumble Dash v2 | Super pulo (10 mÃ©todos) + Bloco plataforma (Delta)
-- SÃ³ API pÃºblica, sem offsets. ExperiÃªncia: "[ðŸ¥Š] Tumble Dash", PlaceId inicial 140059366102425.
-- NÃ£o conheÃ§o o cÃ³digo de movimento do jogo: o script testa mÃ©todos e mostra um diagnÃ³stico.
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local CoreGui = game:GetService("CoreGui")
local UserInputService = game:GetService("UserInputService")

local LocalPlayer = Players.LocalPlayer

-- executar de novo descarrega a instÃ¢ncia anterior (v1 e v2)
local env = (getgenv and getgenv()) or _G
for _, k in ipairs({ "LemonsTDUnload", "LemonsTD2Unload" }) do
    if env[k] then pcall(env[k]) end
end

local Config = {
    -- super pulo
    JumpHeight = 40,        -- studs de altura alvo. O pulo padrÃ£o do Roblox faz ~7
    JumpHeightMin = 15,
    JumpHeightMax = 300,
    JumpHeightStep = 10,
    Method = "Auto",        -- "Auto" ou o nome de um mÃ©todo
    HookJump = true,        -- o botÃ£o de pulo do jogo (JumpRequest) dispara o super pulo
    AirJump = false,        -- permite o super pulo no ar
    Cooldown = 0.35,        -- segundos entre pulos
    HoldMax = 0.6,          -- s: tempo mÃ¡ximo reescrevendo a velocidade vertical
    PulseTime = 0.12,       -- s: duraÃ§Ã£o dos pulsos (ForÃ§a, BodyVel, VetorForÃ§a)
    SuccessRatio = 0.6,     -- fraÃ§Ã£o da altura pedida que conta como pulo bem-sucedido
    BaseJumpHeight = 7.2,   -- altura do pulo padrÃ£o do Roblox, usada pelo mÃ©todo Gravidade

    -- bloco (plataforma)
    PlatformSize = 4,       -- studs por lado (1 stud ~ 0,28 m, entÃ£o 4 ~ 1,1 m)
    PlatformSizeMin = 2,
    PlatformSizeMax = 30,
    PlatformThickness = 1,  -- studs
    PlatformGap = 0.5,      -- studs abaixo do ponto mais baixo do personagem ao ligar
    PlatformSpeed = 20,     -- studs/s ao segurar + ou -
    PlatformTapStep = 1,    -- studs por toque em + ou -
    PlatformHoldDelay = 0.2,-- s segurando antes do movimento contÃ­nuo
    PlatformSafeFall = 90,  -- studs/s: limite de queda acima do bloco (evita atravessar a peÃ§a fina)
}

local Unloaded = false
local Connections = {}
local function track(conn)
    table.insert(Connections, conn)
    return conn
end

local function getContainer()
    local ok, ui = pcall(function() return gethui and gethui() end)
    if ok and ui then return ui end
    ok, ui = pcall(function() return CoreGui end)
    if ok and ui then return ui end
    return LocalPlayer:WaitForChild("PlayerGui")
end

local Gui = Instance.new("ScreenGui")
Gui.Name = "LemonsTD2"
Gui.ResetOnSpawn = false
Gui.IgnoreGuiInset = true
Gui.Parent = getContainer()

----------------------------------------------------------------------
-- Personagem controlado
----------------------------------------------------------------------
-- tenta primeiro o que a cÃ¢mera segue (jogos que trocam o personagem), depois o Character
local function getRig()
    local char, hum, root
    local cam = workspace.CurrentCamera
    local subject = cam and cam.CameraSubject
    if subject then
        if subject:IsA("Humanoid") then
            hum, char = subject, subject.Parent
        elseif subject:IsA("BasePart") then
            root = subject
            char = subject:FindFirstAncestorOfClass("Model")
        end
    end
    if not char then char = LocalPlayer.Character end
    if not char then return nil end
    hum = hum or char:FindFirstChildOfClass("Humanoid")
    root = root
        or char:FindFirstChild("HumanoidRootPart")
        or (char:IsA("Model") and char.PrimaryPart)
        or char:FindFirstChildWhichIsA("BasePart")
    if not root then return nil end
    return char, hum, root
end

local H = Enum.HumanoidStateType
local GROUND_STATES = {
    [H.Running] = true,
    [H.RunningNoPhysics] = true,
    [H.Landed] = true,
    [H.GettingUp] = true,
}

local rayParams = RaycastParams.new()
rayParams.FilterType = Enum.RaycastFilterType.Exclude

local function isGrounded(char, hum, root)
    if hum then
        if GROUND_STATES[hum:GetState()] then return true end
        if hum.FloorMaterial ~= Enum.Material.Air then return true end
    end
    rayParams.FilterDescendantsInstances = { char }
    local standing = (hum and hum.HipHeight or 0) + root.Size.Y / 2
    local hit = workspace:Raycast(root.Position, Vector3.new(0, -(standing + 3), 0), rayParams)
    return hit ~= nil
end

----------------------------------------------------------------------
-- Super pulo
----------------------------------------------------------------------
local Methods = {
    "Impulso", "Impulso x3", "Gravidade", "ForÃ§a", "BodyVel",
    "VetorForÃ§a", "ApplyImpulse", "Humanoid", "CFrame", "TP",
}
local autoIndex, autoLocked = 1, false
local job = nil
local lastJumpTick = 0
local lastResult = "nenhum pulo ainda"
local DiagLabel = nil
local TestBtn = nil
local refreshMethod = nil
local diagTimer = 0

local Test = { active = false, idx = 0, results = {}, nextAt = 0, summary = nil }

local function cleanupJob(j)
    if not j then return end
    if j.objs then
        for _, o in ipairs(j.objs) do pcall(function() o:Destroy() end) end
        j.objs = nil
    end
    if j.g0 then
        workspace.Gravity = j.g0
        j.g0 = nil
    end
    if j.old and j.hum then
        local hum, old = j.hum, j.old
        pcall(function()
            hum.UseJumpPower = old[1]
            hum.JumpPower = old[2]
            hum.JumpHeight = old[3]
        end)
        j.old = nil
    end
end

local function finishTest()
    Test.active = false
    local parts, best = {}, nil
    for _, r in ipairs(Test.results) do
        parts[#parts + 1] = string.format("%s:%d", r.name, math.floor(r.gain + 0.5))
        if not best and r.gain >= Config.SuccessRatio * Config.JumpHeight then best = r end
    end
    Test.summary = table.concat(parts, " ")
    if best then
        Config.Method = best.name
        lastResult = "teste: usando " .. best.name
    else
        Config.Method = "Auto"
        autoIndex, autoLocked = 1, false
        lastResult = "teste: nenhum mÃ©todo subiu"
    end
    if refreshMethod then refreshMethod() end
end

local function finishJob(j)
    cleanupJob(j)
    local ok = j.gain >= Config.SuccessRatio * j.height
    lastResult = string.format("%s %s: +%d de %d studs",
        j.method, ok and "ok" or "falhou", math.floor(j.gain + 0.5), j.height)
    if Test.active then
        Test.results[#Test.results + 1] = { name = j.method, gain = j.gain }
        Test.nextAt = os.clock() + 0.7
    elseif Config.Method == "Auto" and not autoLocked then
        if ok then
            autoLocked = true
        else
            autoIndex = autoIndex % #Methods + 1
        end
    end
    job = nil
end

local function startJump(force, forced)
    if job or Unloaded then return end
    local now = os.clock()
    if now - lastJumpTick < Config.Cooldown then return end
    local char, hum, root = getRig()
    if not char then return end
    if hum and hum.Health <= 0 then return end
    if not force and not Config.AirJump and not isGrounded(char, hum, root) then return end

    lastJumpTick = now
    local g = workspace.Gravity
    local height = Config.JumpHeight
    local method = forced or ((Config.Method == "Auto") and Methods[autoIndex] or Config.Method)
    local v = math.sqrt(2 * g * height)

    local j = {
        method = method,
        char = char,
        hum = hum,
        root = root,
        t = 0,
        v = v,
        g = g,
        height = height,
        y0 = root.Position.Y,
        gain = 0,
        hold = math.min(v / g, Config.HoldMax),
        window = math.min(v / g + 0.2, 2.5),
        objs = {},
    }
    job = j

    local function tryJumpState()
        if hum then pcall(function() hum:ChangeState(H.Jumping) end) end
    end

    if method == "Impulso" or method == "Impulso x3" then
        tryJumpState()
        local vel = root.AssemblyLinearVelocity
        root.AssemblyLinearVelocity = Vector3.new(vel.X, v, vel.Z)

    elseif method == "Gravidade" then
        -- gravidade local reduzida: a velocidade de saÃ­da Ã© a de um pulo padrÃ£o
        local factor = math.clamp(Config.BaseJumpHeight / height, 0.03, 1)
        j.g0 = g
        j.v = math.sqrt(2 * g * Config.BaseJumpHeight)
        workspace.Gravity = g * factor
        tryJumpState()
        local vel = root.AssemblyLinearVelocity
        root.AssemblyLinearVelocity = Vector3.new(vel.X, math.max(vel.Y, j.v), vel.Z)

    elseif method == "ForÃ§a" then
        -- LinearVelocity sÃ³ no eixo vertical: o horizontal fica livre
        tryJumpState()
        local att = Instance.new("Attachment")
        att.Parent = root
        local lv = Instance.new("LinearVelocity")
        lv.Attachment0 = att
        lv.RelativeTo = Enum.ActuatorRelativeTo.World
        lv.VelocityConstraintMode = Enum.VelocityConstraintMode.Line
        lv.LineDirection = Vector3.new(0, 1, 0)
        lv.LineVelocity = v
        lv.MaxForce = math.huge
        lv.Parent = root
        j.objs = { att, lv }
        j.pulseEnd = Config.PulseTime

    elseif method == "BodyVel" then
        tryJumpState()
        local bv = Instance.new("BodyVelocity")
        bv.MaxForce = Vector3.new(0, math.huge, 0)
        bv.Velocity = Vector3.new(0, v, 0)
        bv.P = 100000
        bv.Parent = root
        j.objs = { bv }
        j.pulseEnd = Config.PulseTime

    elseif method == "VetorForÃ§a" then
        tryJumpState()
        local att = Instance.new("Attachment")
        att.Parent = root
        local vf = Instance.new("VectorForce")
        vf.Attachment0 = att
        vf.RelativeTo = Enum.ActuatorRelativeTo.World
        vf.ApplyAtCenterOfMass = true
        vf.Force = Vector3.new(0, root.AssemblyMass * (g + v / Config.PulseTime), 0)
        vf.Parent = root
        j.objs = { att, vf }
        j.pulseEnd = Config.PulseTime

    elseif method == "ApplyImpulse" then
        tryJumpState()
        pcall(function()
            root:ApplyImpulse(Vector3.new(0, root.AssemblyMass * v, 0))
        end)

    elseif method == "Humanoid" then
        -- altera JumpPower/JumpHeight sÃ³ durante o pulo e restaura depois
        if hum then
            j.old = { hum.UseJumpPower, hum.JumpPower, hum.JumpHeight }
            hum.UseJumpPower = true
            hum.JumpPower = v
            hum.JumpHeight = height
            hum.Jump = true
            tryJumpState()
            j.pulseEnd = 0.3
        end

    elseif method == "CFrame" then
        -- a posiÃ§Ã£o segue a trajetÃ³ria; o movimento acontece no Stepped
        j.objs = {}

    elseif method == "TP" then
        root.CFrame = root.CFrame + Vector3.new(0, height, 0)
    end
end

local function writeVertical(j, root)
    if j.t <= j.hold then
        local vel = root.AssemblyLinearVelocity
        root.AssemblyLinearVelocity = Vector3.new(vel.X, j.v - j.g * j.t, vel.Z)
    end
end

local function stepJob(dt)
    local j = job
    if not j then return end
    local root = j.root
    if not root.Parent or not j.char.Parent then
        cleanupJob(j)
        job = nil
        if Test.active then Test.nextAt = os.clock() + 1 end
        return
    end

    j.t += dt
    local m = j.method

    if m == "Impulso" or m == "Impulso x3" then
        writeVertical(j, root)
    elseif m == "CFrame" then
        if j.t <= j.hold then
            local t0 = j.t - dt
            local prev = j.v * t0 - 0.5 * j.g * t0 * t0
            local cur = j.v * j.t - 0.5 * j.g * j.t * j.t
            root.CFrame = root.CFrame + Vector3.new(0, cur - prev, 0)
            writeVertical(j, root)
        end
    end

    if j.pulseEnd and j.t >= j.pulseEnd then
        cleanupJob(j)
        j.pulseEnd = nil
    end

    local gain = root.Position.Y - j.y0
    if gain > j.gain then j.gain = gain end

    local done
    if m == "Gravidade" then
        done = j.t >= 6 or (j.t >= 0.3 and isGrounded(j.char, j.hum, root))
    else
        done = j.t >= j.window
    end
    if done then finishJob(j) end
end

-- teste automÃ¡tico: um pulo por mÃ©todo, esperando pousar entre eles
local function testStep()
    if not Test.active or job then return end
    local now = os.clock()
    if now < Test.nextAt then return end
    local char, hum, root = getRig()
    if not char then return end
    if not isGrounded(char, hum, root) and now < Test.nextAt + 5 then return end

    Test.idx += 1
    if Test.idx > #Methods then
        finishTest()
        return
    end
    startJump(true, Methods[Test.idx])
    if not job then
        Test.idx -= 1 -- nÃ£o iniciou (cooldown ou sem personagem): tenta no prÃ³ximo frame
    end
end

----------------------------------------------------------------------
-- Bloco (plataforma)
----------------------------------------------------------------------
local Platform = { on = false, part = nil, top = 0, dir = 0, holdStart = 0, needReset = false }
local PlatformUI = {}

local function halfHeight(part)
    local cf, s = part.CFrame, part.Size
    return 0.5 * (math.abs(cf.RightVector.Y) * s.X
        + math.abs(cf.UpVector.Y) * s.Y
        + math.abs(cf.LookVector.Y) * s.Z)
end

-- ponto mais baixo de qualquer parte do personagem, em qualquer orientaÃ§Ã£o
local function lowestY(char)
    local low = math.huge
    for _, p in ipairs(char:GetDescendants()) do
        if p:IsA("BasePart") then
            local y = p.Position.Y - halfHeight(p)
            if y < low then low = y end
        end
    end
    return low
end

local function setPlatform(on)
    if on == Platform.on then return end
    Platform.on = on
    if on then
        local p = Instance.new("Part")
        p.Name = "LemonsBlock"
        p.Anchored = true
        p.CanCollide = true
        p.Size = Vector3.new(Config.PlatformSize, Config.PlatformThickness, Config.PlatformSize)
        p.Color = Color3.fromRGB(80, 170, 255)
        p.Material = Enum.Material.SmoothPlastic
        p.Transparency = 0.35
        p.TopSurface = Enum.SurfaceType.Smooth
        p.BottomSurface = Enum.SurfaceType.Smooth
        p.Parent = workspace
        Platform.part = p
        Platform.needReset = true
    else
        if Platform.part then Platform.part:Destroy() end
        Platform.part = nil
        Platform.dir = 0
    end
    if PlatformUI.refresh then PlatformUI.refresh() end
end

local function stepPlatform(dt)
    local p = Platform.part
    if not Platform.on or not p then return end
    local char, _, root = getRig()
    if not char then return end

    if Platform.needReset then
        local low = lowestY(char)
        if low == math.huge then return end
        Platform.top = low - Config.PlatformGap
        Platform.needReset = false
    end

    if Platform.dir ~= 0 and os.clock() - Platform.holdStart > Config.PlatformHoldDelay then
        Platform.top += Platform.dir * Config.PlatformSpeed * dt
    end

    -- segue o corpo em X e Z; a altura sÃ³ muda pelos botÃµes + e -
    local pos = root.Position
    p.CFrame = CFrame.new(pos.X, Platform.top - Config.PlatformThickness / 2, pos.Z)

    local vel = root.AssemblyLinearVelocity
    if vel.Y < -Config.PlatformSafeFall and pos.Y > Platform.top then
        root.AssemblyLinearVelocity = Vector3.new(vel.X, -Config.PlatformSafeFall, vel.Z)
    end
end

----------------------------------------------------------------------
-- DiagnÃ³stico e laÃ§os principais
----------------------------------------------------------------------
local function listForces(root)
    local mine = {}
    if job and job.objs then
        for _, o in ipairs(job.objs) do mine[o] = true end
    end
    local names = {}
    for _, c in ipairs(root:GetChildren()) do
        if not mine[c] and (c:IsA("BodyMover") or c:IsA("RocketPropulsion") or c:IsA("VectorForce")
            or c:IsA("LinearVelocity") or c:IsA("AlignPosition")) then
            names[#names + 1] = c.ClassName
            if #names >= 3 then break end
        end
    end
    return #names > 0 and table.concat(names, ", ") or "nenhuma"
end

local function updateDiag()
    if TestBtn then
        TestBtn.Text = Test.active and "Parar teste" or "Testar todos os mÃ©todos"
    end
    if not DiagLabel then return end
    local char, hum, root = getRig()
    if not char then
        DiagLabel.Text = "sem personagem"
        return
    end
    local method
    if Config.Method == "Auto" then
        method = Methods[autoIndex] .. (autoLocked and " (fixo)" or " (testando)")
    else
        method = Config.Method
    end
    local lines = {
        string.format("Alvo:%s/%s Hum:%s Anc:%s", char.Name, root.Name,
            hum and "sim" or "nÃ£o", root.Anchored and "sim" or "nÃ£o"),
        string.format("Estado:%s vy:%d", hum and hum:GetState().Name or "-",
            math.floor(root.AssemblyLinearVelocity.Y + 0.5)),
        "ForÃ§as: " .. listForces(root),
        "MÃ©todo: " .. method,
        "Ãšltimo: " .. lastResult,
    }
    if Test.active then
        lines[#lines + 1] = string.format("Testando %d/%d...", math.min(Test.idx, #Methods), #Methods)
    end
    if Test.summary then lines[#lines + 1] = "Teste: " .. Test.summary end
    DiagLabel.Text = table.concat(lines, "\n")
end

track(RunService.Stepped:Connect(function(_, dt)
    dt = dt or (1 / 60)
    stepJob(dt)
    testStep()
    stepPlatform(dt)
    diagTimer += dt
    if diagTimer >= 0.25 then
        diagTimer = 0
        updateDiag()
    end
end))

-- "Impulso x3" tambÃ©m escreve antes da renderizaÃ§Ã£o e depois da fÃ­sica
local function overwrite()
    local j = job
    if j and j.method == "Impulso x3" and j.root.Parent then
        writeVertical(j, j.root)
    end
end
track(RunService.Heartbeat:Connect(overwrite))
track(RunService.RenderStepped:Connect(overwrite))

track(UserInputService.JumpRequest:Connect(function()
    if Config.HookJump then startJump(false) end
end))

track(LocalPlayer.CharacterAdded:Connect(function()
    cleanupJob(job)
    job = nil
    if Platform.on then Platform.needReset = true end
end))

----------------------------------------------------------------------
-- Descarregar
----------------------------------------------------------------------
local function unload()
    if Unloaded then return end
    Unloaded = true
    for _, c in ipairs(Connections) do pcall(function() c:Disconnect() end) end
    table.clear(Connections)
    cleanupJob(job)
    job = nil
    if Platform.part then Platform.part:Destroy() end
    Platform.part = nil
    Gui:Destroy()
    if env.LemonsTD2Unload == unload then env.LemonsTD2Unload = nil end
end
env.LemonsTD2Unload = unload

----------------------------------------------------------------------
-- UI: botÃµes flutuantes (arrastÃ¡veis) + menu com rolagem
----------------------------------------------------------------------
local ROW_H, GAP, PAD, MENU_W = 28, 4, 6, 240
local MENU_H = 200
local COLOR_ON = Color3.fromRGB(46, 140, 80)
local COLOR_OFF = Color3.fromRGB(48, 48, 48)
local COLOR_BAD = Color3.fromRGB(130, 30, 30)
local COLOR_WARN = Color3.fromRGB(170, 110, 20)
local COLOR_DARK = Color3.fromRGB(25, 25, 25)

local Root = Instance.new("Frame")
Root.Name = "Root"
Root.BackgroundTransparency = 1
Root.Size = UDim2.fromOffset(134, 72)
Root.Position = UDim2.fromOffset(10, 140)
Root.Parent = Gui

local function circleBtn(text, x, y, size, textSize)
    local b = Instance.new("TextButton")
    b.Size = UDim2.fromOffset(size, size)
    b.Position = UDim2.fromOffset(x, y)
    b.BackgroundColor3 = COLOR_DARK
    b.TextColor3 = Color3.new(1, 1, 1)
    b.Font = Enum.Font.GothamBold
    b.TextSize = textSize or 12
    b.Text = text
    b.Parent = Root
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(1, 0)
    c.Parent = b
    local s = Instance.new("UIStroke")
    s.Color = Color3.fromRGB(46, 140, 80)
    s.Thickness = 2
    s.Parent = b
    return b
end

local JumpBtn = circleBtn("PULO", 0, 0, 56, 14)
local GearBtn = circleBtn("CFG", 62, 0, 34, 12)
local BlockBtn = circleBtn("BL", 100, 0, 34, 12)
local PlusBtn = circleBtn("+", 62, 38, 34, 20)
local MinusBtn = circleBtn("-", 100, 38, 34, 20)
PlusBtn.Visible = false
MinusBtn.Visible = false

local Menu = Instance.new("ScrollingFrame")
Menu.Size = UDim2.fromOffset(MENU_W, MENU_H)
Menu.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
Menu.BackgroundTransparency = 0.05
Menu.BorderSizePixel = 0
Menu.Active = true
Menu.Visible = false
Menu.ScrollBarThickness = 4
Menu.ScrollingDirection = Enum.ScrollingDirection.Y
Menu.CanvasSize = UDim2.new(0, 0, 0, 0)
Menu.AutomaticCanvasSize = Enum.AutomaticSize.Y
Menu.Parent = Root
do
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, 8)
    c.Parent = Menu
    local p = Instance.new("UIPadding")
    p.PaddingTop = UDim.new(0, PAD)
    p.PaddingBottom = UDim.new(0, PAD)
    p.PaddingLeft = UDim.new(0, PAD)
    p.PaddingRight = UDim.new(0, PAD + 4)
    p.Parent = Menu
    local l = Instance.new("UIListLayout")
    l.SortOrder = Enum.SortOrder.LayoutOrder
    l.Padding = UDim.new(0, GAP)
    l.Parent = Menu
end

-- abaixo do conjunto se couber; senÃ£o, para o lado com mais espaÃ§o, com rolagem
local function placeMenu()
    local screen = Gui.AbsoluteSize
    local rp, rs = Root.AbsolutePosition, Root.AbsoluteSize
    local x = (rp.X + MENU_W > screen.X) and (rs.X - MENU_W) or 0
    local below = screen.Y - (rp.Y + rs.Y + GAP)
    local above = rp.Y - GAP
    local useBelow = (below >= MENU_H) or (below >= above)
    local space = useBelow and below or above
    local h = math.max(80, math.min(MENU_H, space - 4))
    Menu.Size = UDim2.fromOffset(MENU_W, h)
    Menu.Position = UDim2.fromOffset(x, useBelow and (rs.Y + GAP) or (-h - GAP))
end

-- segurar e mover arrasta o conjunto; toque rÃ¡pido executa onTap
local function makeDraggable(handle, onTap)
    local dragging, began, dragStart, startPos, moved = false, nil, nil, nil, false

    handle.InputBegan:Connect(function(input)
        if input.UserInputType ~= Enum.UserInputType.MouseButton1
            and input.UserInputType ~= Enum.UserInputType.Touch then
            return
        end
        dragging, moved = true, false
        began = input
        dragStart = input.Position
        startPos = Root.AbsolutePosition
        local conn
        conn = input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                conn:Disconnect()
                dragging = false
                if not moved and onTap then onTap() end
            end
        end)
    end)

    track(UserInputService.InputChanged:Connect(function(input)
        if not dragging then return end
        local isSame = input == began
            or (began.UserInputType == Enum.UserInputType.MouseButton1
                and input.UserInputType == Enum.UserInputType.MouseMovement)
        if not isSame then return end

        local delta = input.Position - dragStart
        if not moved and (delta.X * delta.X + delta.Y * delta.Y) > 64 then moved = true end
        if moved then
            local screen = Gui.AbsoluteSize
            local size = Root.AbsoluteSize
            local x = math.clamp(startPos.X + delta.X, 0, math.max(0, screen.X - size.X))
            local y = math.clamp(startPos.Y + delta.Y, 0, math.max(0, screen.Y - size.Y))
            Root.Position = UDim2.fromOffset(x, y)
            if Menu.Visible then placeMenu() end
        end
    end))
end

-- + e -: um toque move um passo; segurar move continuamente
local function makeHold(button, dir)
    button.InputBegan:Connect(function(input)
        if input.UserInputType ~= Enum.UserInputType.MouseButton1
            and input.UserInputType ~= Enum.UserInputType.Touch then
            return
        end
        if not Platform.on then return end
        Platform.top += dir * Config.PlatformTapStep
        Platform.dir = dir
        Platform.holdStart = os.clock()
        local conn
        conn = input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                conn:Disconnect()
                if Platform.dir == dir then Platform.dir = 0 end
            end
        end)
    end)
end
makeHold(PlusBtn, 1)
makeHold(MinusBtn, -1)

makeDraggable(JumpBtn, function() startJump(true) end)
makeDraggable(GearBtn, function()
    Menu.Visible = not Menu.Visible
    if Menu.Visible then placeMenu() end
end)
makeDraggable(BlockBtn, function() setPlatform(not Platform.on) end)

-- linhas do menu
local rowOrder = 0
local contentH = 0
local function newRow(h)
    h = h or ROW_H
    rowOrder += 1
    local row = Instance.new("Frame")
    row.BackgroundTransparency = 1
    row.Size = UDim2.new(1, 0, 0, h)
    row.LayoutOrder = rowOrder
    local l = Instance.new("UIListLayout")
    l.FillDirection = Enum.FillDirection.Horizontal
    l.SortOrder = Enum.SortOrder.LayoutOrder
    l.Padding = UDim.new(0, GAP)
    l.Parent = row
    row.Parent = Menu
    contentH += h + GAP
    return row
end

local function frac(n)
    return UDim2.new(1 / n, -GAP * (n - 1) / n, 1, 0)
end

local function styleText(obj, maxSize)
    obj.TextColor3 = Color3.new(1, 1, 1)
    obj.Font = Enum.Font.GothamBold
    obj.TextScaled = true
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, 6)
    c.Parent = obj
    local t = Instance.new("UITextSizeConstraint")
    t.MaxTextSize = maxSize or 14
    t.Parent = obj
end

local function makeButton(parent, size, text, color)
    local b = Instance.new("TextButton")
    b.Size = size
    b.BackgroundColor3 = color or COLOR_OFF
    b.Text = text
    styleText(b)
    b.Parent = parent
    return b
end

local function addToggle(row, label, key)
    local b = makeButton(row, frac(2), "")
    local function refresh()
        b.Text = label .. ": " .. (Config[key] and "ON" or "OFF")
        b.BackgroundColor3 = Config[key] and COLOR_ON or COLOR_OFF
    end
    b.Activated:Connect(function()
        Config[key] = not Config[key]
        refresh()
    end)
    refresh()
end

-- stepper: [-] rÃ³tulo [+]
local function addStepper(row, getText, onMinus, onPlus)
    local minus = makeButton(row, UDim2.new(0.25, -2, 1, 0), "-")
    local label = Instance.new("TextLabel")
    label.Size = UDim2.new(0.5, -4, 1, 0)
    label.BackgroundColor3 = Color3.fromRGB(32, 32, 32)
    styleText(label)
    label.Parent = row
    local plus = makeButton(row, UDim2.new(0.25, -2, 1, 0), "+")
    local function refresh() label.Text = getText() end
    minus.Activated:Connect(function() onMinus(); refresh() end)
    plus.Activated:Connect(function() onPlus(); refresh() end)
    refresh()
end

-- altura do super pulo
local r1 = newRow()
addStepper(r1,
    function() return "Altura: " .. Config.JumpHeight end,
    function() Config.JumpHeight = math.max(Config.JumpHeightMin, Config.JumpHeight - Config.JumpHeightStep) end,
    function() Config.JumpHeight = math.min(Config.JumpHeightMax, Config.JumpHeight + Config.JumpHeightStep) end)

-- mÃ©todo (toque para alternar)
local choices = { "Auto" }
for _, m in ipairs(Methods) do choices[#choices + 1] = m end
local r2 = newRow()
local methodBtn = makeButton(r2, UDim2.new(1, 0, 1, 0), "")
refreshMethod = function() methodBtn.Text = "MÃ©todo: " .. Config.Method end
methodBtn.Activated:Connect(function()
    local idx = table.find(choices, Config.Method) or 1
    Config.Method = choices[idx % #choices + 1]
    if Config.Method == "Auto" then autoIndex, autoLocked = 1, false end
    refreshMethod()
end)
refreshMethod()

-- teste automÃ¡tico
local r3 = newRow()
TestBtn = makeButton(r3, UDim2.new(1, 0, 1, 0), "Testar todos os mÃ©todos", COLOR_WARN)
TestBtn.Activated:Connect(function()
    if Test.active then
        Test.active = false
        lastResult = "teste cancelado"
    else
        Test.active = true
        Test.idx = 0
        Test.results = {}
        Test.summary = nil
        Test.nextAt = 0
    end
end)

local r4 = newRow()
addToggle(r4, "BotÃ£o jogo", "HookJump")
addToggle(r4, "Pulo no ar", "AirJump")

-- bloco
local r5 = newRow()
local blockMenuBtn = makeButton(r5, UDim2.new(1, 0, 1, 0), "")
PlatformUI.refresh = function()
    BlockBtn.BackgroundColor3 = Platform.on and COLOR_ON or COLOR_DARK
    PlusBtn.Visible = Platform.on
    MinusBtn.Visible = Platform.on
    blockMenuBtn.Text = "Bloco: " .. (Platform.on and "ON" or "OFF")
    blockMenuBtn.BackgroundColor3 = Platform.on and COLOR_ON or COLOR_OFF
end
blockMenuBtn.Activated:Connect(function() setPlatform(not Platform.on) end)
PlatformUI.refresh()

local r6 = newRow()
local function applySize()
    if Platform.part then
        Platform.part.Size = Vector3.new(Config.PlatformSize, Config.PlatformThickness, Config.PlatformSize)
    end
end
addStepper(r6,
    function() return "Tamanho: " .. Config.PlatformSize end,
    function() Config.PlatformSize = math.max(Config.PlatformSizeMin, Config.PlatformSize - 1); applySize() end,
    function() Config.PlatformSize = math.min(Config.PlatformSizeMax, Config.PlatformSize + 1); applySize() end)

-- diagnÃ³stico
local r7 = newRow(120)
DiagLabel = Instance.new("TextLabel")
DiagLabel.Size = UDim2.new(1, 0, 1, 0)
DiagLabel.BackgroundColor3 = Color3.fromRGB(32, 32, 32)
DiagLabel.TextColor3 = Color3.fromRGB(190, 190, 190)
DiagLabel.Font = Enum.Font.Code
DiagLabel.TextSize = 11
DiagLabel.TextWrapped = true
DiagLabel.TextXAlignment = Enum.TextXAlignment.Left
DiagLabel.TextYAlignment = Enum.TextYAlignment.Top
DiagLabel.Text = "diagnÃ³stico"
do
    local c = Instance.new("UICorner")
    c.CornerRadius = UDim.new(0, 6)
    c.Parent = DiagLabel
    local p = Instance.new("UIPadding")
    p.PaddingLeft = UDim.new(0, 4)
    p.PaddingTop = UDim.new(0, 2)
    p.Parent = DiagLabel
end
DiagLabel.Parent = r7

local r8 = newRow()
local close = makeButton(r8, UDim2.new(1, 0, 1, 0), "Descarregar", COLOR_BAD)
close.Activated:Connect(unload)

MENU_H = PAD * 2 + contentH - GAP
