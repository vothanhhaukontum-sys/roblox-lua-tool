--// APVP HUB - FULL FIX LAG (1 NÚT) - Executor / LocalScript / Autoexec
local AUTO_START = false   -- đổi thành true nếu muốn tự bật khi chạy script (autoexec)

local Players    = game:GetService("Players")
local Lighting   = game:GetService("Lighting")
local RunService = game:GetService("RunService")
local UIS        = game:GetService("UserInputService")
local Stats      = game:GetService("Stats")
local LP         = Players.LocalPlayer
local Terrain    = workspace:FindFirstChildOfClass("Terrain")

-- chạy lại script -> dọn bản cũ, không bị chạy trùng
local env = (getgenv and getgenv()) or _G
if env.__BFFullCleanup then pcall(env.__BFFullCleanup) end

local conns, alive, active, scanId, statusLabel = {}, true, false, 0, nil
local function track(c) conns[#conns + 1] = c return c end

local RANGE_MAP  = 500   -- đảo/model xa hơn mức này (studs) sẽ bị ẩn
local RANGE_NEAR = 250   -- NPC + quái xa hơn mức này bị ẩn

--------------------------------------------------------------------
-- Cache folder (không FindFirstChild cho từng part)
--------------------------------------------------------------------
local F = {}
local function refreshFolders()
    F.Map = workspace:FindFirstChild("Map")
    F.WO  = workspace:FindFirstChild("_WorldOrigin")
end
refreshFolders()
task.spawn(function()
    while alive do task.wait(3); refreshFolders() end
end)

local PROTECT = { Locations = true, EnemySpawns = true, PlayerSpawns = true }

local function isUnder(v, folder)
    return folder ~= nil and v:IsDescendantOf(folder)
end

local function inEffectZone(v)
    local wo = F.WO
    if not wo or not v:IsDescendantOf(wo) then return false end
    local top = v
    while top.Parent and top.Parent ~= wo do top = top.Parent end
    return not PROTECT[top.Name]
end

-- chi tiết trang trí: part nhỏ, nhìn thấy, không va chạm, không tương tác (cỏ, lá, hoa...)
local INTERACT = { "ClickDetector", "ProximityPrompt", "TouchTransmitter", "Script", "LocalScript" }
local function isDecor(p)
    if p.CanCollide or p.Transparency >= 1 or p.Size.Magnitude > 15 then return false end
    if not isUnder(p, F.Map) then return false end
    for _, cls in ipairs(INTERACT) do
        if p:FindFirstChildWhichIsA(cls) then return false end
    end
    return true
end

--------------------------------------------------------------------
-- Tối ưu từng object
--------------------------------------------------------------------
local function optimize(v)
    if v:IsA("Terrain") then return end

    if v:IsA("BasePart") then
        v.CastShadow = false
        v.Material = Enum.Material.SmoothPlastic
        v.Reflectance = 0
        if v:IsA("MeshPart") then
            v.RenderFidelity = Enum.RenderFidelity.Performance
            v.TextureID = ""
        end
        if inEffectZone(v) then
            v.Transparency = 1                  -- part hiệu ứng skill
        elseif isDecor(v) then
            v.LocalTransparencyModifier = 1     -- chi tiết trang trí
        end

    elseif v:IsA("Decal") or v:IsA("Texture") or v:IsA("SurfaceAppearance")
            or v:IsA("Clothing") or v:IsA("ShirtGraphic") then
        v:Destroy()

    elseif v:IsA("SpecialMesh") then
        v.TextureId = ""

    elseif v:IsA("ParticleEmitter") then
        v.Enabled = false
        v.Rate = 0
        v.Lifetime = NumberRange.new(0)         -- chặn cả Emit() của skill
        v.Size = NumberSequence.new(0)

    elseif v:IsA("Trail") or v:IsA("Beam") or v:IsA("Fire") or v:IsA("Smoke")
            or v:IsA("Sparkles") or v:IsA("Highlight") then
        v.Enabled = false

    elseif v:IsA("Explosion") then
        v.BlastPressure = 1
        v.BlastRadius = 1
        v.Visible = false

    elseif v:IsA("Light") then
        v.Enabled = false

    elseif v:IsA("PostEffect") then
        v.Enabled = false

    elseif v:IsA("Atmosphere") then
        v.Density = 0
        v.Haze = 0
        v.Glare = 0

    elseif v:IsA("Sky") then
        v.CelestialBodiesShown = false
        v.StarCount = 0

    elseif v:IsA("Clouds") then
        v:Destroy()
    end
end

--------------------------------------------------------------------
-- Object mới: hàng đợi + giới hạn thời gian mỗi frame (không tự gây lag)
--------------------------------------------------------------------
local queue, qh, qt = {}, 1, 0
local function enqueue(v)
    if active then qt = qt + 1; queue[qt] = v end
end
track(workspace.DescendantAdded:Connect(enqueue))
track(Lighting.DescendantAdded:Connect(enqueue))
track(RunService.Heartbeat:Connect(function()
    local t0 = os.clock()
    while qh <= qt do
        local v = queue[qh]
        queue[qh] = nil
        qh = qh + 1
        pcall(optimize, v)
        if os.clock() - t0 > 0.002 then break end
    end
    if qh > qt then qh, qt = 1, 0 end
end))

local function watch(prop, want)
    track(Lighting:GetPropertyChangedSignal(prop):Connect(function()
        if active and Lighting[prop] ~= want then Lighting[prop] = want end
    end))
end
watch("GlobalShadows", false)
watch("FogEnd", 9e9)
watch("FogStart", 9e9)

--------------------------------------------------------------------
-- Culling: ẩn đảo / NPC / quái ở xa (đảo ngược được, không xoá gì)
--------------------------------------------------------------------
local cullState = setmetatable({}, { __mode = "k" })

local function setHidden(m, hide, noDecor)
    cullState[m] = hide
    local t0 = os.clock()
    for _, d in ipairs(m:GetDescendants()) do
        if d:IsA("BasePart") then
            local keep = hide or (not noDecor and isDecor(d))
            d.LocalTransparencyModifier = keep and 1 or 0
        end
        if os.clock() - t0 > 0.004 then task.wait(); t0 = os.clock() end
    end
end

local function cullFolder(folder, range)
    local cam = workspace.CurrentCamera
    if not folder or not cam then return end
    local pos = cam.CFrame.Position
    for _, m in ipairs(folder:GetChildren()) do
        if not alive then return end
        if m:IsA("Model") then
            local ok, dist = pcall(function()
                return (m:GetPivot().Position - pos).Magnitude - m:GetExtentsSize().Magnitude / 2
            end)
            if ok then
                local want = dist > range
                if (cullState[m] or false) ~= want then pcall(setHidden, m, want) end
            end
        end
    end
end

task.spawn(function()
    while alive do
        if active then
            cullFolder(F.Map, RANGE_MAP)
            cullFolder(workspace:FindFirstChild("NPCs"), RANGE_NEAR)
            cullFolder(workspace:FindFirstChild("Enemies"), RANGE_NEAR)
        end
        task.wait(1.5)
    end
end)

--------------------------------------------------------------------
-- BẬT FULL
--------------------------------------------------------------------
local function enable()
    active = true
    scanId = scanId + 1
    local my = scanId

    pcall(function() settings().Rendering.QualityLevel = Enum.QualityLevel.Level01 end)
    pcall(function()
        UserSettings():GetService("UserGameSettings").SavedQualityLevel = Enum.SavedQualityLevel.QualityLevel1
    end)
    if setfpscap then pcall(setfpscap, 0) end

    pcall(function()
        Lighting.GlobalShadows = false
        Lighting.FogEnd = 9e9
        Lighting.FogStart = 9e9
        Lighting.ShadowSoftness = 0
        Lighting.EnvironmentDiffuseScale = 0
        Lighting.EnvironmentSpecularScale = 0
    end)
    pcall(function()
        if sethiddenproperty then
            sethiddenproperty(Lighting, "Technology", Enum.Technology.Compatibility)
        end
    end)
    if Terrain then
        pcall(function()
            Terrain.WaterWaveSize = 0
            Terrain.WaterWaveSpeed = 0
            Terrain.WaterReflectance = 0
            Terrain.WaterTransparency = 0
            if sethiddenproperty then sethiddenproperty(Terrain, "Decoration", false) end
        end)
    end

    if statusLabel then statusLabel.Text = "<b>Đang quét map...</b>" end
    task.spawn(function()
        for _, root in ipairs({ workspace, Lighting }) do
            local list = root:GetDescendants()
            local t0 = os.clock()
            for _, v in ipairs(list) do
                if my ~= scanId then return end
                pcall(optimize, v)
                if os.clock() - t0 > 0.004 then task.wait(); t0 = os.clock() end
            end
        end
        if statusLabel and my == scanId then
            statusLabel.Text = 'Xong! Đảo/quái ở xa <font color="#FF3B3B"><b>tự ẩn</b></font>. Texture đã xoá chỉ có lại khi rejoin.'
        end
    end)
end

-------------------------------------------------------------------------------------------------------------------------- PHẦN NỐI UI MỚI
local UserInputService = UIS
local TweenService = game:GetService("TweenService")
local UI_SIZE = 0.8 -- cỡ UI (1 = cỡ cũ)
local LOGO_IMAGE = "" -- "rbxassetid://..." nếu bạn có logo riêng
local playerGui = LP:WaitForChild("PlayerGui")

for _, name in ipairs({ "ApvpHub", "ApvpHub_UI", "ApvpHub_TempUI" }) do
	local old = playerGui:FindFirstChild(name)
	if old then old:Destroy() end
end

local closed = false
local uiConns = {}
local function connect(signal, callback)
	local c = signal:Connect(callback)
	table.insert(uiConns, c)
	return c
end

---------------------------------------------------------------- UI
local C = {
	bg = Color3.fromRGB(10, 8, 12),
	card = Color3.fromRGB(19, 12, 17),
	dark = Color3.fromRGB(70, 8, 22),
	red = Color3.fromRGB(255, 36, 68),
	white = Color3.fromRGB(248, 244, 247),
	muted = Color3.fromRGB(188, 180, 190),
}

local MONT = "rbxasset://fonts/families/Montserrat.json"
local BOLD = Font.new(MONT, Enum.FontWeight.Bold)
local HEAVY = Font.new(MONT, Enum.FontWeight.ExtraBold, Enum.FontStyle.Italic)
local BODY = Font.new("rbxasset://fonts/families/BuilderSans.json", Enum.FontWeight.Medium)

local function make(className, props, parent)
	local obj = Instance.new(className)
	for k, v in pairs(props) do (obj :: any)[k] = v end
	obj.Parent = parent
	return obj
end

local function box(className, x, y, w, h, parent, props)
	local p = props or {}
	p.Position = UDim2.fromOffset(x, y)
	p.Size = UDim2.fromOffset(w, h)
	p.BorderSizePixel = 0
	return make(className, p, parent)
end

local function round(obj, radius)
	make("UICorner", { CornerRadius = UDim.new(0, radius) }, obj)
end

local function stroke(obj, thickness, transparency, color)
	return make("UIStroke", {
		Color = color or C.red,
		Thickness = thickness,
		Transparency = transparency or 0,
		ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
	}, obj)
end

-- Viền neon chuyển sắc trắng -> đỏ -> đỏ tối
local function neon(obj, thickness)
	local s = stroke(obj, thickness, 0, Color3.new(1, 1, 1))
	make("UIGradient", {
		Rotation = 25,
		Color = ColorSequence.new({
			ColorSequenceKeypoint.new(0, Color3.fromRGB(230, 205, 220)),
			ColorSequenceKeypoint.new(0.25, C.dark),
			ColorSequenceKeypoint.new(0.65, C.red),
			ColorSequenceKeypoint.new(1, C.red),
		}),
	}, s)
	return s
end

local function shade(obj, top, bottom)
	obj.BackgroundColor3 = Color3.new(1, 1, 1)
	make("UIGradient", { Rotation = 90, Color = ColorSequence.new(top, bottom) }, obj)
end

local function label(parent, x, y, w, h, value, size, font, color, center)
	return box("TextLabel", x, y, w, h, parent, {
		BackgroundTransparency = 1,
		Text = value,
		TextSize = size,
		FontFace = font,
		TextColor3 = color or C.white,
		TextXAlignment = center and Enum.TextXAlignment.Center or Enum.TextXAlignment.Left,
	})
end

local function divider(parent, x, y, h)
	box("Frame", x, y, 2, h, parent, { BackgroundColor3 = C.red })
end

local function logo(parent, x, y, size)
	local holder = box("Frame", x, y, size, size, parent, { BackgroundTransparency = 1 })
	if LOGO_IMAGE ~= "" then
		box("ImageLabel", 0, 0, size, size, holder, {
			BackgroundTransparency = 1, Image = LOGO_IMAGE,
		})
		return
	end
	local ring = box("Frame", 0, size * 0.34, size, size * 0.32, holder, {
		BackgroundTransparency = 1, Rotation = -24,
	})
	make("UICorner", { CornerRadius = UDim.new(1, 0) }, ring)
	stroke(ring, 2)
	local a = label(holder, 0, 0, size, size, "A", math.floor(size * 0.92), HEAVY, C.white, true)
	stroke(a, 1, 0.2).ApplyStrokeMode = Enum.ApplyStrokeMode.Contextual
end

local gui = Instance.new("ScreenGui")
gui.Name = "ApvpHub"
gui.ResetOnSpawn = false
gui.DisplayOrder = 999
gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
local okParent = pcall(function()
	gui.Parent = (gethui and gethui()) or game:GetService("CoreGui")
end)
if not okParent or not gui.Parent then gui.Parent = playerGui end

-- Bảng chính (kích thước thiết kế 500 x 268)
local main = box("Frame", 12, 8, 500, 268, gui, { Active = true })
shade(main, Color3.fromRGB(16, 10, 15), C.bg)
round(main, 14)
neon(main, 2.5)
local mainScale = make("UIScale", {}, main)

-- Thanh tiêu đề
local top = box("Frame", 0, 0, 500, 46, main, { BackgroundTransparency = 1, Active = true })
logo(top, 12, 4, 40)
divider(top, 66, 11, 24)
label(top, 78, 0, 88, 46, "Apvp Hub", 15, BOLD)
divider(top, 169, 14, 18)
local fpsText = label(top, 172, 0, 68, 46, "FPS --", 14, BOLD, C.white, true)
divider(top, 241, 14, 18)
local pingText = label(top, 244, 0, 66, 46, "--ms", 14, BOLD, C.white, true)
divider(top, 311, 14, 18)
local ramText = label(top, 314, 0, 90, 46, "--MB", 14, BOLD, C.white, true)
box("Frame", 8, 46, 484, 1, main, { BackgroundColor3 = C.red, BackgroundTransparency = 0.5 })

local function topButton(symbol, x, fill, color)
	local b = box("TextButton", x, 8, 36, 30, top, {
		BackgroundColor3 = fill, Text = symbol, TextColor3 = color,
		FontFace = BOLD, TextSize = 18, AutoButtonColor = false,
	})
	round(b, 7)
	local s = stroke(b, 1.5, 0.3)
	connect(b.MouseEnter, function() s.Transparency = 0 end)
	connect(b.MouseLeave, function() s.Transparency = 0.3 end)
	return b
end

local minimize = topButton("–", 410, C.card, C.white)
local closeButton = topButton("X", 454, C.dark, C.red)

-- Nút FULL (neo ở tâm để hiệu ứng bấm co đều)
local glow = box("Frame", 250, 102, 476, 96, main, {
	AnchorPoint = Vector2.new(0.5, 0.5), BackgroundTransparency = 1,
})
round(glow, 14)
local glowStroke = stroke(glow, 6, 0.82)

local full = box("TextButton", 250, 102, 476, 96, main, {
	AnchorPoint = Vector2.new(0.5, 0.5), Text = "", AutoButtonColor = false,
})
shade(full, Color3.fromRGB(14, 9, 13), Color3.fromRGB(58, 9, 22))
round(full, 14)
neon(full, 2)
local fullScale = make("UIScale", {}, full)

-- Vệt chéo trang trí
for i = 0, 2 do
	box("Frame", 426 + i * 13, 66, 7, 30, full, {
		BackgroundColor3 = C.red, BackgroundTransparency = 0.25 + i * 0.2, Rotation = 40,
	})
end
label(full, 432, 30, 30, 30, "✦", 24, BODY, C.white, true)

local ring = box("Frame", 14, 39, 76, 20, full, { BackgroundTransparency = 1, Rotation = -24 })
make("UICorner", { CornerRadius = UDim.new(1, 0) }, ring)
stroke(ring, 2)
local icon = box("Frame", 24, 20, 56, 56, full, { BackgroundColor3 = C.card })
make("UICorner", { CornerRadius = UDim.new(1, 0) }, icon)
stroke(icon, 3)
local bang = label(icon, 0, 0, 56, 56, "!", 32, HEAVY, C.white, true)
local check = box("Frame", 0, 0, 56, 56, icon, { BackgroundTransparency = 1, Visible = false })
box("Frame", 20, 32, 16, 6, check, {
	AnchorPoint = Vector2.new(0.5, 0.5), BackgroundColor3 = C.white, Rotation = 45,
})
box("Frame", 33, 27, 28, 6, check, {
	AnchorPoint = Vector2.new(0.5, 0.5), BackgroundColor3 = C.white, Rotation = -48,
})
divider(full, 101, 20, 56)

local fullText = label(full, 108, 26, 320, 44, 'BẬT <font color="#FF2444">FULL</font> FIX LAG', 25, HEAVY, C.white, true)
fullText.RichText = true
local subText = label(full, 108, 63, 320, 20, "", 14, BODY, C.muted, true)

-- Dòng trạng thái
local info = box("Frame", 18, 163, 22, 22, main, { BackgroundColor3 = C.card })
make("UICorner", { CornerRadius = UDim.new(1, 0) }, info)
stroke(info, 2)
label(info, 0, 0, 22, 22, "!", 15, BOLD, C.red, true)
local status = label(main, 50, 155, 438, 38, 'Bấm 1 lần là bật hết. Tiêu đề đỏ = <font color="#FF4040"><b>ping &gt; 200ms</b></font> (lag mạng, script không fix được).', 13, BODY, C.muted)
status.TextWrapped = true
status.RichText = true
statusLabel = status

-- Hàng phím
local keys = {}
local function keyCap(name, code, x, w)
	local k = box("Frame", x, 204, w, 52, main)
	k.BackgroundColor3 = C.card
	round(k, 11)
	local s = neon(k, 2)
	label(k, 0, 0, w, 52, name, name == "✦  SPACE" and 18 or 22, HEAVY, C.white, true)
	table.insert(keys, { frame = k, stroke = s, code = code })
end
keyCap("W", Enum.KeyCode.W, 15, 66)
keyCap("A", Enum.KeyCode.A, 91, 66)
keyCap("S", Enum.KeyCode.S, 167, 66)
keyCap("D", Enum.KeyCode.D, 243, 66)
keyCap("✦  SPACE", Enum.KeyCode.Space, 319, 166)

-- Thanh thu nhỏ
local mini = box("TextButton", 12, 8, 236, 66, gui, {
	BackgroundTransparency = 1, Text = "", AutoButtonColor = false, Visible = false,
})
local miniScale = make("UIScale", {}, mini)
local miniBody = box("Frame", 44, 9, 190, 48, mini, { BackgroundColor3 = C.bg })
round(miniBody, 12)
neon(miniBody, 2)
label(miniBody, 30, 5, 130, 21, "Apvp Hub", 15, BOLD)
local miniStats = label(miniBody, 30, 26, 130, 17, "FPS -- | --ms", 13, BODY, C.muted)
label(miniBody, 164, 0, 20, 48, "▶", 14, BOLD, C.red, true)
local miniLogo = box("Frame", 2, 2, 62, 62, mini, { BackgroundColor3 = C.card })
make("UICorner", { CornerRadius = UDim.new(1, 0) }, miniLogo)
stroke(miniLogo, 2.5)
logo(miniLogo, 7, 7, 48)
local dot = box("Frame", 49, 2, 13, 13, mini, { BackgroundColor3 = C.red })
make("UICorner", { CornerRadius = UDim.new(1, 0) }, dot)

---------------------------------------------------------------- TRANG TRÍ
-- Chỉ là hình ảnh. ZIndex = 0 để luôn nằm dưới chữ.
do
	local tweens = {}
	local function loop(obj, seconds, goal, reverses, delayTime)
		local t = TweenService:Create(obj, TweenInfo.new(seconds, Enum.EasingStyle.Sine,
			Enum.EasingDirection.InOut, -1, reverses, delayTime or 0), goal)
		t:Play()
		table.insert(tweens, t)
	end
	gui.Destroying:Connect(function()
		for _, t in ipairs(tweens) do t:Cancel() end
	end)

	local function overlay(parent, radius, color)
		local f = make("Frame", {
			Size = UDim2.fromScale(1, 1), BorderSizePixel = 0, ZIndex = 0,
			BackgroundColor3 = color,
		}, parent)
		round(f, radius)
		return f
	end

	local function fade(obj, rotation, points)
		local keypoints = {}
		for _, p in ipairs(points) do
			table.insert(keypoints, NumberSequenceKeypoint.new(p[1], p[2]))
		end
		return make("UIGradient", {
			Rotation = rotation, Transparency = NumberSequence.new(keypoints),
		}, obj)
	end

	-- Quầng sáng đỏ nhiều lớp
	local function halo(parent, radius)
		for i, alpha in ipairs({ 0.78, 0.88, 0.94 }) do
			local f = overlay(parent, radius, C.red)
			f.BackgroundTransparency = 1
			stroke(f, i * 4, alpha)
		end
	end

	-- Vệt bóng kính ở mép trên
	local function gloss(parent, width)
		local line = make("Frame", {
			Position = UDim2.new(0, 12, 0, 2), Size = UDim2.fromOffset(width - 24, 1),
			BackgroundColor3 = Color3.new(1, 1, 1), BorderSizePixel = 0, ZIndex = 0,
		}, parent)
		fade(line, 0, { { 0, 1 }, { 0.2, 0.25 }, { 0.5, 0.85 }, { 0.8, 0.2 }, { 1, 1 } })
	end

	halo(main, 14)
	halo(miniBody, 12)
	gloss(main, 500)
	gloss(full, 476)
	gloss(miniBody, 190)

	-- Ánh đỏ hắt từ góc dưới phải
	fade(overlay(main, 14, C.red), 35, { { 0, 1 }, { 0.55, 1 }, { 1, 0.7 } })
	fade(overlay(full, 14, C.red), 15, { { 0, 0.88 }, { 0.35, 1 }, { 0.7, 1 }, { 1, 0.55 } })

	-- Vệt sáng quét ngang nút FULL
	local shine = fade(overlay(full, 14, Color3.new(1, 1, 1)), 20,
		{ { 0, 1 }, { 0.42, 1 }, { 0.5, 0.86 }, { 0.58, 1 }, { 1, 1 } })
	shine.Offset = Vector2.new(-1, 0)
	loop(shine, 1.4, { Offset = Vector2.new(1, 0) }, false, 1.8)

	-- Vòng icon phát sáng nhịp nhàng
	local pulse = overlay(icon, 28, C.red)
	pulse.BackgroundTransparency = 1
	loop(stroke(pulse, 8, 0.65), 1.1, { Transparency = 0.93 }, true)

	-- Ngôi sao lấp lánh
	for _, s in ipairs({ { 14, 8, 18 }, { 84, 70, 12 }, { 400, 12, 13 } }) do
		local star = label(full, s[1], s[2], s[3], s[3], "✦", s[3], BODY, C.white, true)
		loop(star, 0.9, { TextTransparency = 0.8 }, true, s[3] / 20)
	end

	-- Phím nổi khối
	for _, item in ipairs(keys) do
		make("UIGradient", {
			Rotation = 90,
			Color = ColorSequence.new(Color3.new(1, 1, 1), Color3.fromRGB(130, 110, 120)),
		}, item.frame)
		gloss(item.frame, item.frame.Size.X.Offset)
	end
end

---------------------------------------------------------------- KÉO THẢ, SCALE
local function clamp(target)
	local screen, size = gui.AbsoluteSize, target.AbsoluteSize
	if screen.X <= 0 then return end
	local p = target.Position
	target.Position = UDim2.fromOffset(
		math.clamp(p.X.Offset, 0, math.max(0, screen.X - size.X)),
		math.clamp(p.Y.Offset, 0, math.max(0, screen.Y - size.Y))
	)
end

local drag = nil
local function makeDraggable(handle, target, onTap)
	connect(handle.InputBegan, function(input)
		if drag then return end
		if input.UserInputType == Enum.UserInputType.MouseButton1
			or input.UserInputType == Enum.UserInputType.Touch then
			drag = { input = input, start = input.Position, origin = target.Position,
				target = target, onTap = onTap, moved = false }
		end
	end)
end

local function isDragInput(input, moving)
	if not drag then return false end
	if drag.input.UserInputType == Enum.UserInputType.Touch then
		return input == drag.input -- chỉ theo đúng ngón đã chạm
	end
	local wanted = moving and Enum.UserInputType.MouseMovement or Enum.UserInputType.MouseButton1
	return input.UserInputType == wanted
end

connect(UserInputService.InputChanged, function(input)
	if not isDragInput(input, true) then return end
	local delta = input.Position - drag.start
	if Vector2.new(delta.X, delta.Y).Magnitude > 6 then drag.moved = true end
	if drag.moved then
		drag.target.Position = UDim2.fromOffset(
			drag.origin.X.Offset + delta.X, drag.origin.Y.Offset + delta.Y)
		clamp(drag.target)
	end
end)

connect(UserInputService.InputEnded, function(input)
	if not isDragInput(input, false) then return end
	local finished = drag
	drag = nil
	if not finished.moved and finished.onTap then finished.onTap() end
end)

local function rescale()
	local screen = gui.AbsoluteSize
	if screen.X <= 0 then return end
	local scale = math.clamp(math.min(screen.X * 0.45 / 500, screen.Y * 0.55 / 268), 0.55, 1)
	mainScale.Scale = scale * UI_SIZE
	miniScale.Scale = math.max(scale, 0.75) * UI_SIZE
	task.defer(function()
		if not closed then clamp(main); clamp(mini) end
	end)
end
connect(gui:GetPropertyChangedSignal("AbsoluteSize"), rescale)
rescale()

makeDraggable(top, main)
makeDraggable(mini, mini, function()
	main.Position = mini.Position
	mini.Visible = false
	main.Visible = true
	task.defer(clamp, main)
end)

connect(minimize.Activated, function()
	mini.Position = main.Position
	main.Visible = false
	mini.Visible = true
	drag = nil
end)

connect(closeButton.Activated, function()
	gui:Destroy()
end)

---------------------------------------------------------------- NÚT FULL (gọi enable() gốc)
local function tween(obj, props)
	TweenService:Create(obj, TweenInfo.new(0.12), props):Play()
end

connect(full.MouseEnter, function() tween(glowStroke, { Transparency = 0.6 }) end)
connect(full.MouseLeave, function()
	tween(glowStroke, { Transparency = 0.82 })
	tween(fullScale, { Scale = 1 })
end)
connect(full.InputBegan, function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then
		tween(fullScale, { Scale = 0.97 })
	end
end)
connect(full.InputEnded, function() tween(fullScale, { Scale = 1 }) end)

local function setTitle(value, sub)
	fullText.Position = UDim2.fromOffset(108, 16)
	fullText.TextSize = 32
	fullText.Text = value
	subText.Text = sub
end

-- enable() quét nền và chỉ ghi "Xong!" khi quét hết, nên chờ chữ đó mới báo ĐÃ BẬT
connect(status:GetPropertyChangedSignal("Text"), function()
	if string.sub(status.Text, 1, 5) == "Xong!" then
		bang.Visible = false
		check.Visible = true
		setTitle('ĐÃ BẬT <font color="#FF2444">FULL</font>', "(bấm = quét lại)")
	end
end)

local function press()
	bang.Visible = true
	check.Visible = false
	setTitle("ĐANG QUÉT...", "(chờ một chút)")
	local ok, err = pcall(enable)
	if not ok then
		warn("[Apvp Hub] Fix lag lỗi: " .. tostring(err))
		setTitle("BỊ LỖI", "(bấm để thử lại)")
		status.Text = "Lỗi khi fix lag, xem Output (F9)."
	end
end
connect(full.Activated, press)

---------------------------------------------------------------- PHÍM, FPS, PING, RAM
local frames, last = 0, os.clock()
connect(RunService.RenderStepped, function()
	local typing = UserInputService:GetFocusedTextBox() ~= nil
	for _, item in ipairs(keys) do
		local pressed = not typing and UserInputService:IsKeyDown(item.code)
		item.frame.BackgroundColor3 = pressed and Color3.fromRGB(150, 14, 45) or C.card
		item.stroke.Thickness = pressed and 3.5 or 2
	end

	frames += 1
	local now = os.clock()
	if now - last < 1 then return end
	local fps = math.floor(frames / (now - last) + 0.5)
	frames, last = 0, now

	local okPing, ping = pcall(function()
		return math.floor(Stats.Network.ServerStatsItem["Data Ping"]:GetValue())
	end)
	local okRam, ram = pcall(function()
		return math.floor(Stats:GetTotalMemoryUsageMb())
	end)
	local pingString = okPing and (ping .. "ms") or "--ms"

	fpsText.Text = "FPS " .. fps
	pingText.Text = pingString
	pingText.TextColor3 = (okPing and ping > 200) and C.red or C.white
	ramText.Text = okRam and (ram .. "MB") or "--MB"
	miniStats.Text = "FPS " .. fps .. " | " .. pingString
end)

---------------------------------------------------------------- DỌN DẸP
-- Đóng UI: chỉ ngắt phần UI, fix lag vẫn chạy ngầm như bản gốc
gui.Destroying:Connect(function()
	closed = true
	drag = nil
	for _, c in ipairs(uiConns) do c:Disconnect() end
	table.clear(uiConns)
end)

-- Chạy lại script: dọn cả UI lẫn logic của bản cũ (giữ như bản gốc)
env.__BFFullCleanup = function()
	alive = false
	active = false
	scanId = scanId + 1
	for _, c in ipairs(conns) do pcall(function() c:Disconnect() end) end
	pcall(function() gui:Destroy() end)
	task.spawn(function()   -- hiện lại các model đang bị ẩn
		for m, hidden in pairs(cullState) do
			if hidden then pcall(setHidden, m, false, true) end
		end
	end)
end

if AUTO_START then
	press()
end
