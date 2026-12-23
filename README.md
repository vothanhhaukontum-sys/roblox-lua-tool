-- RecolorMod.client.lua
-- Đặt vào: StarterPlayer > StarterPlayerScripts (LocalScript). RightCtrl hoặc nút COLOR để mở bảng.

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local player = Players.LocalPlayer

---------------------------------------------------------------- CONFIG
local rgb = Color3.fromRGB
local SKINS = { -- { ten, mau1, mau2, ... }: thêm/sửa màu ở đây
	{ "Crimson", rgb(220, 20, 45) },
	{ "Ruby Night", rgb(255, 30, 60), rgb(40, 0, 10) },
	{ "Sunset", rgb(255, 90, 60), rgb(255, 190, 70), rgb(170, 50, 160) },
	{ "Lava", rgb(255, 60, 0), rgb(255, 180, 0), rgb(60, 10, 0) },
	{ "Gold", rgb(255, 200, 40), rgb(255, 245, 170) },
	{ "Lemon", rgb(245, 255, 60) },
	{ "Toxic", rgb(120, 255, 0), rgb(20, 70, 0) },
	{ "Emerald", rgb(0, 220, 120), rgb(170, 255, 220) },
	{ "Aqua", rgb(0, 240, 230) },
	{ "Ice", rgb(120, 210, 255), rgb(245, 255, 255) },
	{ "Ocean", rgb(0, 100, 255), rgb(0, 220, 255) },
	{ "Deep Blue", rgb(20, 40, 210) },
	{ "Galaxy", rgb(80, 40, 255), rgb(220, 60, 255), rgb(30, 10, 80) },
	{ "Violet", rgb(160, 60, 255) },
	{ "Sakura", rgb(255, 130, 190), rgb(255, 225, 240) },
	{ "Neon Pink", rgb(255, 0, 160) },
	{ "Candy", rgb(255, 100, 200), rgb(90, 220, 255) },
	{ "Snow", rgb(250, 250, 255) },
	{ "Shadow", rgb(15, 15, 20), rgb(90, 0, 130) },
	{ "Rainbow", rgb(255, 0, 0), rgb(255, 220, 0), rgb(0, 255, 80), rgb(0, 160, 255), rgb(190, 0, 255) },
	{ "Blood Moon", rgb(150, 0, 20), rgb(255, 90, 60), rgb(25, 0, 10) },
	{ "Peach", rgb(255, 170, 130), rgb(255, 230, 200) },
	{ "Mint", rgb(140, 255, 200), rgb(235, 255, 245) },
	{ "Forest", rgb(30, 140, 60), rgb(180, 230, 90) },
	{ "Aurora", rgb(40, 255, 170), rgb(60, 140, 255), rgb(170, 80, 255) },
	{ "Thunder", rgb(255, 240, 80), rgb(80, 200, 255), rgb(255, 255, 255) },
	{ "Plasma", rgb(255, 40, 220), rgb(60, 60, 255) },
	{ "Magma Core", rgb(255, 130, 0), rgb(90, 0, 0), rgb(255, 230, 120) },
	{ "Frost Fire", rgb(90, 200, 255), rgb(255, 100, 40) },
	{ "Royal", rgb(70, 40, 190), rgb(255, 205, 60) },
	{ "Silver", rgb(190, 200, 215), rgb(245, 248, 255) },
	{ "Void", rgb(60, 0, 110), rgb(5, 0, 12), rgb(200, 120, 255) },
	-- tông "áp lực": nền đen tương phản màu rực
	{ "Demon King", rgb(255, 0, 25), rgb(10, 0, 0), rgb(130, 0, 0) },
	{ "Black Flame", rgb(20, 0, 30), rgb(150, 0, 255), rgb(0, 0, 0) },
	{ "Hellfire", rgb(255, 70, 0), rgb(15, 0, 0), rgb(255, 0, 0), rgb(255, 190, 0) },
	{ "Black Lightning", rgb(0, 0, 0), rgb(255, 0, 60), rgb(0, 0, 0), rgb(255, 255, 255) },
	{ "Abyss", rgb(0, 40, 90), rgb(0, 0, 5), rgb(0, 200, 255) },
	{ "Reaper", rgb(120, 255, 180), rgb(0, 12, 8), rgb(0, 130, 90) },
	{ "Dark Emperor", rgb(255, 180, 0), rgb(8, 6, 0), rgb(150, 0, 0) },
	{ "Eclipse", rgb(255, 130, 20), rgb(0, 0, 0), rgb(0, 0, 0), rgb(255, 240, 200) },
	{ "Venom", rgb(170, 0, 255), rgb(5, 0, 10), rgb(90, 255, 0) },
	{ "White Wrath", rgb(255, 255, 255), rgb(255, 20, 40), rgb(0, 0, 0) },
}
local HAKI_KEYWORDS = { "haki", "buso", "aura", "armament", "enhancement" } -- viết thường
local KIT_KEYWORDS = { "kitsune", "kit" } -- tên tool/model trái Kit (viết thường)
-- { ten, chinh (than), toi (chi tiet toi), nhan (phan sang), phat sang (neon) }
local KIT_SKINS = {
	{ "Kit Galaxy", rgb(115, 60, 235), rgb(20, 12, 70), rgb(255, 120, 225), rgb(110, 225, 255) },
	{ "Kit Red", rgb(200, 20, 40), rgb(45, 0, 8), rgb(255, 120, 35), rgb(255, 220, 110) },
}
local EFFECT_RANGE = 1000
local REFRESH_TIME = 0.2
local MENU_KEY = Enum.KeyCode.RightControl
local AUTO_HIDE = true -- tự ẩn bảng sau khi chọn màu
local CYCLE_TIME = 1.5 -- giây mỗi màu khi Auto cycle
local OLD_SCRIPT_NAMES = { "RecolorMod", "RecolorMod.client", "KitGalaxy", "KitGalaxy.client" }

---------------------------------------------------------------- STATE
local weak = { __mode = "k" }
local selected = nil -- nil = màu gốc
local kitSkin = nil -- màu riêng khi dùng Kit
local current = nil -- màu đang được tô
local records = setmetatable({}, weak) -- [obj] = { orig = {}, painted = {} }
local worldEffects = setmetatable({}, weak)
local bodyBase = setmetatable({}, weak) -- màu da lúc spawn
local hiddenSurfaces = {} -- [SurfaceAppearance] = parent cũ

---------------------------------------------------------------- COLOR
local function mainColor()
	return current[2]
end

local function makeSequence(skin)
	local count = #skin - 1
	if count == 1 then
		return ColorSequence.new(skin[2])
	end
	local points = {}
	for i = 1, count do
		table.insert(points, ColorSequenceKeypoint.new((i - 1) / (count - 1), skin[i + 1]))
	end
	return ColorSequence.new(points)
end

local function setProp(obj, prop, value)
	local rec = records[obj]
	if not rec then
		rec = { orig = {}, painted = {} }
		records[obj] = rec
	end
	if rec.painted[prop] == nil or obj[prop] ~= rec.painted[prop] then
		rec.orig[prop] = obj[prop] -- game vừa đổi giá trị: lưu làm gốc mới
	end
	obj[prop] = value
	rec.painted[prop] = obj[prop]
end

local function restoreAll()
	for obj, rec in pairs(records) do
		for prop, painted in pairs(rec.painted) do
			if obj[prop] == painted then
				obj[prop] = rec.orig[prop]
			end
		end
	end
	for surface, parent in pairs(hiddenSurfaces) do
		surface.Parent = parent
	end
	table.clear(records)
	table.clear(hiddenSurfaces)
end

---------------------------------------------------------------- PAINT
local function paintEffect(obj)
	if obj:IsA("ParticleEmitter") or obj:IsA("Trail") or obj:IsA("Beam") then
		setProp(obj, "Color", makeSequence(current))
	elseif obj:IsA("Light") or obj:IsA("Smoke") then
		setProp(obj, "Color", mainColor())
	elseif obj:IsA("Fire") then
		setProp(obj, "Color", mainColor())
		setProp(obj, "SecondaryColor", current[#current])
	elseif obj:IsA("Sparkles") then
		setProp(obj, "SparkleColor", mainColor())
	elseif obj:IsA("Highlight") then
		setProp(obj, "FillColor", mainColor())
		setProp(obj, "OutlineColor", current[#current])
	end
end

-- Kit: chia màu theo độ sáng gốc của từng part để giữ được các lớp
local function toneFor(part)
	if current ~= kitSkin then
		return mainColor()
	end
	if part.Material == Enum.Material.Neon then
		local wave = (math.sin(os.clock() * 3 + part.Size.Magnitude) + 1) / 2
		return current[5]:Lerp(current[4], wave)
	end
	local rec = records[part]
	local base = (rec and rec.orig.Color) or part.Color
	local light = base.R * 0.3 + base.G * 0.59 + base.B * 0.11
	if light < 0.3 then
		return current[3]
	elseif light > 0.75 then
		return current[4]
	end
	return current[2]
end

local function paintPart(part)
	setProp(part, "Color", toneFor(part))
	if part:IsA("UnionOperation") then
		setProp(part, "UsePartColor", true)
	elseif part:IsA("MeshPart") then
		setProp(part, "TextureID", "") -- bỏ texture để ăn màu
	end
	for _, child in ipairs(part:GetChildren()) do
		if child:IsA("SpecialMesh") then
			setProp(child, "TextureId", "")
		elseif child:IsA("Decal") then
			setProp(child, "Color3", mainColor())
		elseif child:IsA("SurfaceAppearance") then
			hiddenSurfaces[child] = part
			child.Parent = nil
		end
	end
end

---------------------------------------------------------------- DETECT
local function hasHakiName(name)
	local lower = string.lower(name)
	for _, word in ipairs(HAKI_KEYWORDS) do
		if string.find(lower, word, 1, true) then
			return true
		end
	end
	return false
end

local function hasKitName(name)
	local lower = string.lower(name)
	for _, word in ipairs(KIT_KEYWORDS) do
		if string.find(lower, word, 1, true) then
			return true
		end
	end
	return false
end

local function isUsingKit(character)
	for _, child in ipairs(character:GetChildren()) do
		if (child:IsA("Tool") or child:IsA("Model")) and hasKitName(child.Name) then
			return true
		end
	end
	return false
end

local function isToolOrHaki(obj, character)
	local node = obj
	while node and node ~= character and node ~= game do
		if node:IsA("Tool") or hasHakiName(node.Name) or (kitSkin and hasKitName(node.Name)) then
			return true
		end
		node = node.Parent
	end
	return false
end

-- haki trên cơ thể: part đổi màu/vật liệu so với lúc spawn
local function isBodyHaki(part, character)
	local base = bodyBase[part]
	if part.Parent ~= character or not base then
		return false
	end
	local rec = records[part]
	if rec and part.Color == rec.painted.Color then
		return true
	end
	return part.Color ~= base.color or part.Material ~= base.material
end

local function paintCharacterObject(obj, character)
	if obj:IsA("BasePart") then
		if obj.Name == "HumanoidRootPart" then
			return
		end
		if obj.Material == Enum.Material.Neon or isToolOrHaki(obj, character) or isBodyHaki(obj, character) then
			paintPart(obj)
		end
	else
		paintEffect(obj)
	end
end

local function paintWorldObject(obj)
	if obj:IsA("BasePart") then
		paintPart(obj)
	else
		paintEffect(obj)
	end
end

---------------------------------------------------------------- REFRESH
---------------------------------------------------------------- KIT AURA
local aura = {} -- các object hiệu ứng đang gắn
local auraSkin = nil

local function addAuraObject(className, parent, props)
	local obj = Instance.new(className)
	for k, v in pairs(props) do
		obj[k] = v
	end
	obj.Name = "KitAura"
	obj.Parent = parent
	table.insert(aura, obj)
	return obj
end

local function removeAura()
	for _, obj in ipairs(aura) do
		obj:Destroy()
	end
	table.clear(aura)
	auraSkin = nil
end

local function buildAura(root, skin)
	local colors = makeSequence(skin)
	addAuraObject("ParticleEmitter", root, { -- tia sao
		Color = colors, LightEmission = 1, Rate = 25,
		Size = NumberSequence.new(0.35, 0), Lifetime = NumberRange.new(0.6, 1.4),
		Speed = NumberRange.new(2, 5), SpreadAngle = Vector2.new(180, 180),
	})
	addAuraObject("ParticleEmitter", root, { -- quầng mờ
		Color = colors, LightEmission = 0.8, Rate = 8,
		Size = NumberSequence.new(2.5, 4), Transparency = NumberSequence.new(0.85, 1),
		Lifetime = NumberRange.new(0.8, 1.2), Speed = NumberRange.new(0, 1),
	})
	addAuraObject("PointLight", root, { Color = skin[5], Range = 12, Brightness = 1.5 })
	local top = addAuraObject("Attachment", root, { Position = Vector3.new(0, 1.2, 0) })
	local bottom = addAuraObject("Attachment", root, { Position = Vector3.new(0, -1.8, 0) })
	addAuraObject("Trail", root, { -- vệt khi di chuyển
		Attachment0 = top, Attachment1 = bottom, Color = colors, LightEmission = 1,
		Transparency = NumberSequence.new(0.35, 1), Lifetime = 0.35,
	})
end

local function updateAura(character)
	local root = character and character:FindFirstChild("HumanoidRootPart")
	local wanted = (current and current == kitSkin and root) and current or nil
	if wanted == auraSkin and (not aura[1] or aura[1].Parent == root) then
		return
	end
	removeAura()
	if wanted then
		buildAura(root, wanted)
		auraSkin = wanted
	end
end

local function updateCurrent(character)
	local wanted = selected
	if kitSkin and character and isUsingKit(character) then
		wanted = kitSkin
	end
	if wanted ~= current then
		restoreAll()
		current = wanted
	end
end

local function refresh()
	local character = player.Character
	updateCurrent(character)
	updateAura(character)
	if not (current and character) then
		return
	end
	for _, obj in ipairs(character:GetDescendants()) do
		paintCharacterObject(obj, character)
	end
	local backpack = player:FindFirstChildOfClass("Backpack")
	if backpack then
		for _, obj in ipairs(backpack:GetDescendants()) do
			paintCharacterObject(obj, character)
		end
	end
	for obj in pairs(worldEffects) do
		if obj.Parent then
			paintWorldObject(obj)
		end
	end
end

local function selectKitSkin(skin)
	kitSkin = skin
	refresh()
end

local function selectSkin(skin)
	selected = skin
	refresh()
end

---------------------------------------------------------------- WORLD EFFECTS
local function positionOf(obj)
	local node = obj
	while node and node ~= workspace do
		if node:IsA("BasePart") then
			return node.Position
		elseif node:IsA("Attachment") then
			return node.WorldPosition
		end
		node = node.Parent
	end
	return nil
end

local function belongsToCharacter(obj)
	local model = obj:FindFirstAncestorOfClass("Model")
	while model do
		if model:FindFirstChildOfClass("Humanoid") then
			return true
		end
		model = model:FindFirstAncestorOfClass("Model")
	end
	return false
end

local function isEffect(obj)
	if obj:IsA("BasePart") then
		return obj.Material == Enum.Material.Neon or obj.Material == Enum.Material.ForceField
	end
	return obj:IsA("ParticleEmitter") or obj:IsA("Trail") or obj:IsA("Beam") or obj:IsA("Light")
		or obj:IsA("Fire") or obj:IsA("Smoke") or obj:IsA("Sparkles") or obj:IsA("Highlight")
end

-- part của skill nằm trong model có tên Kit (kể cả không phải Neon)
local function isKitPart(obj)
	if not (kitSkin and obj:IsA("BasePart")) then
		return false
	end
	local node = obj
	while node and node ~= workspace do
		if hasKitName(node.Name) then
			return true
		end
		node = node.Parent
	end
	return false
end

local function onWorldAdded(obj)
	if not (isEffect(obj) or isKitPart(obj)) then
		return
	end
	task.defer(function()
		local character = player.Character
		local root = character and character:FindFirstChild("HumanoidRootPart")
		local position = positionOf(obj)
		if not (root and position) or belongsToCharacter(obj) then
			return
		end
		if (position - root.Position).Magnitude <= EFFECT_RANGE then
			worldEffects[obj] = true
			if current then
				paintWorldObject(obj)
			end
		end
	end)
end

local function onCharacterAdded(character)
	restoreAll()
	task.wait(1) -- chờ ngoại hình tải xong
	for _, part in ipairs(character:GetChildren()) do
		if part:IsA("BasePart") then
			bodyBase[part] = { color = part.Color, material = part.Material }
		end
	end
end

---------------------------------------------------------------- UI
local function new(className, props, parent)
	local inst = Instance.new(className)
	for k, v in pairs(props) do
		inst[k] = v
	end
	inst.Parent = parent
	return inst
end

local function makeButton(parent, text, props)
	local button = new("TextButton", {
		Text = text,
		TextColor3 = Color3.new(1, 1, 1),
		TextStrokeTransparency = 0.3,
		Font = Enum.Font.GothamBold,
		TextSize = 12,
		BackgroundColor3 = rgb(55, 55, 70),
	}, parent)
	for k, v in pairs(props) do
		button[k] = v
	end
	new("UICorner", {}, button)
	return button
end

local function addGradient(frame, skin)
	frame.BackgroundColor3 = Color3.new(1, 1, 1)
	new("UIGradient", { Color = makeSequence(skin) }, frame)
end

local DARK, CARD, ACCENT = rgb(16, 17, 24), rgb(28, 30, 42), rgb(125, 105, 255)

local function round(obj, radius)
	new("UICorner", { CornerRadius = UDim.new(0, radius or 10) }, obj)
end

local function outline(obj, color, thickness)
	return new("UIStroke", { Color = color, Thickness = thickness or 1, ApplyStrokeMode = Enum.ApplyStrokeMode.Border }, obj)
end

local function label(parent, text, size, props)
	local l = new("TextLabel", {
		Text = text, TextSize = size, Font = Enum.Font.GothamBold,
		TextColor3 = Color3.new(1, 1, 1), BackgroundTransparency = 1,
	}, parent)
	for k, v in pairs(props) do
		l[k] = v
	end
	return l
end

local function makeDraggable(handle, frame)
	local start, origin
	handle.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
			start, origin = input.Position, frame.Position
			input.Changed:Connect(function()
				if input.UserInputState == Enum.UserInputState.End then
					start = nil
				end
			end)
		end
	end)
	UserInputService.InputChanged:Connect(function(input)
		if start and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
			local d = input.Position - start
			frame.Position = UDim2.new(origin.X.Scale, origin.X.Offset + d.X, origin.Y.Scale, origin.Y.Offset + d.Y)
		end
	end)
end

local cycling, lastCycle = false, 0
local onSkinChanged = function() end -- buildMenu gán lại để cập nhật xem trước

local function applySkin(skin)
	selectSkin(skin)
	onSkinChanged(skin)
end

local function randomSkin()
	local skin = SKINS[math.random(#SKINS)]
	if skin == selected then
		skin = SKINS[math.random(#SKINS)]
	end
	applySkin(skin)
end

local function toggleCycle(button)
	cycling = not cycling
	button.Text = cycling and "Auto cycle: ON" or "Auto cycle: OFF"
end

local function stepCycle()
	if cycling and os.clock() - lastCycle >= CYCLE_TIME then
		lastCycle = os.clock()
		randomSkin()
	end
end

-- tắt script mod màu cũ và xóa UI, hiệu ứng nó để lại
local function disableOldScripts()
	for _, child in ipairs(script.Parent:GetChildren()) do
		if child ~= script and child:IsA("LocalScript") and table.find(OLD_SCRIPT_NAMES, child.Name) then
			child.Disabled = true
		end
	end
end

local function removeOldUI()
	for _, gui in ipairs(player:WaitForChild("PlayerGui"):GetChildren()) do
		if gui.Name == "RecolorMenu" then
			gui:Destroy()
		end
	end
end

local function removeOldAura()
	local character = player.Character
	if not character then
		return
	end
	for _, obj in ipairs(character:GetDescendants()) do
		if obj.Name == "KitAura" then
			obj:Destroy()
		end
	end
end

local function cleanupOldVersions()
	task.wait(0.5) -- chờ bản cũ tạo xong UI rồi mới dọn
	disableOldScripts()
	removeOldUI()
	removeOldAura()
end

local function buildMenu()
	local gui = new("ScreenGui", { Name = "RecolorMenu", ResetOnSpawn = false, DisplayOrder = 101 }, player:WaitForChild("PlayerGui"))
	local main = new("Frame", {
		Size = UDim2.fromOffset(400, 476), AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromScale(0.5, 0.5), BackgroundColor3 = DARK,
	}, gui)
	round(main, 16)
	outline(main, ACCENT, 2)
	new("UIScale", { Scale = math.min(1, workspace.CurrentCamera.ViewportSize.Y / 520) }, main)

	local header = new("Frame", { Size = UDim2.new(1, 0, 0, 44), BackgroundTransparency = 1 }, main)
	label(header, "COLOR STUDIO", 17, { Size = UDim2.new(1, -60, 1, 0), Position = UDim2.fromOffset(16, 0), TextXAlignment = Enum.TextXAlignment.Left })
	makeDraggable(header, main)
	local close = makeButton(header, "X", { Size = UDim2.fromOffset(28, 28), Position = UDim2.new(1, -36, 0, 8), BackgroundColor3 = CARD })

	local preview = new("Frame", { Size = UDim2.new(1, -16, 0, 46), Position = UDim2.fromOffset(8, 52), BackgroundColor3 = CARD }, main)
	round(preview)
	local previewName = label(preview, "Original", 18, { Size = UDim2.fromScale(1, 1), TextStrokeTransparency = 0, ZIndex = 2 })
	local previewFill = new("Frame", { Size = UDim2.fromScale(1, 1), BackgroundColor3 = CARD }, preview)
	round(previewFill)

	local function showPreview(skin)
		local old = previewFill:FindFirstChildOfClass("UIGradient")
		if old then
			old:Destroy()
		end
		previewName.Text = skin and skin[1] or "Original"
		previewFill.BackgroundColor3 = CARD
		if skin then
			addGradient(previewFill, skin)
		end
	end

	local function makeCard(parent, skin, props)
		local card = makeButton(parent, "", props)
		card.BackgroundColor3 = CARD
		local swatch = new("Frame", { Size = UDim2.new(1, -10, 1, -24), Position = UDim2.fromOffset(5, 5) }, card)
		round(swatch, 7)
		addGradient(swatch, skin)
		label(card, skin[1], 10, { Size = UDim2.new(1, 0, 0, 18), Position = UDim2.new(0, 0, 1, -19) })
		card.MouseEnter:Connect(function()
			showPreview(skin)
		end)
		return card
	end

	local strokes = {} -- viền của thẻ đang chọn
	local function mark(group, card)
		if strokes[group] then
			strokes[group]:Destroy()
		end
		strokes[group] = card and outline(card, Color3.new(1, 1, 1), 2)
	end

	local grid = new("ScrollingFrame", {
		Size = UDim2.new(1, -16, 0, 252), Position = UDim2.fromOffset(8, 107), BackgroundTransparency = 1,
		BorderSizePixel = 0, ScrollBarThickness = 5, CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y,
	}, main)
	new("UIPadding", { PaddingLeft = UDim.new(0, 2), PaddingTop = UDim.new(0, 2) }, grid)
	new("UIGridLayout", { CellSize = UDim2.fromOffset(70, 58), CellPadding = UDim2.fromOffset(6, 6), SortOrder = Enum.SortOrder.LayoutOrder }, grid)
	for i, skin in ipairs(SKINS) do
		local card = makeCard(grid, skin, { LayoutOrder = i })
		card.MouseLeave:Connect(function()
			showPreview(selected)
		end)
		card.Activated:Connect(function()
			selectSkin(skin)
			mark("main", card)
			showPreview(skin)
			if AUTO_HIDE then
				main.Visible = false
			end
		end)
	end

	for i, skin in ipairs(KIT_SKINS) do
		local button = makeButton(main, skin[1], { Size = UDim2.fromOffset(124, 30), Position = UDim2.fromOffset(8 + (i - 1) * 130, 368) })
		addGradient(button, skin)
		button.Activated:Connect(function()
			selectKitSkin(skin)
			mark("kit", button)
			showPreview(skin)
		end)
	end
	local kitOff = makeButton(main, "Kit: Off", { Size = UDim2.fromOffset(124, 30), Position = UDim2.fromOffset(268, 368), BackgroundColor3 = CARD })
	kitOff.Activated:Connect(function()
		selectKitSkin(nil)
		mark("kit", nil)
		showPreview(selected)
	end)

	local reset = makeButton(main, "Original color", { Size = UDim2.new(1, -16, 0, 28), Position = UDim2.fromOffset(8, 404), BackgroundColor3 = CARD })
	reset.Activated:Connect(function()
		selectSkin(nil)
		mark("main", nil)
		showPreview(nil)
	end)
	onSkinChanged = function(skin)
		mark("main", nil)
		showPreview(skin)
	end
	local half = UDim2.new(0.5, -11, 0, 28)
	local randomButton = makeButton(main, "Random color", { Size = half, Position = UDim2.fromOffset(8, 440), BackgroundColor3 = ACCENT })
	randomButton.Activated:Connect(randomSkin)
	local cycleButton = makeButton(main, "Auto cycle: OFF", { Size = half, Position = UDim2.new(0.5, 3, 0, 440), BackgroundColor3 = CARD })
	cycleButton.Activated:Connect(function()
		toggleCycle(cycleButton)
	end)

	local function toggleMenu()
		main.Visible = not main.Visible
	end
	close.Activated:Connect(toggleMenu)
	local open = makeButton(gui, "COLOR", { Size = UDim2.fromOffset(60, 26), Position = UDim2.new(0, 10, 0.5, 19), BackgroundColor3 = ACCENT })
	open.Activated:Connect(toggleMenu)
	UserInputService.InputBegan:Connect(function(input, processed)
		if not processed and input.KeyCode == MENU_KEY then
			toggleMenu()
		end
	end)
end

---------------------------------------------------------------- START
cleanupOldVersions()
buildMenu()
print("[RecolorMod] UI loaded")
workspace.DescendantAdded:Connect(onWorldAdded)
player.CharacterAdded:Connect(onCharacterAdded)
if player.Character then
	task.spawn(onCharacterAdded, player.Character)
end
while true do
	stepCycle()
	refresh()
	task.wait(REFRESH_TIME)
end
