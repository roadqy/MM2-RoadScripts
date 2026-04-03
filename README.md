--[[
    ROADSCRIPTS - ESP COLORIDO PARA MM2
    🔴 Vermelho = Assassino (Murder)
    🔵 Azul = Xerife
    Pressione M para ligar/desligar
--]]

local player = game.Players.LocalPlayer
local players = game:GetService("Players")
local runService = game:GetService("RunService")
local userInput = game:GetService("UserInputService")
local camera = game:GetService("Workspace").CurrentCamera

-- Configurações
local espEnabled = true
local espObjects = {}

-- Cores
local MURDER_COLOR = Color3.fromRGB(255, 50, 50)  -- Vermelho
local SHERIFF_COLOR = Color3.fromRGB(50, 100, 255) -- Azul

-- Criar GUI principal
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "RoadScripts_ESP_Color"
screenGui.ResetOnSpawn = false
screenGui.Parent = player:WaitForChild("PlayerGui")

-- Texto de status na tela
local statusText = Instance.new("TextLabel")
statusText.Size = UDim2.new(0, 200, 0, 30)
statusText.Position = UDim2.new(0.01, 0, 0.01, 0)
statusText.BackgroundTransparency = 0.5
statusText.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
statusText.TextColor3 = Color3.fromRGB(255, 255, 255)
statusText.Text = "🎯 ESP: LIGADO"
statusText.TextSize = 14
statusText.Font = Enum.Font.GothamBold
statusText.BorderSizePixel = 0
statusText.Parent = screenGui

local statusCorner = Instance.new("UICorner")
statusCorner.CornerRadius = UDim.new(0, 6)
statusCorner.Parent = statusText

-- Função para detectar papéis
local function getRoles()
    local murder = nil
    local sheriff = nil
    
    for _, plr in pairs(players:GetPlayers()) do
        if plr ~= player then
            local char = plr.Character
            if char then
                -- Verificar ferramentas no personagem
                for _, tool in pairs(char:GetChildren()) do
                    if tool:IsA("Tool") then
                        local toolName = tool.Name:lower()
                        if toolName:find("knife") or toolName:find("faca") then
                            murder = plr
                        end
                        if toolName:find("gun") or toolName:find("revolver") or toolName:find("arma") then
                            sheriff = plr
                        end
                    end
                end
                
                -- Verificar no backpack também
                for _, tool in pairs(plr.Backpack:GetChildren()) do
                    if tool:IsA("Tool") then
                        local toolName = tool.Name:lower()
                        if toolName:find("knife") or toolName:find("faca") then
                            murder = plr
                        end
                        if toolName:find("gun") or toolName:find("revolver") or toolName:find("arma") then
                            sheriff = plr
                        end
                    end
                end
            end
        end
    end
    
    return murder, sheriff
end

-- Função para criar ESP em um jogador
local function createESPForPlayer(targetPlayer, color, roleName)
    if espObjects[targetPlayer] then
        destroyESPForPlayer(targetPlayer)
    end
    
    local espTable = {}
    
    -- Nome do jogador
    local nameLabel = Instance.new("TextLabel")
    nameLabel.Size = UDim2.new(0, 200, 0, 25)
    nameLabel.BackgroundTransparency = 0.4
    nameLabel.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
    nameLabel.TextColor3 = color
    nameLabel.Text = targetPlayer.Name .. " [" .. roleName .. "]"
    nameLabel.TextSize = 14
    nameLabel.Font = Enum.Font.GothamBold
    nameLabel.BorderSizePixel = 0
    nameLabel.Parent = screenGui
    
    local nameCorner = Instance.new("UICorner")
    nameCorner.CornerRadius = UDim.new(0, 6)
    nameCorner.Parent = nameLabel
    
    -- Box ao redor (opcional - efeito visual)
    local boxFrame = Instance.new("Frame")
    boxFrame.Size = UDim2.new(0, 210, 0, 35)
    boxFrame.BackgroundTransparency = 0.6
    boxFrame.BackgroundColor3 = color
    boxFrame.BorderSizePixel = 1
    boxFrame.BorderColor3 = color
    boxFrame.Visible = true
    boxFrame.Parent = screenGui
    
    local boxCorner = Instance.new("UICorner")
    boxCorner.CornerRadius = UDim.new(0, 8)
    boxCorner.Parent = boxFrame
    
    espTable.nameLabel = nameLabel
    espTable.boxFrame = boxFrame
    
    espObjects[targetPlayer] = espTable
    
    return espTable
end

-- Função para destruir ESP de um jogador
local function destroyESPForPlayer(targetPlayer)
    local esp = espObjects[targetPlayer]
    if esp then
        if esp.nameLabel then esp.nameLabel:Destroy() end
        if esp.boxFrame then esp.boxFrame:Destroy() end
        espObjects[targetPlayer] = nil
    end
end

-- Função para destruir todos os ESPs
local function destroyAllESP()
    for player, esp in pairs(espObjects) do
        if esp.nameLabel then esp.nameLabel:Destroy() end
        if esp.boxFrame then esp.boxFrame:Destroy() end
    end
    espObjects = {}
end

-- Função para atualizar posições dos ESPs na tela
local function updateESPPositions()
    if not espEnabled then return end
    
    for targetPlayer, esp in pairs(espObjects) do
        if targetPlayer and targetPlayer.Character and targetPlayer.Character:FindFirstChild("HumanoidRootPart") then
            local rootPart = targetPlayer.Character.HumanoidRootPart
            local vector, onScreen = camera:WorldToViewportPoint(rootPart.Position)
            
            if onScreen then
                local yOffset = -50  -- Posiciona acima da cabeça
                esp.nameLabel.Visible = true
                esp.boxFrame.Visible = true
                
                esp.nameLabel.Position = UDim2.new(0, vector.X - 100, 0, vector.Y + yOffset)
                esp.boxFrame.Position = UDim2.new(0, vector.X - 105, 0, vector.Y + yOffset - 5)
            else
                esp.nameLabel.Visible = false
                esp.boxFrame.Visible = false
            end
        else
            -- Personagem não existe mais, remove ESP
            destroyESPForPlayer(targetPlayer)
        end
    end
end

-- Função principal de atualização do ESP
local function updateESP()
    if not espEnabled then
        destroyAllESP()
        return
    end
    
    local murder, sheriff = getRoles()
    
    -- Limpar ESPs antigos que não são mais relevantes
    for plr, esp in pairs(espObjects) do
        if plr ~= murder and plr ~= sheriff then
            destroyESPForPlayer(plr)
        end
    end
    
    -- Criar ESP para o Murder (Assassino) - COR VERMELHA
    if murder then
        if not espObjects[murder] then
            createESPForPlayer(murder, MURDER_COLOR, "MURDER")
        end
    end
    
    -- Criar ESP para o Xerife - COR AZUL
    if sheriff then
        if not espObjects[sheriff] then
            createESPForPlayer(sheriff, SHERIFF_COLOR, "SHERIFF")
        end
    end
end

-- Atualizar status do ESP
local function updateStatusText()
    if espEnabled then
        statusText.Text = "🔴 MURDER | 🔵 SHERIFF | ESP: LIGADO"
        statusText.TextColor3 = Color3.fromRGB(0, 255, 0)
    else
        statusText.Text = "ESP: DESLIGADO (Pressione M)"
        statusText.TextColor3 = Color3.fromRGB(255, 100, 100)
    end
end

-- Loop de atualização
spawn(function()
    while true do
        updateESP()
        task.wait(0.3)  -- Atualiza a cada 0.3 segundos
    end
end)

-- Loop de renderização das posições
runService.RenderStepped:Connect(function()
    updateESPPositions()
end)

-- Tecla M para ligar/desligar
userInput.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    if input.KeyCode == Enum.KeyCode.M then
        espEnabled = not espEnabled
        updateStatusText()
        
        if not espEnabled then
            destroyAllESP()
        else
            updateESP()
        end
        
        print("[ESP] " .. (espEnabled and "Ligado" or "Desligado"))
    end
end)

-- Quando um jogador sai do jogo
players.PlayerRemoving:Connect(function(plr)
    destroyESPForPlayer(plr)
end)

-- Quando o personagem do jogador muda
local function onCharacterAdded(plr, character)
    task.wait(0.5)
    updateESP()
end

for _, plr in pairs(players:GetPlayers()) do
    if plr ~= player then
        plr.CharacterAdded:Connect(function(char)
            onCharacterAdded(plr, char)
        end)
    end
end

-- Mensagem de sucesso
print("[RoadScripts] ESP Colorido carregado!")
print("🔴 Vermelho = Murder (Assassino)")
print("🔵 Azul = Xerife")
print("Pressione M para ligar/desligar")
