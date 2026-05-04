local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local localPlayer = Players.LocalPlayer
local hitboxOn = false
local espOn = false
local size = 14

-- UI
local gui = Instance.new("ScreenGui")
gui.Parent = game.CoreGui

local panel = Instance.new("Frame")
panel.Size = UDim2.new(0, 200, 0, 150)
panel.Position = UDim2.new(0.5, -100, 0.5, -75)
panel.BackgroundColor3 = Color3.new(0, 0, 0)
panel.BorderSizePixel = 0
panel.Parent = gui

local txt1 = Instance.new("TextLabel")
txt1.Size = UDim2.new(1, 0, 0, 30)
txt1.BackgroundColor3 = Color3.new(1, 0, 0)
txt1.TextColor3 = Color3.new(1, 1, 1)
txt1.Text = "HITBOX & ESP"
txt1.TextSize = 14
txt1.Font = Enum.Font.GothamBold
txt1.BorderSizePixel = 0
txt1.Parent = panel

local txt2 = Instance.new("TextLabel")
txt2.Size = UDim2.new(1, 0, 0, 30)
txt2.Position = UDim2.new(0, 0, 0, 35)
txt2.BackgroundColor3 = Color3.new(0.1, 0.1, 0.1)
txt2.TextColor3 = Color3.new(1, 0, 0)
txt2.Text = "Hitbox OFF"
txt2.TextSize = 12
txt2.Font = Enum.Font.Gotham
txt2.BorderSizePixel = 0
txt2.Parent = panel

local txt3 = Instance.new("TextLabel")
txt3.Size = UDim2.new(1, 0, 0, 30)
txt3.Position = UDim2.new(0, 0, 0, 70)
txt3.BackgroundColor3 = Color3.new(0.1, 0.1, 0.1)
txt3.TextColor3 = Color3.new(1, 0, 0)
txt3.Text = "ESP OFF"
txt3.TextSize = 12
txt3.Font = Enum.Font.Gotham
txt3.BorderSizePixel = 0
txt3.Parent = panel

-- HITBOX
local function hitbox()
    for _, plr in pairs(Players:GetPlayers()) do
        if plr ~= localPlayer and plr.Character then
            local hrp = plr.Character:FindFirstChild("HumanoidRootPart")
            if hrp then
                if hitboxOn then
                    hrp.Size = Vector3.new(size, size, size)
                    hrp.Transparency = 0.5
                    hrp.CanCollide = false
                else
                    hrp.Size = Vector3.new(2, 2, 1)
                    hrp.Transparency = 0
                    hrp.CanCollide = true
                end
            end
        end
    end
end

-- ESP
local espData = {}

local function addEsp(plr)
    if plr == localPlayer or espData[plr] then return end
    if typeof(Drawing) ~= "table" then return end
    
    local box = Drawing.new("Square")
    box.Color = Color3.new(1, 0, 0)
    box.Thickness = 2
    box.Filled = false
    
    local name = Drawing.new("Text")
    name.Color = Color3.new(1, 1, 1)
    name.Size = 14
    name.Center = true
    name.Outline = true
    name.OutlineColor = Color3.new(0, 0, 0)
    
    local team = Drawing.new("Text")
    team.Color = Color3.new(1, 1, 0)
    team.Size = 12
    team.Center = true
    team.Outline = true
    team.OutlineColor = Color3.new(0, 0, 0)
    
    local health = Drawing.new("Text")
    health.Color = Color3.new(0, 1, 0)
    health.Size = 12
    health.Center = true
    health.Outline = true
    health.OutlineColor = Color3.new(0, 0, 0)
    
    espData[plr] = {
        box = box,
        name = name,
        team = team,
        health = health
    }
end

local function removeEsp(plr)
    if espData[plr] then
        pcall(function() espData[plr].box:Remove() end)
        pcall(function() espData[plr].name:Remove() end)
        pcall(function() espData[plr].team:Remove() end)
        pcall(function() espData[plr].health:Remove() end)
        espData[plr] = nil
    end
end

-- UPDATE ESP
RunService.RenderStepped:Connect(function()
    if typeof(Drawing) ~= "table" then return end
    
    for plr, data in pairs(espData) do
        if plr and plr.Character and plr.Character:FindFirstChild("HumanoidRootPart") then
            local hrp = plr.Character.HumanoidRootPart
            local hum = plr.Character:FindFirstChild("Humanoid")
            local pos, visible = workspace.CurrentCamera:WorldToViewportPoint(hrp.Position)
            
            if visible and espOn and hum and hum.Health > 0 then
                local h = (workspace.CurrentCamera:WorldToViewportPoint(hrp.Position + Vector3.new(0, 3, 0)).Y - pos.Y) * 2
                local w = h / 2
                
                -- Box
                data.box.Size = Vector2.new(w, h)
                data.box.Position = Vector2.new(pos.X - w / 2, pos.Y - h / 2)
                data.box.Visible = true
                
                -- Nome
                data.name.Text = plr.Name
                data.name.Position = Vector2.new(pos.X, pos.Y - h / 2 - 25)
                data.name.Visible = true
                
                -- Time
                local teamName = plr.Team and plr.Team.Name or "Sem time"
                data.team.Text = teamName
                data.team.Position = Vector2.new(pos.X, pos.Y - h / 2 - 10)
                data.team.Visible = true
                
                -- Vida (número)
                local healthText = math.floor(hum.Health) .. "/" .. math.floor(hum.MaxHealth)
                data.health.Text = healthText
                data.health.Position = Vector2.new(pos.X, pos.Y + h / 2 + 10)
                data.health.Visible = true
            else
                data.box.Visible = false
                data.name.Visible = false
                data.team.Visible = false
                data.health.Visible = false
            end
        else
            if data then
                data.box.Visible = false
                data.name.Visible = false
                data.team.Visible = false
                data.health.Visible = false
            end
        end
    end
    
    hitbox()
end)

-- KEYS
UserInputService.InputBegan:Connect(function(input, gp)
    if gp then return end
    
    if input.KeyCode == Enum.KeyCode.Delete then
        hitboxOn = not hitboxOn
        txt2.Text = hitboxOn and "Hitbox ON" or "Hitbox OFF"
        txt2.TextColor3 = hitboxOn and Color3.new(0, 1, 0) or Color3.new(1, 0, 0)
    end
    
    if input.KeyCode == Enum.KeyCode.End then
        espOn = not espOn
        txt3.Text = espOn and "ESP ON" or "ESP OFF"
        txt3.TextColor3 = espOn and Color3.new(0, 1, 0) or Color3.new(1, 0, 0)
    end
    
    if input.KeyCode == Enum.KeyCode.Insert then
        gui.Enabled = not gui.Enabled
    end
    
    if input.KeyCode == Enum.KeyCode.Minus then
        size = math.max(1, size - 1)
    end
    
    if input.KeyCode == Enum.KeyCode.Equal then
        size = size + 1
    end
end)

-- PLAYERS
Players.PlayerAdded:Connect(addEsp)
Players.PlayerRemoving:Connect(removeEsp)

for _, plr in pairs(Players:GetPlayers()) do
    addEsp(plr)
end

print("OK")
