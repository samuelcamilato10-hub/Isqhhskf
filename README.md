local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")

local env = (getgenv and getgenv()) or _G
if env.TratorCleanup then
	pcall(env.TratorCleanup)
end

local lp = Players.LocalPlayer
local conns = {}
local function track(c)
	conns[#conns + 1] = c
	return c
end

local state = {
	tractor = nil,
	driving = false,
	speed = 0,
	dist = 0,
	maxSpeed = 45,
	wheels = {},
	saved = {},
	weld = nil,
	enteredAt = 0,
}

local touch = {
	up = false, down = false, left = false, right = false,
	brake = false, boost = false,
}

local GREEN = Color3.fromRGB(46, 125, 50)
local DARK = Color3.fromRGB(25, 25, 28)
local YELLOW = Color3.fromRGB(240, 200, 40)
local GRAY = Color3.fromRGB(90, 90, 96)

local function getChar()
	local char = lp.Character
	if not char then return nil end
	return char, char:FindFirstChildOfClass("Humanoid"), char:FindFirstChild("HumanoidRootPart")
end

local function buildTractor(cf: CFrame)
	local model = Instance.new("Model")
	model.Name = "Trator"

	local chassis = Instance.new("Part")
	chassis.Name = "Chassis"
	chassis.Size = Vector3.new(5, 2, 11)
	chassis.CFrame = cf
	chassis.Color = GREEN
	chassis.Material = Enum.Material.Metal
	chassis.CanCollide = true
	chassis.CustomPhysicalProperties = PhysicalProperties.new(2, 0, 0, 1, 1)
	chassis.TopSurface = Enum.SurfaceType.Smooth
	chassis.BottomSurface = Enum.SurfaceType.Smooth
	chassis.Parent = model
	model.PrimaryPart = chassis

	local function add(name, size, offset, color, material, shape)
		local p = Instance.new("Part")
		p.Name = name
		p.Size = size
		p.Color = color
		p.Material = material or Enum.Material.SmoothPlastic
		if shape then p.Shape = shape end
		p.CanCollide = false
		p.Massless = true
		p.TopSurface = Enum.SurfaceType.Smooth
		p.BottomSurface = Enum.SurfaceType.Smooth
		p.CFrame = cf * offset
		p.Parent = model
		local w = Instance.new("WeldConstraint")
		w.Part0 = chassis
		w.Part1 = p
		w.Parent = p
		return p
	end

	local function wheel(name, radius, width, offset)
		local w = Instance.new("Part")
		w.Name = name
		w.Shape = Enum.PartType.Cylinder
		w.Size = Vector3.new(width, radius * 2, radius * 2)
		w.Color = DARK
		w.Material = Enum.Material.Rubber
		w.CanCollide = false
		w.Massless = true
		w.CFrame = cf * offset
		w.Parent = model
		local weld = Instance.new("Weld")
		weld.Part0 = chassis
		weld.Part1 = w
		weld.C0 = offset
		weld.Parent = w
		local hub = Instance.new("Part")
		hub.Name = name .. "Hub"
		hub.Shape = Enum.PartType.Cylinder
		hub.Size = Vector3.new(width + 0.1, radius * 0.9, radius * 0.9)
		hub.Color = YELLOW
		hub.Material = Enum.Material.Metal
		hub.CanCollide = false
		hub.Massless = true
		hub.CFrame = cf * offset
		hub.Parent = model
		local hw = Instance.new("WeldConstraint")
		hw.Part0 = w
		hw.Part1 = hub
		hw.Parent = hub
		table.insert(state.wheels, { weld = weld, offset = offset, radius = radius })
	end

	-- rodas
	wheel("RodaTrasEsq", 2.6, 1.2, CFrame.new(-3.1, 1.6, 3))
	wheel("RodaTrasDir", 2.6, 1.2, CFrame.new(3.1, 1.6, 3))
	wheel("RodaFrenteEsq", 1.5, 0.9, CFrame.new(-2.9, 0.5, -3.8))
	wheel("RodaFrenteDir", 1.5, 0.9, CFrame.new(2.9, 0.5, -3.8))

	-- capo e grade
	add("Capo", Vector3.new(3.4, 1.8, 4.6), CFrame.new(0, 1.9, -3.2), GREEN, Enum.Material.Metal)
	add("Grade", Vector3.new(3.2, 1.5, 0.2), CFrame.new(0, 1.9, -5.6), GRAY, Enum.Material.Metal)
	add("FarolEsq", Vector3.new(0.7, 0.7, 0.2), CFrame.new(-1.1, 2.3, -5.75), Color3.fromRGB(255, 240, 170), Enum.Material.Neon)
	add("FarolDir", Vector3.new(0.7, 0.7, 0.2), CFrame.new(1.1, 2.3, -5.75), Color3.fromRGB(255, 240, 170), Enum.Material.Neon)

	-- escapamento
	add("Escapamento", Vector3.new(3, 0.45, 0.45), CFrame.new(1, 4.3, -2) * CFrame.Angles(0, 0, math.pi / 2), GRAY, Enum.Material.Metal, Enum.PartType.Cylinder)

	-- cabine
	local seat = add("Banco", Vector3.new(2.2, 0.5, 2.2), CFrame.new(0, 1.25, 2.6), DARK)
	add("Encosto", Vector3.new(2.2, 2, 0.4), CFrame.new(0, 2.5, 3.7), DARK)
	for _, x in ipairs({ -2.3, 2.3 }) do
		for _, z in ipairs({ 0.9, 4.4 }) do
			add("Poste", Vector3.new(0.3, 3.6, 0.3), CFrame.new(x, 2.8, z), GRAY, Enum.Material.Metal)
		end
	end
	add("Teto", Vector3.new(5.2, 0.3, 4.4), CFrame.new(0, 4.75, 2.65), GREEN, Enum.Material.Metal)
	add("Volante", Vector3.new(0.25, 1.3, 1.3), CFrame.new(0, 2.6, 0.9) * CFrame.Angles(0.6, 0, 0) * CFrame.Angles(0, math.pi / 2, 0), DARK, Enum.Material.SmoothPlastic, Enum.PartType.Cylinder)

	-- trava tombo, controla só a guinada
	local att = Instance.new("Attachment")
	att.Parent = chassis
	local av = Instance.new("AngularVelocity")
	av.Attachment0 = att
	av.RelativeTo = Enum.ActuatorRelativeTo.World
	av.MaxTorque = 1e8
	av.AngularVelocity = Vector3.zero
	av.Parent = chassis

	model.Parent = Workspace
	return { Model = model, Chassis = chassis, Seat = seat, AngVel = av }
end

local function exitTractor()
	if not state.driving then return end
	state.driving = false
	if state.weld then
		state.weld:Destroy()
		state.weld = nil
	end
	for part in pairs(state.saved) do
		if part and part.Parent then
			part.CanCollide = true
		end
	end
	state.saved = {}
	local _, hum, hrp = getChar()
	local t = state.tractor
	if hrp and t and t.Chassis.Parent then
		hrp.CFrame = t.Chassis.CFrame * CFrame.new(-6, 2, 2)
	end
	if hum then hum.Sit = false end
	state.speed = 0
end

local function enterTractor()
	local t = state.tractor
	if not t or state.driving then return end
	local char, hum, hrp = getChar()
	if not (char and hum and hrp) then return end
	hrp.CFrame = t.Seat.CFrame * CFrame.new(0, 2.3, 0)
	state.saved = {}
	for _, d in ipairs(char:GetDescendants()) do
		if d:IsA("BasePart") and d.CanCollide then
			state.saved[d] = true
			d.CanCollide = false
		end
	end
	local w = Instance.new("WeldConstraint")
	w.Part0 = t.Seat
	w.Part1 = hrp
	w.Parent = t.Seat
	state.weld = w
	hum.Sit = true
	state.driving = true
	state.enteredAt = os.clock()
end

local function removeTractor()
	exitTractor()
	if state.tractor then
		pcall(function() state.tractor.Model:Destroy() end)
	end
	state.tractor = nil
	table.clear(state.wheels)
	state.speed = 0
	state.dist = 0
end

local function spawnTractor()
	local char, _, hrp = getChar()
	if not hrp then return end
	removeTractor()
	local look = hrp.CFrame.LookVector
	local origin = hrp.Position + look * 14 + Vector3.new(0, 20, 0)
	local rp = RaycastParams.new()
	rp.FilterType = Enum.RaycastFilterType.Exclude
	rp.FilterDescendantsInstances = { char }
	local hit = Workspace:Raycast(origin, Vector3.new(0, -80, 0), rp)
	local y = hit and (hit.Position.Y + 1.5) or hrp.Position.Y
	local yaw = math.atan2(-look.X, -look.Z)
	local cf = CFrame.new(origin.X, y, origin.Z) * CFrame.Angles(0, yaw, 0)
	state.tractor = buildTractor(cf)
end

local function toggleTractor()
	if state.driving then
		exitTractor()
	else
		if not state.tractor then spawnTractor() end
		enterTractor()
	end
end

-- loop de física
track(RunService.Heartbeat:Connect(function(dt)
	local t = state.tractor
	if not t then return end
	local ch = t.Chassis
	if not ch.Parent or ch.Position.Y < -400 then
		removeTractor()
		return
	end

	local throttle, steer, brake, boost = 0, 0, false, false
	if state.driving then
		if not UIS:GetFocusedTextBox() then
			if UIS:IsKeyDown(Enum.KeyCode.W) then throttle += 1 end
			if UIS:IsKeyDown(Enum.KeyCode.S) then throttle -= 1 end
			if UIS:IsKeyDown(Enum.KeyCode.D) then steer += 1 end
			if UIS:IsKeyDown(Enum.KeyCode.A) then steer -= 1 end
			brake = UIS:IsKeyDown(Enum.KeyCode.LeftControl)
			boost = UIS:IsKeyDown(Enum.KeyCode.LeftShift)
		end
		if touch.up then throttle += 1 end
		if touch.down then throttle -= 1 end
		if touch.right then steer += 1 end
		if touch.left then steer -= 1 end
		brake = brake or touch.brake
		boost = boost or touch.boost
	end

	local target = brake and 0 or throttle * state.maxSpeed * (boost and 1.7 or 1)
	local rate = brake and 8 or (throttle ~= 0 and 1.6 or 1.1)
	state.speed += (target - state.speed) * math.clamp(rate * dt, 0, 1)

	local look = ch.CFrame.LookVector
	local flat = Vector3.new(look.X, 0, look.Z)
	if flat.Magnitude > 0.001 then flat = flat.Unit end
	local vel = ch.AssemblyLinearVelocity
	ch.AssemblyLinearVelocity = Vector3.new(flat.X * state.speed, vel.Y, flat.Z * state.speed)

	local dir = state.speed >= 0 and 1 or -1
	local factor = math.clamp(math.abs(state.speed) / 12, 0, 1)
	t.AngVel.AngularVelocity = Vector3.new(0, -steer * 1.6 * dir * factor, 0)

	state.dist += state.speed * dt
	for _, w in ipairs(state.wheels) do
		w.weld.C0 = w.offset * CFrame.Angles(-state.dist / w.radius, 0, 0)
	end

	if state.driving and os.clock() - state.enteredAt > 0.4 then
		local _, hum = getChar()
		if hum and not hum.Sit then
			exitTractor()
		end
	end
end))

track(UIS.InputBegan:Connect(function(input, gp)
	if gp then return end
	if input.KeyCode == Enum.KeyCode.E then
		toggleTractor()
	end
end))

track(lp.CharacterRemoving:Connect(function()
	state.driving = false
	state.weld = nil
	state.saved = {}
	state.speed = 0
	for k in pairs(touch) do touch[k] = false end
end))

-- gui
local gui = Instance.new("ScreenGui")
gui.Name = "TratorGui"
gui.ResetOnSpawn = false
local okParent = pcall(function()
	gui.Parent = (gethui and gethui()) or game:GetService("CoreGui")
end)
if not okParent or not gui.Parent then
	gui.Parent = lp:WaitForChild("PlayerGui")
end

local frame = Instance.new("Frame")
frame.Size = UDim2.new(0, 210, 0, 232)
frame.Position = UDim2.new(0, 20, 0.5, -116)
frame.BackgroundColor3 = Color3.fromRGB(28, 28, 32)
frame.BorderSizePixel = 0
frame.Parent = gui
Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 10)

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 32)
title.BackgroundTransparency = 1
title.Text = "trator"
title.TextColor3 = Color3.fromRGB(235, 235, 235)
title.Font = Enum.Font.GothamBold
title.TextSize = 16
title.Active = true
title.Parent = frame

local function button(text, y, cb)
	local b = Instance.new("TextButton")
	b.Size = UDim2.new(1, -20, 0, 30)
	b.Position = UDim2.new(0, 10, 0, y)
	b.BackgroundColor3 = GREEN
	b.Text = text
	b.TextColor3 = Color3.new(1, 1, 1)
	b.Font = Enum.Font.GothamMedium
	b.TextSize = 14
	b.BorderSizePixel = 0
	b.Parent = frame
	Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
	track(b.MouseButton1Click:Connect(cb))
	return b
end

button("spawnar trator", 38, spawnTractor)
button("entrar / sair (e)", 74, toggleTractor)
button("remover", 110, removeTractor)

local speedLabel = Instance.new("TextLabel")
speedLabel.Size = UDim2.new(0, 90, 0, 28)
speedLabel.Position = UDim2.new(0.5, -45, 0, 150)
speedLabel.BackgroundTransparency = 1
speedLabel.TextColor3 = Color3.fromRGB(220, 220, 220)
speedLabel.Font = Enum.Font.Gotham
speedLabel.TextSize = 14
speedLabel.Text = "vel: " .. state.maxSpeed
speedLabel.Parent = frame

local function speedBtn(text, x, delta)
	local b = Instance.new("TextButton")
	b.Size = UDim2.new(0, 36, 0, 28)
	b.Position = UDim2.new(0, x, 0, 150)
	b.BackgroundColor3 = Color3.fromRGB(60, 60, 66)
	b.Text = text
	b.TextColor3 = Color3.new(1, 1, 1)
	b.Font = Enum.Font.GothamBold
	b.TextSize = 16
	b.BorderSizePixel = 0
	b.Parent = frame
	Instance.new("UICorner", b).CornerRadius = UDim.new(0, 6)
	track(b.MouseButton1Click:Connect(function()
		state.maxSpeed = math.clamp(state.maxSpeed + delta, 10, 150)
		speedLabel.Text = "vel: " .. state.maxSpeed
	end))
end
speedBtn("-", 10, -5)
speedBtn("+", 164, 5)

local help = Instance.new("TextLabel")
help.Size = UDim2.new(1, -20, 0, 40)
help.Position = UDim2.new(0, 10, 0, 184)
help.BackgroundTransparency = 1
help.TextColor3 = Color3.fromRGB(150, 150, 158)
help.Font = Enum.Font.Gotham
help.TextSize = 11
help.TextWrapped = true
help.Text = "wasd move · shift turbo · ctrl freio · e entra/sai"
help.Parent = frame

-- controles de toque
local function isPress(i)
	return i.UserInputType == Enum.UserInputType.Touch
		or i.UserInputType == Enum.UserInputType.MouseButton1
end

local function padButton(text, pos, size, color)
	local b = Instance.new("TextButton")
	b.Size = size
	b.Position = pos
	b.BackgroundColor3 = color or Color3.fromRGB(28, 28, 32)
	b.BackgroundTransparency = 0.25
	b.Text = text
	b.TextColor3 = Color3.new(1, 1, 1)
	b.Font = Enum.Font.GothamBold
	b.TextSize = 22
	b.AutoButtonColor = false
	b.BorderSizePixel = 0
	b.Parent = gui
	Instance.new("UICorner", b).CornerRadius = UDim.new(0, 12)
	return b
end

local function holdButton(text, pos, key, size, color)
	local b = padButton(text, pos, size or UDim2.new(0, 70, 0, 70), color)
	track(b.InputBegan:Connect(function(i)
		if isPress(i) then
			touch[key] = true
			b.BackgroundTransparency = 0
		end
	end))
	track(b.InputEnded:Connect(function(i)
		if isPress(i) then
			touch[key] = false
			b.BackgroundTransparency = 0.25
		end
	end))
	return b
end

-- direção, esquerda da tela
holdButton("◀", UDim2.new(0, 20, 1, -100), "left")
holdButton("▶", UDim2.new(0, 100, 1, -100), "right")
-- acelerar e ré, direita da tela
holdButton("▲", UDim2.new(1, -90, 1, -180), "up")
holdButton("▼", UDim2.new(1, -90, 1, -100), "down")
-- turbo e freio
holdButton("TURBO", UDim2.new(1, -180, 1, -100), "boost", UDim2.new(0, 80, 0, 70), Color3.fromRGB(180, 110, 20))
holdButton("FREIO", UDim2.new(1, -270, 1, -100), "brake", UDim2.new(0, 80, 0, 70), Color3.fromRGB(150, 40, 40))

-- entrar / sair
local enterBtn = padButton("ENTRAR / SAIR", UDim2.new(1, -180, 1, -180), UDim2.new(0, 80, 0, 70), GREEN)
enterBtn.TextSize = 12
enterBtn.TextWrapped = true
track(enterBtn.MouseButton1Click:Connect(toggleTractor))

-- arrastar painel
local dragging, dragStart, startPos
track(title.InputBegan:Connect(function(i)
	if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
		dragging = true
		dragStart = i.Position
		startPos = frame.Position
	end
end))
track(UIS.InputChanged:Connect(function(i)
	if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then
		local d = i.Position - dragStart
		frame.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X, startPos.Y.Scale, startPos.Y.Offset + d.Y)
	end
end))
track(UIS.InputEnded:Connect(function(i)
	if i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch then
		dragging = false
	end
end))

env.TratorCleanup = function()
	removeTractor()
	for _, c in ipairs(conns) do
		pcall(function() c:Disconnect() end)
	end
	conns = {}
	pcall(function() gui:Destroy() end)
	env.TratorCleanup = nil
end

spawnTractor()
