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
}
local HAKI_KEYWORDS = { "haki", "buso", "aura", "armament", "enhancement" } -- viết thường
local KIT_KEYWORDS = { "kitsune", "kit" } -- tên tool/model trái Kit (viết thường)
local KIT_SKINS = { -- màu riêng cho Kit
	{ "Kit Galaxy", rgb(130, 60, 255), rgb(30, 20, 120), rgb(255, 90, 230), rgb(90, 200, 255) },
	{ "Kit Red", rgb(255, 25, 40), rgb(255, 110, 30), rgb(90, 0, 10) },
}
local EFFECT_RANGE = 80
local REFRESH_TIME = 0.2
local MENU_KEY = Enum.KeyCode.RightControl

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

local function paintPart(part)
	setProp(part, "Color", mainColor())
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

local function onWorldAdded(obj)
	if not isEffect(obj) then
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

local function buildMenu()
	local gui = new("ScreenGui", { Name = "RecolorMenu", ResetOnSpawn = false, DisplayOrder = 101 }, player:WaitForChild("PlayerGui"))
	local main = new("Frame", {
		Size = UDim2.fromOffset(400, 440), AnchorPoint = Vector2.new(0.5, 0.5),
		Position = UDim2.fromScale(0.5, 0.5), BackgroundColor3 = DARK,
	}, gui)
	round(main, 16)
	outline(main, ACCENT, 2)
	new("UIScale", { Scale = math.min(1, workspace.CurrentCamera.ViewportSize.Y / 480) }, main)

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

	local grid = new("Frame", { Size = UDim2.new(1, -16, 0, 250), Position = UDim2.fromOffset(8, 108), BackgroundTransparency = 1 }, main)
	new("UIGridLayout", { CellSize = UDim2.fromOffset(72, 58), CellPadding = UDim2.fromOffset(6, 6), SortOrder = Enum.SortOrder.LayoutOrder }, grid)
	for i, skin in ipairs(SKINS) do
		local card = makeCard(grid, skin, { LayoutOrder = i })
		card.MouseLeave:Connect(function()
			showPreview(selected)
		end)
		card.Activated:Connect(function()
			selectSkin(skin)
			mark("main", card)
			showPreview(skin)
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
	previewFill.BackgroundColor3 = CARD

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
buildMenu()
print("[RecolorMod] UI loaded")
workspace.DescendantAdded:Connect(onWorldAdded)
player.CharacterAdded:Connect(onCharacterAdded)
if player.Character then
	task.spawn(onCharacterAdded, player.Character)
end
while true do
	refresh()
	task.wait(REFRESH_TIME)
end
