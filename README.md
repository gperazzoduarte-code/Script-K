-- LocalScript "DevMenu": filho do Script de servidor, com Disabled = true
local Players = game:GetService("Players")
local RS = game:GetService("ReplicatedStorage")
local UIS = game:GetService("UserInputService")

local player = Players.LocalPlayer
local remote = RS:WaitForChild("DevToolsEvent")

local gui = Instance.new("ScreenGui")
gui.Name = "DevMenuGui"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true
-- A tela fica direto no PlayerGui
gui.Parent = player:WaitForChild("PlayerGui")
script.Destroying:Connect(function() gui:Destroy() end)

local janela = Instance.new("Frame")
janela.Size = UDim2.fromOffset(230, 0)
janela.AutomaticSize = Enum.AutomaticSize.Y
janela.Position = UDim2.fromOffset(20, 80)
janela.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
janela.Active = true
janela.Draggable = true
janela.Parent = gui
Instance.new("UIListLayout", janela).Padding = UDim.new(0, 3)

local function criar(classe, texto)
	local o = Instance.new(classe)
	o.Size = UDim2.new(1, 0, 0, 28)
	o.BackgroundColor3 = Color3.fromRGB(45, 45, 55)
	o.TextColor3 = Color3.new(1, 1, 1)
	o.TextSize = 14
	o.Text = texto
	o.Parent = janela
	return o
end

local function alternar(nome, chave, ligado)
	local b = criar("TextButton", "")
	local function pintar() b.Text = nome .. ": " .. (ligado and "ON" or "OFF") end
	pintar()
	b.Activated:Connect(function()
		ligado = not ligado
		pintar()
		remote:FireServer("set", chave, ligado)
	end)
end

local circulo = Instance.new("Frame")
circulo.AnchorPoint = Vector2.new(0.5, 0.5)
circulo.Position = UDim2.fromScale(0.5, 0.5)
circulo.BackgroundTransparency = 1
circulo.Size = UDim2.fromOffset(300, 300)
circulo.Visible = false
circulo.Parent = gui
Instance.new("UICorner", circulo).CornerRadius = UDim.new(1, 0)
Instance.new("UIStroke", circulo).Color = Color3.new(1, 1, 1)

local function numero(nome, chave, valor, maximo, aoMudar)
	local caixa = criar("TextBox", nome .. ": " .. valor)
	caixa.FocusLost:Connect(function()
		local texto = (caixa.Text:match("[%d%.,]+$") or ""):gsub(",", ".")
		local n = tonumber(texto)
		valor = math.clamp(n or valor, 0, maximo)
		caixa.Text = nome .. ": " .. valor
		remote:FireServer("set", chave, valor)
		if aoMudar then aoMudar(valor) end
	end)
end

criar("TextLabel", "KAT DEV (RightShift oculta)")
alternar("ESP", "esp", false)
alternar("Linhas", "linhas", true)
alternar("Nomes", "nomes", true)
alternar("Distância", "distancia", true)
alternar("Kill Aura", "aura", false)

local silent = false
local bSilent = criar("TextButton", "Silent Aim: OFF")
bSilent.Activated:Connect(function()
	silent = not silent
	circulo.Visible = silent
	bSilent.Text = "Silent Aim: " .. (silent and "ON" or "OFF")
	remote:FireServer("set", "silent", silent)
end)

numero("FOV (0-800)", "fov", 150, 800, function(v)
	circulo.Size = UDim2.fromOffset(v * 2, v * 2)
end)

local parte = "Head"
local bParte = criar("TextButton", "Alvo: Head")
bParte.Activated:Connect(function()
	parte = parte == "Head" and "Torso" or "Head"
	bParte.Text = "Alvo: " .. parte
	remote:FireServer("set", "parte", parte)
end)

alternar("Kill Knife Back", "back", false)
alternar("Usar intervalo", "usarIntervalo", true)
numero("Intervalo s (0-3)", "intervalo", 1, 3)

UIS.InputBegan:Connect(function(input, digitando)
	if not digitando and input.KeyCode == Enum.KeyCode.RightShift then
		janela.Visible = not janela.Visible
	end
end)

-- envia a câmera para o cálculo do FOV no servidor
while gui.Parent do
	local cam = workspace.CurrentCamera
	if silent then
		remote:FireServer("cam", cam.CFrame, cam.FieldOfView, cam.ViewportSize)
	end
	task.wait(0.05)
end
