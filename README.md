--// Reset -> Click -> Wait Respawn -> Repeat
--// Минималистичное и компактное GUI с закруглением и выключателем

local Players = game:GetService("Players")
local VIM = game:GetService("VirtualInputManager")
local UIS = game:GetService("UserInputService")
local player = Players.LocalPlayer

-- Настройки
local running = false
local cycleCount = 0
local resetInterval = 0.5 -- стартовое значение
local clickOffsetY = -0.45 -- 45% выше центра

-- Создание GUI
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "ResetClickUI"
screenGui.ResetOnSpawn = false
screenGui.IgnoreGuiInset = true
screenGui.Parent = player:WaitForChild("PlayerGui")

-- Главное окно
local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 260, 0, 180)
frame.Position = UDim2.new(0.5, -130, 0.5, -90)
frame.BackgroundColor3 = Color3.fromRGB(25, 25, 25)
frame.BackgroundTransparency = 0.1
frame.BorderSizePixel = 0
frame.Active = true
frame.Draggable = true
frame.ClipsDescendants = true
frame.Parent = screenGui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 18)
corner.Parent = frame

-- Тень
local shadow = Instance.new("ImageLabel")
shadow.AnchorPoint = Vector2.new(0.5, 0.5)
shadow.Position = UDim2.new(0.5, 0, 0.5, 5)
shadow.Size = UDim2.new(1, 20, 1, 20)
shadow.BackgroundTransparency = 1
shadow.Image = "rbxassetid://1316045217"
shadow.ImageTransparency = 0.7
shadow.ImageColor3 = Color3.fromRGB(0, 0, 0)
shadow.ZIndex = 0
shadow.Parent = frame

-- Заголовок
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0.22, 0)
title.BackgroundTransparency = 1
title.TextColor3 = Color3.fromRGB(255, 255, 255)
title.Font = Enum.Font.GothamBold
title.TextScaled = true
title.Text = "Цикл: 0"
title.Parent = frame

-- Контейнер кнопок (чтобы округлить только блок с ними)
local buttonHolder = Instance.new("Frame")
buttonHolder.Size = UDim2.new(0.9, 0, 0.32, 0)
buttonHolder.Position = UDim2.new(0.05, 0, 0.26, 0)
buttonHolder.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
buttonHolder.BorderSizePixel = 0
buttonHolder.Parent = frame

local holderCorner = Instance.new("UICorner")
holderCorner.CornerRadius = UDim.new(0, 12)
holderCorner.Parent = buttonHolder

-- Кнопки
local startBtn = Instance.new("TextButton")
startBtn.Size = UDim2.new(0.3, 0, 0.8, 0)
startBtn.Position = UDim2.new(0.02, 0, 0.1, 0)
startBtn.BackgroundColor3 = Color3.fromRGB(40, 200, 40)
startBtn.Text = "Старт"
startBtn.TextScaled = true
startBtn.Font = Enum.Font.GothamBold
startBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
startBtn.AutoButtonColor = true
startBtn.Parent = buttonHolder

local stopBtn = Instance.new("TextButton")
stopBtn.Size = UDim2.new(0.3, 0, 0.8, 0)
stopBtn.Position = UDim2.new(0.35, 0, 0.1, 0)
stopBtn.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
stopBtn.Text = "Стоп"
stopBtn.TextScaled = true
stopBtn.Font = Enum.Font.GothamBold
stopBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
stopBtn.AutoButtonColor = true
stopBtn.Parent = buttonHolder

local hideBtn = Instance.new("TextButton")
hideBtn.Size = UDim2.new(0.3, 0, 0.8, 0)
hideBtn.Position = UDim2.new(0.68, 0, 0.1, 0)
hideBtn.BackgroundColor3 = Color3.fromRGB(80, 80, 80)
hideBtn.Text = "Выключить"
hideBtn.TextScaled = true
hideBtn.Font = Enum.Font.GothamBold
hideBtn.TextColor3 = Color3.fromRGB(235, 235, 235)
hideBtn.AutoButtonColor = true
hideBtn.Parent = buttonHolder

for _, btn in ipairs(buttonHolder:GetChildren()) do
	if btn:IsA("TextButton") then
		local bcorner = Instance.new("UICorner")
		bcorner.CornerRadius = UDim.new(0, 8)
		bcorner.Parent = btn
	end
end

-- Слайдер: надпись
local sliderLabel = Instance.new("TextLabel")
sliderLabel.Size = UDim2.new(1, 0, 0.14, 0)
sliderLabel.Position = UDim2.new(0, 0, 0.63, 0)
sliderLabel.BackgroundTransparency = 1
sliderLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
sliderLabel.Font = Enum.Font.GothamSemibold
sliderLabel.TextScaled = true
sliderLabel.Text = "Интервал: " .. resetInterval .. " с"
sliderLabel.Parent = frame

-- Слайдер: полоса
local sliderFrame = Instance.new("Frame")
sliderFrame.Size = UDim2.new(0.9, 0, 0.08, 0)
sliderFrame.Position = UDim2.new(0.05, 0, 0.78, 0)
sliderFrame.BackgroundColor3 = Color3.fromRGB(55, 55, 55)
sliderFrame.BorderSizePixel = 0
sliderFrame.Parent = frame

local sfCorner = Instance.new("UICorner")
sfCorner.CornerRadius = UDim.new(0, 8)
sfCorner.Parent = sliderFrame

-- Слайдер: бегунок
local sliderButton = Instance.new("Frame")
sliderButton.Size = UDim2.new(0.08, 0, 1, 0)
sliderButton.BackgroundColor3 = Color3.fromRGB(0, 255, 180)
sliderButton.BorderSizePixel = 0
sliderButton.Parent = sliderFrame

local sbCorner = Instance.new("UICorner")
sbCorner.CornerRadius = UDim.new(1, 0)
sbCorner.Parent = sliderButton

-- Переменные слайдера
local dragging = false
local minVal, maxVal = 0.1, 3

local function updateSlider(inputX)
	local absPos = sliderFrame.AbsolutePosition.X
	local absSize = sliderFrame.AbsoluteSize.X
	local relative = math.clamp((inputX - absPos) / absSize, 0, 1)
	local newVal = minVal + (maxVal - minVal) * relative
	resetInterval = math.round(newVal * 100) / 100
	sliderButton.Position = UDim2.new(relative - sliderButton.Size.X.Scale / 2, 0, 0, 0)
	sliderLabel.Text = "Интервал: " .. resetInterval .. " с"
end

sliderButton.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		dragging = true
	end
end)

sliderButton.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		dragging = false
	end
end)

UIS.InputChanged:Connect(function(input)
	if dragging and input.UserInputType == Enum.UserInputType.MouseMovement then
		updateSlider(input.Position.X)
	end
end)

-- Функции
local function clickAboveCenter()
	local cam = workspace.CurrentCamera
	if not cam then return end
	local vs = cam.ViewportSize
	local x = vs.X / 2
	local y = vs.Y / 2 + (vs.Y * clickOffsetY)
	pcall(function()
		VIM:SendMouseButtonEvent(x, y, 0, true, game, 1)
		task.wait(0.03)
		VIM:SendMouseButtonEvent(x, y, 0, false, game, 1)
	end)
end

local function killCharacter()
	local char = player.Character
	if not char then return end
	local humanoid = char:FindFirstChildWhichIsA("Humanoid")
	if humanoid then
		pcall(function() humanoid.Health = 0 end)
	else
		local root = char:FindFirstChild("HumanoidRootPart")
		if root then pcall(function() root:Destroy() end) end
	end
end

-- Основной цикл
local function resetClickLoop()
	while running do
		cycleCount += 1
		title.Text = "Цикл: " .. cycleCount
		killCharacter()
		clickAboveCenter()

		local success = pcall(function()
			local ch = player.CharacterAdded:Wait()
			repeat task.wait() until ch:FindFirstChild("HumanoidRootPart")
		end)
		if not success or not running then break end
		task.wait(resetInterval)
	end
end

-- Кнопки
startBtn.MouseButton1Click:Connect(function()
	if not running then
		running = true
		startBtn.BackgroundColor3 = Color3.fromRGB(30, 255, 30)
		task.spawn(resetClickLoop)
	end
end)

stopBtn.MouseButton1Click:Connect(function()
	running = false
	startBtn.BackgroundColor3 = Color3.fromRGB(40, 200, 40)
end)

hideBtn.MouseButton1Click:Connect(function()
	running = false
	frame.Visible = false
end)
