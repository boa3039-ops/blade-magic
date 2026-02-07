-- Rayfield
local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
    Name = "Auto Mob Hub",
    LoadingTitle = "Auto Farm",
    LoadingSubtitle = "Orbit Mode",
    ConfigurationSaving = {Enabled = false}
})

local Tab = Window:CreateTab("Farm", 4483362458)

-------------------------------------------------
-- VARIÁVEIS
-------------------------------------------------
getgenv().AutoMob = false
getgenv().MobName = ""
getgenv().Distance = 5 -- distância padrão
getgenv().Speed = 3    -- velocidade de rotação

local Players = game:GetService("Players")
local LocalPlayer = Players.LocalPlayer

-------------------------------------------------
-- BUSCA MOB (nome parcial)
-------------------------------------------------
local function getMob()
    for _, v in pairs(workspace:GetDescendants()) do
        if v:IsA("Model")
        and v:FindFirstChild("Humanoid")
        and v:FindFirstChild("HumanoidRootPart")
        and string.find(string.lower(v.Name), string.lower(getgenv().MobName)) then
            return v
        end
    end
end

-------------------------------------------------
-- LOOP ORBITAL
-------------------------------------------------
local function startFarm()
    task.spawn(function()

        local angle = 0

        while getgenv().AutoMob do
            task.wait()

            local char = LocalPlayer.Character
            if not char or not char:FindFirstChild("HumanoidRootPart") then continue end

            local mob = getMob()
            if not mob then continue end

            local root = char.HumanoidRootPart
            local target = mob.HumanoidRootPart

            -- calcula posição circular
            angle += 0.05 * getgenv().Speed

            local x = math.cos(angle) * getgenv().Distance
            local z = math.sin(angle) * getgenv().Distance

            local pos = target.Position + Vector3.new(x, 0, z)

            -- olha pro mob
            root.CFrame = CFrame.new(pos, target.Position)

            -- ataque automático (Tool)
            for _, tool in pairs(char:GetChildren()) do
                if tool:IsA("Tool") then
                    tool:Activate()
                end
            end
        end
    end)
end

-------------------------------------------------
-- UI
-------------------------------------------------

Tab:CreateInput({
    Name = "Nome do NPC",
    PlaceholderText = "slime, bandit, zombie...",
    RemoveTextAfterFocusLost = false,
    Callback = function(text)
        getgenv().MobName = text
    end
})

Tab:CreateToggle({
    Name = "Auto Mob (Rodando em volta)",
    CurrentValue = false,
    Callback = function(v)
        getgenv().AutoMob = v
        if v then
            startFarm()
        end
    end
})

-- SLIDER DISTÂNCIA
Tab:CreateSlider({
    Name = "Distância do Mob",
    Range = {2, 25},
    Increment = 1,
    CurrentValue = 5,
    Callback = function(v)
        getgenv().Distance = v
    end
})

-- SLIDER VELOCIDADE
Tab:CreateSlider({
    Name = "Velocidade de rotação",
    Range = {1, 10},
    Increment = 1,
    CurrentValue = 3,
    Callback = function(v)
        getgenv().Speed = v
    end
})
