-- ============================================
-- 🔥 lalaoalaHUB - AUTO MOB + SPAWN + AUTO ESPADA
-- ============================================

-- 🚀 Carregando Rayfield
local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
   Name = "⚔️ lalaoalaHUB",
   LoadingTitle = "🚀 Iniciando lalaoalaHUB...",
   LoadingSubtitle = "🔥 Auto Mob • Spawn • Auto Espada",
   Theme = "Dark",
   ConfigurationSaving = {
      Enabled = true,
      FolderName = "lalaoalaHUB",
      FileName = "Settings"
   },
   KeySystem = false
})

-- ============================================
-- 🔧 SERVIÇOS E VARIÁVEIS GLOBAIS
-- ============================================
local Players = game:GetService("Players")
local player = Players.LocalPlayer
local TweenService = game:GetService("TweenService")

-- ⚙️ Configurações
getgenv().AutoMob = false
getgenv().AutoEspada = true
getgenv().DistanciaMaxima = 50
getgenv().DistanciaAtaque = 4
getgenv().AtaqueDelay = 0.25
getgenv().Teleportando = false
getgenv().SpawnAtivo = false
getgenv().AreaSpawn = nil

-- ============================================
-- 🗡️ FUNÇÃO DE AUTO ESPADA
-- ============================================
local function autoEquiparEspada()
    if not getgenv().AutoEspada then return nil end
    
    local char = player.Character
    if not char then return nil end
    
    -- Verifica se já tem espada equipada
    local currentTool = char:FindFirstChildOfClass("Tool")
    if currentTool then
        return currentTool
    end
    
    -- Procura no inventário (Backpack)
    local backpack = player:FindFirstChild("Backpack")
    if not backpack then return nil end
    
    -- Tenta encontrar qualquer ferramenta
    for _, tool in ipairs(backpack:GetChildren()) do
        if tool:IsA("Tool") then
            -- Equipa a primeira ferramenta que encontrar
            tool.Parent = char
            task.wait(0.1)
            
            -- Tenta equipar com o Humanoid
            local humanoid = char:FindFirstChildOfClass("Humanoid")
            if humanoid then
                pcall(function()
                    humanoid:EquipTool(tool)
                end)
            end
            
            print("⚔️ Auto Espada: Equipou " .. tool.Name)
            return tool
        end
    end
    
    return nil
end

-- ============================================
-- 🔄 AUTO ESPADA NO RESPAWN
-- ============================================
player.CharacterAdded:Connect(function(char)
    -- Auto espada quando renasce
    task.wait(1)
    if getgenv().AutoEspada then
        autoEquiparEspada()
    end
    
    -- Sistema de spawn automático
    if getgenv().SpawnAtivo and getgenv().AreaSpawn then
        print("🔄 Personagem morreu! Voltando ao spawn...")
        
        task.wait(2)
        
        local root = char:WaitForChild("HumanoidRootPart", 5)
        if root then
            getgenv().Teleportando = true
            root.CFrame = getgenv().AreaSpawn.pos
            task.wait(1)
            getgenv().Teleportando = false
            
            -- Auto espada novamente após teleporte
            if getgenv().AutoEspada then
                task.wait(0.5)
                autoEquiparEspada()
            end
            
            Rayfield:Notify({
                Title = "🔄 Spawn Automático",
                Content = string.format("Voltando para %s", getgenv().AreaSpawn.nome),
                Duration = 4
            })
        end
    end
end)

-- ============================================
-- 🧠 FUNÇÕES AUXILIARES
-- ============================================
local function getChar() 
    return player.Character 
end

local function getRoot(c) 
    return c and c:FindFirstChild("HumanoidRootPart") 
end

-- ============================================
-- 👹 DETECÇÃO DE MOBS
-- ============================================
local function validMob(m)
    if not (m and m:IsA("Model") and 
           m:FindFirstChild("Humanoid") and
           m:FindFirstChild("HumanoidRootPart") and 
           m.Humanoid.Health > 0) then
        return false
    end
    
    if Players:GetPlayerFromCharacter(m) then 
        return false 
    end
    
    local nome = m.Name:lower()
    if nome:find("dummy") or nome:find("npc") or nome:find("training") or 
       nome:find("treinamento") or nome:find("boss") then
        return false
    end
    
    return true
end

-- ============================================
-- 🎯 ENCONTRAR MOB MAIS PRÓXIMO
-- ============================================
local function getMobMaisProximo()
    local char = getChar()
    local root = getRoot(char)
    if not root then return nil end
    
    local posJogador = root.Position
    local mobProximo = nil
    local menorDistancia = getgenv().DistanciaMaxima + 1
    
    for _, objeto in ipairs(workspace:GetDescendants()) do
        if validMob(objeto) then
            local distancia = (objeto.HumanoidRootPart.Position - posJogador).Magnitude
            
            if distancia <= getgenv().DistanciaMaxima and distancia < menorDistancia then
                menorDistancia = distancia
                mobProximo = objeto
            end
        end
    end
    
    return mobProximo
end

-- ============================================
-- ⚔️ LOOP PRINCIPAL DO AUTO MOB
-- ============================================
task.spawn(function()
    while task.wait() do
        if not getgenv().AutoMob or getgenv().Teleportando then 
            continue 
        end
        
        local char = getChar()
        local root = getRoot(char)
        if not root then 
            task.wait(1)
            continue 
        end
        
        -- Tenta equipar espada se não tiver
        if getgenv().AutoEspada then
            local tool = char:FindFirstChildOfClass("Tool")
            if not tool then
                autoEquiparEspada()
            end
        end
        
        local mob = getMobMaisProximo()
        
        if mob then
            root.CFrame = mob.HumanoidRootPart.CFrame * CFrame.new(0, -2, getgenv().DistanciaAtaque)
            
            local tool = char:FindFirstChildOfClass("Tool")
            if tool then 
                tool:Activate() 
            end
            
            task.wait(getgenv().AtaqueDelay)
        else
            task.wait(0.5)
        end
    end
end)

-- ============================================
-- 🗺️ CONFIGURAÇÃO DAS ÁREAS
-- ============================================
local Areas = {
    { nome = "🏕️ OuterCave", nivelMin = 1, nivelMax = 20, pos = CFrame.new(-99.6, 27.5, 134.9) },
    { nome = "🌳 Forest", nivelMin = 20, nivelMax = 40, pos = CFrame.new(-64.4, 26.5, -82.3) },
    { nome = "⛰️ Mountain", nivelMin = 40, nivelMax = 60, pos = CFrame.new(-108.2, 77.8, 104.7) },
    { nome = "🕳️ Caves", nivelMin = 60, nivelMax = 80, pos = CFrame.new(-147.6, 37.4, 185.1) },
    { nome = "🗡️ AssassinsHideout", nivelMin = 80, nivelMax = 100, pos = CFrame.new(-163.7, 62.4, 187.9) },
    { nome = "🏛️ MaxosTemple", nivelMin = 100, nivelMax = 150, pos = CFrame.new(103.5, 32.5, 26.1) },
    { nome = "🗼 LegendaryTower", nivelMin = 150, nivelMax = 200, pos = CFrame.new(55.0, 58.2, -169.1) },
    { nome = "🌿 VerdantDen", nivelMin = 200, nivelMax = 250, pos = CFrame.new(-273.1, 26.9, -120.0) },
    { nome = "⛏️ Mines", nivelMin = 250, nivelMax = 300, pos = CFrame.new(134.4, 27.5, 208.6) },
    { nome = "☁️ SkyTemple", nivelMin = 300, nivelMax = 400, pos = CFrame.new(144.9, 29.0, -239.0) },
    { nome = "🏰 DeeperDungeon", nivelMin = 400, nivelMax = 500, pos = CFrame.new(358.3, -5.7, 33.5) },
    { nome = "⚙️ MetalIsland", nivelMin = 500, nivelMax = 600, pos = CFrame.new(-325.9, 27.7, 9483.8) },
    { nome = "🏭 MetalFacility", nivelMin = 600, nivelMax = 700, pos = CFrame.new(-366.0, 29.7, 9549.8) },
    { nome = "🐉 DragonsLanding", nivelMin = 700, nivelMax = 800, pos = CFrame.new(-644.3, 29.1, 8777.9) }
}

-- ============================================
-- 🚀 FUNÇÃO DE TELEPORTE (ATIVA SPAWN)
-- ============================================
local function definirSpawn(area)
    local char = getChar()
    if not char then
        Rayfield:Notify({
            Title = "❌ Erro",
            Content = "Personagem não encontrado!",
            Duration = 2
        })
        return
    end
    
    local root = getRoot(char)
    if not root then
        Rayfield:Notify({
            Title = "❌ Erro",
            Content = "HumanoidRootPart não encontrado!",
            Duration = 2
        })
        return
    end
    
    getgenv().Teleportando = true
    
    if getgenv().TweenAtual then
        getgenv().TweenAtual:Cancel()
    end
    
    local tween = TweenService:Create(root, TweenInfo.new(1.2), {CFrame = area.pos})
    getgenv().TweenAtual = tween
    tween:Play()
    tween.Completed:Wait()
    root.CFrame = area.pos
    
    -- ATIVA O SPAWN AUTOMÁTICO
    getgenv().SpawnAtivo = true
    getgenv().AreaSpawn = area
    
    task.wait(1)
    getgenv().Teleportando = false
    
    -- Auto espada após teleporte
    if getgenv().AutoEspada then
        task.wait(0.5)
        autoEquiparEspada()
    end
    
    Rayfield:Notify({
        Title = "📍 Spawn Definido",
        Content = string.format("%s\n✅ lalaoalaHUB ativo!", area.nome),
        Duration = 4
    })
end

-- ============================================
-- 🎨 INTERFACE - AUTO MOB
-- ============================================
local AutoMobTab = Window:CreateTab("⚔️ Auto Mob", 4483362458)

AutoMobTab:CreateSection("🔥 CONTROLE DO AUTO MOB")

AutoMobTab:CreateToggle({
    Name = "👹 ATIVAR AUTO MOB",
    CurrentValue = false,
    Callback = function(valor)
        getgenv().AutoMob = valor
    end
})

AutoMobTab:CreateSection("🗡️ AUTO ESPADA")

AutoMobTab:CreateToggle({
    Name = "⚔️ ATIVAR AUTO ESPADA",
    CurrentValue = true,
    Callback = function(valor)
        getgenv().AutoEspada = valor
        if valor then
            task.spawn(autoEquiparEspada)
            Rayfield:Notify({
                Title = "✅ Auto Espada",
                Content = "Equipamento automático ativo!",
                Duration = 2
            })
        else
            Rayfield:Notify({
                Title = "⛔ Auto Espada",
                Content = "Desativado",
                Duration = 2
            })
        end
    end
})

AutoMobTab:CreateButton({
    Name = "🔧 EQUIPAR ESPADA AGORA",
    Callback = function()
        local result = autoEquiparEspada()
        if result then
            Rayfield:Notify({
                Title = "✅ Espada equipada",
                Content = result.Name,
                Duration = 2
            })
        else
            Rayfield:Notify({
                Title = "❌ Sem espada",
                Content = "Nenhuma ferramenta encontrada",
                Duration = 2
            })
        end
    end
})

AutoMobTab:CreateSection("📏 CONFIGURAÇÕES")

AutoMobTab:CreateSlider({
    Name = "🎯 DISTÂNCIA MÁXIMA",
    Range = {10, 200},
    Increment = 5,
    CurrentValue = 50,
    Callback = function(v) getgenv().DistanciaMaxima = v end
})

AutoMobTab:CreateSlider({
    Name = "⚔️ DISTÂNCIA DE ATAQUE",
    Range = {0, 10},
    Increment = 0.5,
    CurrentValue = 4,
    Callback = function(v) getgenv().DistanciaAtaque = v end
})

AutoMobTab:CreateSlider({
    Name = "⏱️ DELAY ENTRE ATAQUES",
    Range = {0.1, 1},
    Increment = 0.05,
    CurrentValue = 0.25,
    Callback = function(v) getgenv().AtaqueDelay = v end
})

-- ============================================
-- 🎨 INTERFACE - SPAWN
-- ============================================
local SpawnTab = Window:CreateTab("🔄 Spawn", 4483345998)

SpawnTab:CreateSection("🎯 lalaoalaHUB - SPAWN AUTOMÁTICO")
SpawnTab:CreateLabel("⚠️ Clique 1x e tudo automático!")

for i, area in ipairs(Areas) do
    SpawnTab:CreateButton({
        Name = string.format("%s [Nv %d-%d]", area.nome, area.nivelMin, area.nivelMax),
        Callback = function()
            definirSpawn(area)
        end
    })
end

SpawnTab:CreateSection("⚙️ CONTROLE DO SPAWN")

SpawnTab:CreateButton({
    Name = "⏹️ DESATIVAR SPAWN",
    Callback = function()
        getgenv().SpawnAtivo = false
        getgenv().AreaSpawn = nil
        Rayfield:Notify({
            Title = "⏹️ Spawn desativado",
            Content = "Não vou mais voltar após morrer",
            Duration = 3
        })
    end
})

-- ============================================
-- 📊 STATUS
-- ============================================
local StatusTab = Window:CreateTab("📊 Status", 4483345998)

StatusTab:CreateSection("📡 INFORMAÇÕES lalaoalaHUB")

local StatusLabel = StatusTab:CreateLabel("Carregando...")

task.spawn(function()
    while task.wait(2) do
        local char = getChar()
        local tool = char and char:FindFirstChildOfClass("Tool")
        
        local autoMobStatus = getgenv().AutoMob and "🟢 ATIVO" or "🔴 INATIVO"
        local autoEspadaStatus = getgenv().AutoEspada and "✅ ATIVO" or "❌ INATIVO"
        local spawnStatus = getgenv().SpawnAtivo and "✅ ATIVO" or "❌ INATIVO"
        local areaSpawn = getgenv().AreaSpawn and getgenv().AreaSpawn.nome or "Nenhuma"
        local mobAtual = getMobMaisProximo()
        local mobInfo = mobAtual and "🎯 " .. mobAtual.Name or "⏳ Procurando..."
        
        StatusLabel:Set(string.format([[
╔══════════════════════════════════╗
║         📊 lalaoalaHUB            ║
╠══════════════════════════════════╣
║
║  ⚔️ Auto Mob: %s
║  🗡️ Auto Espada: %s
║  🔪 Espada atual: %s
║  🔄 Spawn Auto: %s
║  📍 Área Spawn: %s
║  🎯 Alvo: %s
║
║  💡 lalaoalaHUB - Tudo automático!
║
╚══════════════════════════════════╝
]],
            autoMobStatus,
            autoEspadaStatus,
            tool and tool.Name or "Nenhuma",
            spawnStatus,
            areaSpawn,
            mobInfo
        ))
    end
end)

-- ============================================
-- 🎉 FINALIZAÇÃO
-- ============================================
Rayfield:Notify({
    Title = "⚔️ lalaoalaHUB",
    Content = "Auto Mob • Spawn • Auto Espada",
    Duration = 5
})

-- Auto espada inicial
task.spawn(function()
    task.wait(2)
    if getgenv().AutoEspada then
        autoEquiparEspada()
    end
end)
