--[[
    PvP BM - AIMBOT + ESP + TELEPORTE (VERSÃO LENTA)
    Blox Fruits - Teleporte suave e lento para não bugar
]]

-- Variáveis Globais
local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local Camera = workspace.CurrentCamera

-- Configurações
local AimbotEnabled = false
local ESPEnabled = false
local SelectedPlayer = nil
local ESPObjects = {}
local Teleporting = false

-- Criar GUI (MENU COMPACTO)
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "PvPBM"
ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")

local MainFrame = Instance.new("Frame")
MainFrame.Size = UDim2.new(0, 220, 0, 380)
MainFrame.Position = UDim2.new(0.5, -110, 0.5, -190)
MainFrame.BackgroundColor3 = Color3.fromRGB(15, 15, 25)
MainFrame.BackgroundTransparency = 0.08
MainFrame.BorderSizePixel = 0
MainFrame.ClipsDescendants = true
MainFrame.Parent = ScreenGui

-- Tornar o Frame arrastável
local Dragging = false
local DragStart = nil
local StartPos = nil

MainFrame.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        Dragging = true
        DragStart = input.Position
        StartPos = MainFrame.Position
    end
end)

MainFrame.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        Dragging = false
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if Dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
        local Delta = input.Position - DragStart
        MainFrame.Position = UDim2.new(StartPos.X.Scale, StartPos.X.Offset + Delta.X, StartPos.Y.Scale, StartPos.Y.Offset + Delta.Y)
    end
end)

-- Barra de Título
local TitleBar = Instance.new("Frame")
TitleBar.Size = UDim2.new(1, 0, 0, 32)
TitleBar.BackgroundColor3 = Color3.fromRGB(255, 50, 50)
TitleBar.BorderSizePixel = 0
TitleBar.Parent = MainFrame

TitleBar.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        Dragging = true
        DragStart = input.Position
        StartPos = MainFrame.Position
    end
end)

TitleBar.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1 then
        Dragging = false
    end
end)

local Title = Instance.new("TextLabel")
Title.Size = UDim2.new(1, -70, 1, 0)
Title.Position = UDim2.new(0, 8, 0, 0)
Title.BackgroundTransparency = 1
Title.Text = "⚔️ PvP BM ⚔️"
Title.TextColor3 = Color3.fromRGB(255, 255, 255)
Title.Font = Enum.Font.GothamBold
Title.TextSize = 14
Title.TextXAlignment = Enum.TextXAlignment.Left
Title.Parent = TitleBar

-- Botão Minimizar
local MinimizeBtn = Instance.new("TextButton")
MinimizeBtn.Size = UDim2.new(0, 30, 1, 0)
MinimizeBtn.Position = UDim2.new(1, -60, 0, 0)
MinimizeBtn.BackgroundTransparency = 1
MinimizeBtn.Text = "−"
MinimizeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
MinimizeBtn.TextSize = 22
MinimizeBtn.Font = Enum.Font.GothamBold
MinimizeBtn.Parent = TitleBar

-- Botão Fechar
local CloseBtn = Instance.new("TextButton")
CloseBtn.Size = UDim2.new(0, 30, 1, 0)
CloseBtn.Position = UDim2.new(1, -30, 0, 0)
CloseBtn.BackgroundTransparency = 1
CloseBtn.Text = "✕"
CloseBtn.TextColor3 = Color3.fromRGB(255, 100, 100)
CloseBtn.TextSize = 16
CloseBtn.Font = Enum.Font.GothamBold
CloseBtn.Parent = TitleBar

-- Container do conteúdo
local ContentContainer = Instance.new("Frame")
ContentContainer.Size = UDim2.new(1, 0, 1, -32)
ContentContainer.Position = UDim2.new(0, 0, 0, 32)
ContentContainer.BackgroundTransparency = 1
ContentContainer.Parent = MainFrame

-- ScrollFrame
local ScrollFrame = Instance.new("ScrollingFrame")
ScrollFrame.Size = UDim2.new(1, 0, 1, 0)
ScrollFrame.BackgroundTransparency = 1
ScrollFrame.BorderSizePixel = 0
ScrollFrame.ScrollBarThickness = 4
ScrollFrame.CanvasSize = UDim2.new(0, 0, 0, 430)
ScrollFrame.Parent = ContentContainer

local UIListLayout = Instance.new("UIListLayout")
UIListLayout.Padding = UDim.new(0, 5)
UIListLayout.SortOrder = Enum.SortOrder.LayoutOrder
UIListLayout.Parent = ScrollFrame

-- ========== INTERFACE ==========

-- Status
local StatusLabel = Instance.new("TextLabel")
StatusLabel.Size = UDim2.new(0.95, 0, 0, 30)
StatusLabel.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
StatusLabel.Text = "Status: OK"
StatusLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
StatusLabel.Font = Enum.Font.Gotham
StatusLabel.TextSize = 10
StatusLabel.Parent = ScrollFrame

-- Alvo
local TargetLabel = Instance.new("TextLabel")
TargetLabel.Size = UDim2.new(0.95, 0, 0, 30)
TargetLabel.BackgroundColor3 = Color3.fromRGB(30, 30, 40)
TargetLabel.Text = "🎯 Alvo: Nenhum"
TargetLabel.TextColor3 = Color3.fromRGB(255, 200, 100)
TargetLabel.Font = Enum.Font.Gotham
TargetLabel.TextSize = 10
TargetLabel.Parent = ScrollFrame

-- Botões principais
local AimbotBtn = Instance.new("TextButton")
AimbotBtn.Size = UDim2.new(0.95, 0, 0, 32)
AimbotBtn.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
AimbotBtn.BackgroundTransparency = 0.3
AimbotBtn.BorderSizePixel = 0
AimbotBtn.Text = "🎯 ATIVAR AIMBOT"
AimbotBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
AimbotBtn.Font = Enum.Font.GothamSemibold
AimbotBtn.TextSize = 12
AimbotBtn.Parent = ScrollFrame

local ESPBtn = Instance.new("TextButton")
ESPBtn.Size = UDim2.new(0.95, 0, 0, 32)
ESPBtn.BackgroundColor3 = Color3.fromRGB(50, 100, 200)
ESPBtn.BackgroundTransparency = 0.3
ESPBtn.BorderSizePixel = 0
ESPBtn.Text = "👁️ ATIVAR ESP"
ESPBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
ESPBtn.Font = Enum.Font.GothamSemibold
ESPBtn.TextSize = 12
ESPBtn.Parent = ScrollFrame

-- Botão TELEPORTE
local TeleportBtn = Instance.new("TextButton")
TeleportBtn.Size = UDim2.new(0.95, 0, 0, 32)
TeleportBtn.BackgroundColor3 = Color3.fromRGB(100, 50, 150)
TeleportBtn.BackgroundTransparency = 0.3
TeleportBtn.BorderSizePixel = 0
TeleportBtn.Text = "🚀 TELEPORTAR (LENTO)"
TeleportBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
TeleportBtn.Font = Enum.Font.GothamSemibold
TeleportBtn.TextSize = 11
TeleportBtn.Parent = ScrollFrame

-- Separador
local Separator = Instance.new("Frame")
Separator.Size = UDim2.new(0.95, 0, 0, 1)
Separator.BackgroundColor3 = Color3.fromRGB(100, 100, 150)
Separator.BorderSizePixel = 0
Separator.Parent = ScrollFrame

-- Lista de Jogadores
local PlayerListTitle = Instance.new("TextLabel")
PlayerListTitle.Size = UDim2.new(0.95, 0, 0, 20)
PlayerListTitle.BackgroundTransparency = 1
PlayerListTitle.Text = "📋 JOGADORES:"
PlayerListTitle.TextColor3 = Color3.fromRGB(200, 200, 200)
PlayerListTitle.Font = Enum.Font.GothamBold
PlayerListTitle.TextSize = 11
PlayerListTitle.TextXAlignment = Enum.TextXAlignment.Left
PlayerListTitle.Parent = ScrollFrame

local PlayerListScroll = Instance.new("ScrollingFrame")
PlayerListScroll.Size = UDim2.new(0.95, 0, 0, 130)
PlayerListScroll.BackgroundColor3 = Color3.fromRGB(25, 25, 35)
PlayerListScroll.BorderSizePixel = 0
PlayerListScroll.ScrollBarThickness = 3
PlayerListScroll.CanvasSize = UDim2.new(0, 0, 0, 0)
PlayerListScroll.Parent = ScrollFrame

local PlayerListLayout = Instance.new("UIListLayout")
PlayerListLayout.Padding = UDim.new(0, 3)
PlayerListLayout.SortOrder = Enum.SortOrder.LayoutOrder
PlayerListLayout.Parent = PlayerListScroll

-- ========== FUNÇÕES ==========

-- Função para obter a posição do CENTRO do personagem
local function GetCenterPosition(player)
    local character = player.Character
    if not character then return nil end
    
    local hrp = character:FindFirstChild("HumanoidRootPart")
    if hrp then
        return hrp.Position
    end
    
    local torso = character:FindFirstChild("UpperTorso") or character:FindFirstChild("Torso")
    if torso then
        return torso.Position
    end
    
    local head = character:FindFirstChild("Head")
    if head then
        return head.Position - Vector3.new(0, 1, 0)
    end
    
    return nil
end

-- Função para obter a posição do jogador para teleporte
local function GetPlayerPosition(player)
    local character = player.Character
    if not character then return nil end
    local hrp = character:FindFirstChild("HumanoidRootPart")
    if not hrp then return nil end
    return hrp.Position
end

-- ========== FUNÇÃO DE TELEPORTE BEM LENTO ==========
local function TeleportToPlayer(targetPlayer)
    if Teleporting then
        StatusLabel.Text = "⏳ Já está teleportando..."
        return false
    end
    
    if not targetPlayer then
        StatusLabel.Text = "❌ Nenhum alvo selecionado!"
        return false
    end
    
    local targetPos = GetPlayerPosition(targetPlayer)
    if not targetPos then
        StatusLabel.Text = "❌ Alvo não tem personagem no jogo!"
        return false
    end
    
    local character = LocalPlayer.Character
    if not character then
        StatusLabel.Text = "❌ Seu personagem não está no jogo!"
        return false
    end
    
    local hrp = character:FindFirstChild("HumanoidRootPart")
    if not hrp then
        StatusLabel.Text = "❌ Erro ao encontrar seu personagem!"
        return false
    end
    
    local humanoid = character:FindFirstChild("Humanoid")
    if not humanoid then
        StatusLabel.Text = "❌ Humanoid não encontrado!"
        return false
    end
    
    Teleporting = true
    
    -- Salvar estado original
    local originalWalkSpeed = humanoid.WalkSpeed
    local originalJumpPower = humanoid.JumpPower
    local originalPlatformStand = humanoid.PlatformStand
    
    -- Configurar para movimento LENTO (velocidade reduzida)
    humanoid.PlatformStand = true
    humanoid.WalkSpeed = 30 -- Velocidade bem mais lenta (antes 80)
    humanoid.JumpPower = 0
    
    StatusLabel.Text = "🚀 Movendo-se lentamente para " .. targetPlayer.Name .. "..."
    
    -- Calcular distância
    local startPos = hrp.Position
    local distance = (startPos - targetPos).Magnitude
    
    -- Calcular tempo BASEADO NA DISTÂNCIA (mais lento)
    -- Quanto maior a distância, mais tempo vai demorar
    local duration = math.min(math.max(distance / 25, 3), 10) -- Entre 3 e 10 segundos
    
    -- Mostrar no status quanto tempo vai demorar
    StatusLabel.Text = string.format("🚀 Teleportando... (%.1f segundos)", duration)
    
    -- Criar tween para movimento BEM LENTO
    local tweenInfo = TweenInfo.new(
        duration,
        Enum.EasingStyle.Linear,
        Enum.EasingDirection.Out
    )
    
    local tween = TweenService:Create(hrp, tweenInfo, {CFrame = CFrame.new(targetPos + Vector3.new(0, 3, 0))})
    
    -- Efeito visual durante o movimento
    local bodyVelocity = Instance.new("BodyVelocity")
    bodyVelocity.MaxForce = Vector3.new(100000, 100000, 100000)
    bodyVelocity.Velocity = Vector3.new(0, 0, 0)
    bodyVelocity.Parent = hrp
    
    local trailAttachment = Instance.new("Attachment")
    trailAttachment.Parent = hrp
    
    local trail = Instance.new("Trail")
    trail.Parent = trailAttachment
    trail.Color = ColorSequence.new(Color3.fromRGB(255, 50, 50))
    trail.Lifetime = 0.8
    trail.WidthScale = NumberSequence.new(1)
    
    local particleAttachment = Instance.new("Attachment")
    particleAttachment.Parent = hrp
    
    local particles = Instance.new("ParticleEmitter")
    particles.Parent = particleAttachment
    particles.Texture = "rbxasset://textures/particles/sparkles_main.dds"
    particles.Rate = 150
    particles.Lifetime = NumberRange.new(0.5)
    particles.SpreadAngle = Vector2.new(360, 360)
    particles.VelocityInheritance = 0
    particles.Speed = NumberRange.new(3)
    
    -- Executar movimento
    tween:Play()
    
    -- Atualizar a velocidade durante o movimento
    local connection
    connection = RunService.RenderStepped:Connect(function()
        if not hrp or not hrp.Parent then
            if connection then connection:Disconnect() end
            return
        end
        -- Velocidade reduzida para movimento suave
        local direction = (targetPos - hrp.Position).Unit
        bodyVelocity.Velocity = direction * 25 -- Velocidade reduzida
    end)
    
    -- Aguardar conclusão
    tween.Completed:Wait()
    
    -- Limpar
    if connection then connection:Disconnect() end
    bodyVelocity:Destroy()
    trail:Destroy()
    trailAttachment:Destroy()
    particles:Destroy()
    particleAttachment:Destroy()
    
    -- Pequena pausa e correção final
    task.wait(0.3)
    pcall(function()
        hrp.CFrame = CFrame.new(targetPos + Vector3.new(0, 3, 0))
    end)
    
    -- Restaurar estado original
    humanoid.PlatformStand = originalPlatformStand
    humanoid.WalkSpeed = originalWalkSpeed
    humanoid.JumpPower = originalJumpPower
    
    Teleporting = false
    StatusLabel.Text = "✅ Chegou em " .. targetPlayer.Name
    
    -- Efeito de chegada
    pcall(function()
        local arrivalParts = Instance.new("ParticleEmitter")
        arrivalParts.Parent = hrp
        arrivalParts.Texture = "rbxasset://textures/particles/sparkles_main.dds"
        arrivalParts.Rate = 200
        arrivalParts.Lifetime = NumberRange.new(0.5)
        arrivalParts.SpreadAngle = Vector2.new(360, 360)
        
        task.delay(0.5, function()
            arrivalParts:Destroy()
        end)
    end)
    
    return true
end

-- ========== AIMBOT - MIRA NO CENTRO ==========
local function UpdateAimbot()
    if not AimbotEnabled or not SelectedPlayer then return end
    
    local character = LocalPlayer.Character
    if not character then return end
    
    local centerPos = GetCenterPosition(SelectedPlayer)
    if not centerPos then return end
    
    local direction = (centerPos - Camera.CFrame.Position).Unit
    local newCFrame = CFrame.lookAt(Camera.CFrame.Position, Camera.CFrame.Position + direction)
    Camera.CFrame = Camera.CFrame:Lerp(newCFrame, 0.35)
end

-- ESP
local function CreateBox(player)
    local character = player.Character
    if not character then return end
    if ESPObjects[player] then ClearESP(player) end
    
    local box = Instance.new("BoxHandleAdornment")
    box.Size = Vector3.new(3.5, 4.5, 2.5)
    box.Color3 = Color3.fromRGB(255, 0, 0)
    box.Transparency = 0.4
    box.AlwaysOnTop = true
    box.ZIndex = 10
    box.Adornee = character
    box.Parent = ScreenGui
    
    local billboard = Instance.new("BillboardGui")
    billboard.Size = UDim2.new(0, 150, 0, 35)
    billboard.StudsOffset = Vector3.new(0, 2.5, 0)
    billboard.AlwaysOnTop = true
    billboard.Parent = character
    
    local nameLabel = Instance.new("TextLabel")
    nameLabel.Size = UDim2.new(1, 0, 0, 18)
    nameLabel.BackgroundTransparency = 1
    nameLabel.Text = player.Name
    nameLabel.TextColor3 = player == SelectedPlayer and Color3.fromRGB(255, 255, 0) or Color3.fromRGB(255, 255, 255)
    nameLabel.TextStrokeTransparency = 0.2
    nameLabel.Font = Enum.Font.GothamBold
    nameLabel.TextSize = 11
    nameLabel.Parent = billboard
    
    local distanceLabel = Instance.new("TextLabel")
    distanceLabel.Size = UDim2.new(1, 0, 0, 15)
    distanceLabel.Position = UDim2.new(0, 0, 1, -15)
    distanceLabel.BackgroundTransparency = 1
    distanceLabel.Text = "0"
    distanceLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
    distanceLabel.Font = Enum.Font.Gotham
    distanceLabel.TextSize = 9
    distanceLabel.Parent = billboard
    
    ESPObjects[player] = {Box = box, Billboard = billboard, NameLabel = nameLabel, DistanceLabel = distanceLabel}
end

local function ClearESP(player)
    if ESPObjects[player] then
        if ESPObjects[player].Box then ESPObjects[player].Box:Destroy() end
        if ESPObjects[player].Billboard then ESPObjects[player].Billboard:Destroy() end
        ESPObjects[player] = nil
    end
end

local function ClearAllESP()
    for player, _ in pairs(ESPObjects) do
        ClearESP(player)
    end
end

local function UpdateESP()
    if not ESPEnabled then ClearAllESP(); return end
    
    local character = LocalPlayer.Character
    local hrp = character and character:FindFirstChild("HumanoidRootPart")
    
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            local playerChar = player.Character
            if playerChar and playerChar:FindFirstChild("HumanoidRootPart") then
                if not ESPObjects[player] then
                    CreateBox(player)
                elseif hrp and ESPObjects[player].DistanceLabel then
                    local playerHrp = playerChar:FindFirstChild("HumanoidRootPart")
                    if playerHrp then
                        local distance = (hrp.Position - playerHrp.Position).Magnitude
                        ESPObjects[player].DistanceLabel.Text = string.format("%.0f", distance)
                        if ESPObjects[player].NameLabel then
                            ESPObjects[player].NameLabel.TextColor3 = player == SelectedPlayer and Color3.fromRGB(255, 255, 0) or Color3.fromRGB(255, 255, 255)
                        end
                        if ESPObjects[player].Box then
                            local color = distance < 50 and Color3.fromRGB(255, 0, 0) or (distance < 100 and Color3.fromRGB(255, 165, 0) or Color3.fromRGB(0, 255, 0))
                            ESPObjects[player].Box.Color3 = color
                        end
                    end
                end
            else
                ClearESP(player)
            end
        end
    end
end

-- Atualizar lista de jogadores
local function UpdatePlayerList()
    for _, btn in pairs(PlayerListScroll:GetChildren()) do
        if btn:IsA("TextButton") then btn:Destroy() end
    end
    
    local playerCount = 0
    for _, player in pairs(Players:GetPlayers()) do
        if player ~= LocalPlayer then
            playerCount = playerCount + 1
            local playerBtn = Instance.new("TextButton")
            playerBtn.Size = UDim2.new(1, 0, 0, 28)
            playerBtn.BackgroundColor3 = player == SelectedPlayer and Color3.fromRGB(255, 100, 50) or Color3.fromRGB(40, 40, 50)
            playerBtn.BackgroundTransparency = 0.2
            playerBtn.BorderSizePixel = 0
            playerBtn.Text = player.Name
            playerBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
            playerBtn.Font = Enum.Font.Gotham
            playerBtn.TextSize = 11
            playerBtn.Parent = PlayerListScroll
            
            local distLabel = Instance.new("TextLabel")
            distLabel.Size = UDim2.new(0, 50, 1, 0)
            distLabel.Position = UDim2.new(1, -55, 0, 0)
            distLabel.BackgroundTransparency = 1
            distLabel.Text = "..."
            distLabel.TextColor3 = Color3.fromRGB(150, 150, 150)
            distLabel.Font = Enum.Font.Gotham
            distLabel.TextSize = 10
            distLabel.TextXAlignment = Enum.TextXAlignment.Right
            distLabel.Parent = playerBtn
            
            local quickTeleport = Instance.new("TextButton")
            quickTeleport.Size = UDim2.new(0, 25, 1, 0)
            quickTeleport.Position = UDim2.new(1, -30, 0, 0)
            quickTeleport.BackgroundTransparency = 1
            quickTeleport.Text = "🚀"
            quickTeleport.TextColor3 = Color3.fromRGB(100, 200, 255)
            quickTeleport.TextSize = 14
            quickTeleport.Font = Enum.Font.GothamBold
            quickTeleport.Parent = playerBtn
            
            quickTeleport.MouseButton1Click:Connect(function()
                TeleportToPlayer(player)
            end)
            
            task.spawn(function()
                while playerBtn and playerBtn.Parent do
                    local char = LocalPlayer.Character
                    local pChar = player.Character
                    if char and pChar then
                        local hrp = char:FindFirstChild("HumanoidRootPart")
                        local phrp = pChar:FindFirstChild("HumanoidRootPart")
                        if hrp and phrp then
                            local dist = (h
