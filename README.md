-- ============================================
-- 🔥 AUTO MOB STANDALONE | Extraído do lalaoalaHUB
-- ============================================

-- 🚀 Carregando Rayfield
local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
   Name = "⚔️ Auto Mob Standalone",
   LoadingTitle = "🚀 Iniciando Auto Mob...",
   LoadingSubtitle = "🔥 Farm Automático com Limite de Distância",
   Theme = "Dark",
   ConfigurationSaving = {
      Enabled = true,
      FolderName = "AutoMobConfig",
      FileName = "Settings"
   },
   KeySystem = false
})

-- ============================================
-- 🔧 SERVIÇOS E VARIÁVEIS GLOBAIS
-- ============================================
local Players = game:GetService("Players")
local player = Players.LocalPlayer

-- ⚙️ Configurações (use getgenv() para persistência)
getgenv().AutoMob = false
getgenv().DistanciaMaxima = 50  -- <- VARIÁVEL DE LIMITE DE DISTÂNCIA (em studs)
getgenv().DistanciaAtaque = 4    -- Distância para ficar do mob
getgenv().AtaqueDelay = 0.25     -- Velocidade do ataque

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
-- 👹 DETECÇÃO DE MOBS (COM FILTRO MELHORADO)
-- ============================================
local function validMob(m)
    -- Verifica se é um modelo válido
    if not (m and m:IsA("Model") and 
           m:FindFirstChild("Humanoid") and
           m:FindFirstChild("HumanoidRootPart") and 
           m.Humanoid.Health > 0) then
        return false
    end
    
    -- Ignora jogadores
    if Players:GetPlayerFromCharacter(m) then 
        return false 
    end
    
    -- Ignora NPCs comuns (opcional - ajuste conforme o jogo)
    local nome = m.Name:lower()
    if nome:find("dummy") or nome:find("npc") or nome:find("training") or 
       nome:find("treinamento") or nome:find("boss") then
        return false
    end
    
    return true
end

-- ============================================
-- 🎯 ENCONTRAR MOB MAIS PRÓXIMO (COM LIMITE DE DISTÂNCIA)
-- ============================================
local function getMobMaisProximo()
    local char = getChar()
    local root = getRoot(char)
    if not root then return nil end
    
    local posJogador = root.Position
    local mobProximo = nil
    local menorDistancia = getgenv().DistanciaMaxima + 1 -- Começa maior que o limite
    
    -- Procura por mobs no Workspace
    for _, objeto in ipairs(workspace:GetDescendants()) do
        if validMob(objeto) then
            local distancia = (objeto.HumanoidRootPart.Position - posJogador).Magnitude
            
            -- Só considera se estiver DENTRO do limite máximo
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
        -- Só executa se o Auto Mob estiver ativado
        if not getgenv().AutoMob then 
            continue 
        end
        
        -- Pega o personagem
        local char = getChar()
        local root = getRoot(char)
        if not root then 
            task.wait(1) -- Aguarda se o personagem não existir
            continue 
        end
        
        -- Encontra o mob mais próximo (já respeitando o limite de distância)
        local mob = getMobMaisProximo()
        
        if mob then
            -- Move para o mob (com a distância configurada)
            root.CFrame = mob.HumanoidRootPart.CFrame * CFrame.new(0, -2, getgenv().DistanciaAtaque)
            
            -- Tenta atacar com a ferramenta equipada
            local tool = char:FindFirstChildOfClass("Tool")
            if tool then 
                tool:Activate() 
            end
            
            -- Aguarda o delay entre ataques
            task.wait(getgenv().AtaqueDelay)
        else
            -- Se não encontrou mob no alcance, não faz nada
            -- (opcional: pode parar o movimento)
            task.wait(0.5)
        end
    end
end)

-- ============================================
-- 🎨 INTERFACE RAYFIELD
-- ============================================
local MainTab = Window:CreateTab("⚔️ Auto Mob", 4483362458)

-- Seção Principal
MainTab:CreateSection("🔥 CONTROLE DO AUTO MOB")

-- TOGGLE: Liga/Desliga o Auto Mob
MainTab:CreateToggle({
    Name = "👹 ATIVAR AUTO MOB",
    CurrentValue = false,
    Callback = function(valor)
        getgenv().AutoMob = valor
        if valor then
            Rayfield:Notify({
                Title = "✅ Auto Mob",
                Content = "Auto Mob ATIVADO!",
                Duration = 2
            })
        else
            Rayfield:Notify({
                Title = "⛔ Auto Mob",
                Content = "Auto Mob DESATIVADO!",
                Duration = 2
            })
        end
    end
})

-- Seção de Distâncias
MainTab:CreateSection("📏 CONFIGURAÇÕES DE DISTÂNCIA")

-- SLIDER: Distância Máxima (limite que você pediu)
MainTab:CreateSlider({
    Name = "🎯 DISTÂNCIA MÁXIMA (studs)",
    Range = {10, 200},  -- Mínimo 10, Máximo 200 studs
    Increment = 5,
    CurrentValue = 50,
    Callback = function(valor)
        getgenv().DistanciaMaxima = valor
        print("📏 Distância máxima ajustada para: " .. valor .. " studs")
    end
})

-- SLIDER: Distância de Ataque (quão perto do mob ficar)
MainTab:CreateSlider({
    Name = "⚔️ DISTÂNCIA DE ATAQUE (studs)",
    Range = {0, 10},
    Increment = 0.5,
    CurrentValue = 4,
    Callback = function(valor)
        getgenv().DistanciaAtaque = valor
    end
})

-- Seção de Performance
MainTab:CreateSection("⚡ CONFIGURAÇÕES DE ATAQUE")

-- SLIDER: Delay entre ataques
MainTab:CreateSlider({
    Name = "⏱️ DELAY ENTRE ATAQUES (segundos)",
    Range = {0.1, 1},
    Increment = 0.05,
    CurrentValue = 0.25,
    Callback = function(valor)
        getgenv().AtaqueDelay = valor
    end
})

-- ============================================
-- 📊 STATUS EM TEMPO REAL (OPCIONAL)
-- ============================================
local StatusTab = Window:CreateTab("📊 Status", 4483345998)

StatusTab:CreateSection("📡 INFORMAÇÕES AO VIVO")

local StatusLabel = StatusTab:CreateLabel("⚪ Auto Mob: DESLIGADO\n📏 Distância Máxima: 50 studs\n🎯 Status: Aguardando...")

-- Loop para atualizar o status (opcional)
task.spawn(function()
    while task.wait(1) do
        local status = getgenv().AutoMob and "🟢 LIGADO" or "🔴 DESLIGADO"
        local mobAtual = getMobMaisProximo()
        local mobInfo = mobAtual and "✅ Mob encontrado" or "⏳ Procurando mobs..."
        
        StatusLabel:Set(string.format(
            "⚪ Auto Mob: %s\n📏 Distância Máxima: %d studs\n🎯 Status: %s",
            status,
            getgenv().DistanciaMaxima,
            mobInfo
        ))
    end
end)

-- ============================================
-- 🎉 FINALIZAÇÃO
-- ============================================
MainTab:CreateSection("✨ AUTO MOB PRONTO")

Rayfield:Notify({
    Title = "⚔️ Auto Mob Carregado",
    Content = "Use o toggle para ativar • Limite de " .. getgenv().DistanciaMaxima .. " studs",
    Duration = 5
})
