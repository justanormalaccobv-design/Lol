-- MMV RECOLOR — SIX IMAGE EDITION
-- Client-side visual script
-- Gun + GunDisplay textures and beam recoloring

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local PlayerGui = player:WaitForChild("PlayerGui")

local GUN_TOOL_NAME = "Gun"

-- ONLY THIS DISPLAY IS TARGETED
local function getMyDisplay()
    local folder = workspace:FindFirstChild("WeaponDisplays")
    if not folder then return nil end

    return folder:FindFirstChild("GunDisplay")
end

-- YOUR SIX IMAGE ASSETS
local Styles = {
    {
        Name = "Honey Gold",
        Texture = "rbxassetid://1798208926039",
        Beam = Color3.fromRGB(255, 190, 65)
    },
    {
        Name = "Gothic Red",
        Texture = "rbxassetid://1798208940296",
        Beam = Color3.fromRGB(170, 20, 40)
    },
    {
        Name = "Strawberry",
        Texture = "rbxassetid://1798208953581",
        Beam = Color3.fromRGB(255, 105, 160)
    },
    {
        Name = "Arcade Pastel",
        Texture = "rbxassetid://1798208980029",
        Beam = Color3.fromRGB(120, 220, 255)
    },
    {
        Name = "Dreamy Lilac",
        Texture = "rbxassetid://1798209052111",
        Beam = Color3.fromRGB(190, 130, 255)
    },
    {
        Name = "Pink Bunny",
        Texture = "rbxassetid://1798209020847",
        Beam = Color3.fromRGB(255, 160, 210)
    }
}

-- THEME
local BLACK = Color3.fromRGB(8, 7, 13)
local PANEL = Color3.fromRGB(17, 13, 26)
local PURPLE = Color3.fromRGB(145, 65, 220)
local LIGHT_PURPLE = Color3.fromRGB(195, 145, 255)
local WHITE = Color3.fromRGB(245, 240, 255)

local CURRENT_STYLE = "Normal"
local TEXTURE_ID = nil
local BEAM_COLOR = nil

local equippedGun = nil
local originalGunProperties = {}
local originalDisplayProperties = {}

local connectedTools = {}
local beamWatchers = {}
local applyingBeam = {}
local displayBeamClones = {}

local status

-- SAVE / RESTORE PROPERTIES
local function saveProperty(store, object, property)
    if not store[object] then
        store[object] = {}
    end

    if store[object][property] == nil then
        local ok, value = pcall(function()
            return object[property]
        end)

        if ok then
            store[object][property] = value
        end
    end
end

local function setSaved(store, object, property, value)
    if not object then return end

    saveProperty(store, object, property)

    pcall(function()
        object[property] = value
    end)
end

local function restoreStore(store)
    for object, properties in pairs(store) do
        if object and object.Parent then
            for property, value in pairs(properties) do
                pcall(function()
                    object[property] = value
                end)
            end
        end
    end

    table.clear(store)
end

-- BEAM COLOR
local function getBeamSequence()
    if not BEAM_COLOR then
        return nil
    end

    return ColorSequence.new(BEAM_COLOR)
end

local function applyBeam(object, store)
    if not (object:IsA("Beam") or object:IsA("Trail")) then
        return
    end

    local sequence = getBeamSequence()
    if not sequence then return end

    if applyingBeam[object] then return end
    applyingBeam[object] = true

    setSaved(store, object, "Color", sequence)

    applyingBeam[object] = nil
end

-- TEXTURE / GUN RECOLORING
local function applyObject(object, store)
    if not object then return end

    if TEXTURE_ID then
        if object:IsA("MeshPart") then
            setSaved(store, object, "TextureID", TEXTURE_ID)

        elseif object:IsA("SpecialMesh") then
            setSaved(store, object, "TextureId", TEXTURE_ID)
            setSaved(
                store,
                object,
                "VertexColor",
                Vector3.new(1, 1, 1)
            )

        elseif object:IsA("Decal") or object:IsA("Texture") then
            setSaved(store, object, "Texture", TEXTURE_ID)
            setSaved(store, object, "Color3", WHITE)
        end
    end

    if object:IsA("Beam") or object:IsA("Trail") then
        applyBeam(object, store)
    end
end

local function applyToRoot(root, store)
    if not root or not root.Parent then return end

    applyObject(root, store)

    for _, object in ipairs(root:GetDescendants()) do
        applyObject(object, store)
    end
end

-- DISPLAY BEAM DUPLICATION
-- Keep one managed duplicate per original beam.
local function removeDisplayBeamClones()
    for original, clone in pairs(displayBeamClones) do
        if clone then
            pcall(function()
                clone:Destroy()
            end)
        end

        displayBeamClones[original] = nil
    end
end

local function setupDisplayBeam(original)
    if not original:IsA("Beam") then return end
    if displayBeamClones[original] then return end

    local ok, clone = pcall(function()
        return original:Clone()
    end)

    if not ok or not clone then return end

    clone.Name = "MMV_CustomBeam"
    clone.Parent = original.Parent

    -- Hide the original while the duplicate is active.
    setSaved(
        originalDisplayProperties,
        original,
        "Transparency",
        NumberSequence.new(1)
    )

    clone.Enabled = original.Enabled

    if BEAM_COLOR then
        clone.Color = ColorSequence.new(BEAM_COLOR)
    end

    displayBeamClones[original] = clone
end

local function applyToDisplay()
    local display = getMyDisplay()
    if not display then return end

    applyToRoot(display, originalDisplayProperties)

    for _, object in ipairs(display:GetDescendants()) do
        if object:IsA("Beam") then
            setupDisplayBeam(object)
        end
    end
end

-- GUN BEAM WATCHER
local function watchGunBeam(tool, object)
    if not (object:IsA("Beam") or object:IsA("Trail")) then
        return
    end

    if beamWatchers[object] then return end

    beamWatchers[object] =
        object:GetPropertyChangedSignal("Color"):Connect(function()

            if applyingBeam[object] then return end
            if equippedGun ~= tool then return end
            if CURRENT_STYLE == "Normal" then return end

            task.defer(function()
                if not object.Parent then return end
                if equippedGun ~= tool then return end
                if CURRENT_STYLE == "Normal" then return end

                applyBeam(object, originalGunProperties)
            end)
        end)
end

local function clearGunWatchers(tool)
    for object, connection in pairs(beamWatchers) do
        if object and tool and object:IsDescendantOf(tool) then
            if connection then
                connection:Disconnect()
            end

            beamWatchers[object] = nil
            applyingBeam[object] = nil
        end
    end
end

-- GUN APPLICATION
local function applyToGun(tool)
    if not tool or not tool:IsA("Tool") then return end
    if tool.Name ~= GUN_TOOL_NAME then return end

    equippedGun = tool

    for _, object in ipairs(tool:GetDescendants()) do
        watchGunBeam(tool, object)
        applyObject(object, originalGunProperties)
    end

    applyObject(tool, originalGunProperties)

    task.defer(function()
        if equippedGun ~= tool then return end
        if not tool.Parent then return end
        if CURRENT_STYLE == "Normal" then return end

        for _, object in ipairs(tool:GetDescendants()) do
            watchGunBeam(tool, object)
            applyObject(object, originalGunProperties)
        end
    end)
end

local function restoreGun(tool)
    if tool and equippedGun ~= tool then return end

    equippedGun = nil
    clearGunWatchers(tool)
    restoreStore(originalGunProperties)
end

-- STYLE SELECTION
local function selectStyle(styleName)
    local selected

    for _, style in ipairs(Styles) do
        if style.Name == styleName then
            selected = style
            break
        end
    end

    if not selected then return end

    local gunToReapply = equippedGun

    -- Restore the previous appearance first.
    restoreStore(originalDisplayProperties)
    removeDisplayBeamClones()

    if equippedGun then
        restoreGun(equippedGun)
    end

    CURRENT_STYLE = selected.Name
    TEXTURE_ID = selected.Texture
    BEAM_COLOR = selected.Beam

    status.Text = "Selected: " .. CURRENT_STYLE

    if gunToReapply and gunToReapply.Parent then
        if gunToReapply.Parent == player.Character then
            applyToGun(gunToReapply)
        end
    end

    applyToDisplay()
end

local function selectNormal()
    local gun = equippedGun

    restoreStore(originalDisplayProperties)
    removeDisplayBeamClones()

    if equippedGun then
        restoreGun(equippedGun)
    end

    CURRENT_STYLE = "Normal"
    TEXTURE_ID = nil
    BEAM_COLOR = nil

    status.Text = "Selected: Normal"

    if gun and gun.Parent == player.Character then
        equippedGun = gun
    end
end

-- REMOVE OLD GUI
local oldGui = PlayerGui:FindFirstChild("MatrixVoidPanel")
if oldGui then
    oldGui:Destroy()
end

-- GUI
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "MatrixVoidPanel"
screenGui.ResetOnSpawn = false
screenGui.IgnoreGuiInset = true
screenGui.DisplayOrder = 999
screenGui.Parent = PlayerGui

local mainFrame = Instance.new("Frame")
mainFrame.Size = UDim2.new(0, 265, 0, 340)
mainFrame.Position = UDim2.new(0.5, -132, 0.4, -170)
mainFrame.BackgroundColor3 = BLACK
mainFrame.BorderSizePixel = 0
mainFrame.Active = true
mainFrame.Parent = screenGui

Instance.new("UICorner", mainFrame).CornerRadius =
    UDim.new(0, 16)

local frameStroke = Instance.new("UIStroke", mainFrame)
frameStroke.Color = PURPLE
frameStroke.Thickness = 2

-- TITLE BAR
local titleBar = Instance.new("Frame")
titleBar.Size = UDim2.new(1, 0, 0, 38)
titleBar.BackgroundColor3 = PANEL
titleBar.BorderSizePixel = 0
titleBar.Active = true
titleBar.Parent = mainFrame

Instance.new("UICorner", titleBar).CornerRadius =
    UDim.new(0, 16)

local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, -45, 1, 0)
title.Position = UDim2.new(0, 12, 0, 0)
title.BackgroundTransparency = 1
title.Text = "MMV RECOLOR"
title.TextColor3 = LIGHT_PURPLE
title.TextSize = 14
title.Font = Enum.Font.GothamBold
title.TextXAlignment = Enum.TextXAlignment.Left
title.Parent = titleBar

local minimize = Instance.new("TextButton")
minimize.Size = UDim2.new(0, 25, 0, 25)
minimize.Position = UDim2.new(1, -32, 0, 6)
minimize.BackgroundColor3 = PURPLE
minimize.Text = "-"
minimize.TextColor3 = WHITE
minimize.TextSize = 18
minimize.Font = Enum.Font.GothamBold
minimize.BorderSizePixel = 0
minimize.Parent = titleBar

Instance.new("UICorner", minimize).CornerRadius =
    UDim.new(1, 0)

-- STATUS
status = Instance.new("TextLabel")
status.Size = UDim2.new(1, -24, 0, 25)
status.Position = UDim2.new(0, 12, 0, 45)
status.BackgroundTransparency = 1
status.Text = "Selected: Normal"
status.TextColor3 = LIGHT_PURPLE
status.TextSize = 11
status.Font = Enum.Font.Gotham
status.TextXAlignment = Enum.TextXAlignment.Left
status.Parent = mainFrame

-- NORMAL BUTTON
local normalButton = Instance.new("TextButton")
normalButton.Size = UDim2.new(1, -24, 0, 32)
normalButton.Position = UDim2.new(0, 12, 0, 73)
normalButton.BackgroundColor3 = PANEL
normalButton.Text = "NORMAL / RESET"
normalButton.TextColor3 = WHITE
normalButton.TextSize = 12
normalButton.Font = Enum.Font.GothamBold
normalButton.BorderSizePixel = 0
normalButton.Parent = mainFrame

Instance.new("UICorner", normalButton).CornerRadius =
    UDim.new(0, 10)

local normalStroke = Instance.new("UIStroke", normalButton)
normalStroke.Color = PURPLE
normalStroke.Thickness = 1

normalButton.MouseButton1Click:Connect(selectNormal)

-- SCROLLING STYLE LIST
local scroll = Instance.new("ScrollingFrame")
scroll.Size = UDim2.new(1, -24, 0, 195)
scroll.Position = UDim2.new(0, 12, 0, 115)
scroll.BackgroundTransparency = 1
scroll.BorderSizePixel = 0
scroll.ScrollBarThickness = 4
scroll.ScrollBarImageColor3 = PURPLE
scroll.CanvasSize = UDim2.new(0, 0, 0, 0)
scroll.Parent = mainFrame

local layout = Instance.new("UIListLayout")
layout.Padding = UDim.new(0, 7)
layout.SortOrder = Enum.SortOrder.LayoutOrder
layout.Parent = scroll

layout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
    scroll.CanvasSize = UDim2.new(
        0, 0, 0, layout.AbsoluteContentSize.Y + 8
    )
end)

local function createStyleButton(style)
    local button = Instance.new("TextButton")
    button.Size = UDim2.new(1, -5, 0, 32)
    button.BackgroundColor3 = PANEL
    button.Text = string.upper(style.Name)
    button.TextColor3 = WHITE
    button.TextSize = 12
    button.Font = Enum.Font.GothamBold
    button.BorderSizePixel = 0
    button.Parent = scroll

    Instance.new("UICorner", button).CornerRadius =
        UDim.new(0, 10)

    local stroke = Instance.new("UIStroke", button)
    stroke.Color = PURPLE
    stroke.Thickness = 1

    button.MouseButton1Click:Connect(function()
        selectStyle(style.Name)
    end)
end

for _, style in ipairs(Styles) do
    createStyleButton(style)
end

local footer = Instance.new("TextLabel")
footer.Size = UDim2.new(1, -20, 0, 20)
footer.Position = UDim2.new(0, 10, 1, -25)
footer.BackgroundTransparency = 1
footer.Text = "SIX CUSTOM TEXTURES • BLACK / PURPLE"
footer.TextColor3 = LIGHT_PURPLE
footer.TextSize = 9
footer.Font = Enum.Font.GothamBold
footer.Parent = mainFrame

-- MINIMIZE BALL
local ball = Instance.new("TextButton")
ball.Name = "MinimizeBall"
ball.Size = UDim2.new(0, 52, 0, 52)
ball.Position = mainFrame.Position
ball.BackgroundColor3 = BLACK
ball.Text = "MMV"
ball.TextColor3 = LIGHT_PURPLE
ball.TextSize = 13
ball.Font = Enum.Font.GothamBold
ball.Visible = false
ball.Active = true
ball.BorderSizePixel = 0
ball.Parent = screenGui

Instance.new("UICorner", ball).CornerRadius =
    UDim.new(1, 0)

local ballStroke = Instance.new("UIStroke", ball)
ballStroke.Color = PURPLE
ballStroke.Thickness = 2

-- DRAG
local function enableDrag(target, moveTarget)
    local dragging = false
    local dragStart
    local startPosition

    target.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then

            dragging = true
            dragStart = input.Position
            startPosition = moveTarget.Position

            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then
                    dragging = false
                end
            end)
        end
    end)

    UserInputService.InputChanged:Connect(function(input)
        if not dragging then return end

        if input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch then

            local delta = input.Position - dragStart

            moveTarget.Position = UDim2.new(
                startPosition.X.Scale,
                startPosition.X.Offset + delta.X,
                startPosition.Y.Scale,
                startPosition.Y.Offset + delta.Y
            )
        end
    end)
end

enableDrag(titleBar, mainFrame)
enableDrag(ball, ball)

minimize.MouseButton1Click:Connect(function()
    ball.Position = UDim2.new(
        mainFrame.Position.X.Scale,
        mainFrame.Position.X.Offset + 105,
        mainFrame.Position.Y.Scale,
        mainFrame.Position.Y.Offset + 5
    )

    mainFrame.Visible = false
    ball.Visible = true
end)

ball.MouseButton1Click:Connect(function()
    mainFrame.Position = UDim2.new(
        ball.Position.X.Scale,
        ball.Position.X.Offset - 105,
        ball.Position.Y.Scale,
        ball.Position.Y.Offset
    )

    ball.Visible = false
    mainFrame.Visible = true
end)

-- TOOL CONNECTIONS
local function setupTool(tool)
    if not tool:IsA("Tool") then return end
    if tool.Name ~= GUN_TOOL_NAME then return end
    if connectedTools[tool] then return end

    connectedTools[tool] = true

    tool.Equipped:Connect(function()
        equippedGun = tool

        if CURRENT_STYLE ~= "Normal" then
            applyToGun(tool)
        end
    end)

    tool.Unequipped:Connect(function()
        if equippedGun == tool then
            restoreGun(tool)
        end
    end)

    tool.DescendantAdded:Connect(function(object)
        if equippedGun ~= tool then return end
        if CURRENT_STYLE == "Normal" then return end

        task.defer(function()
            if not object.Parent then return end
            if equippedGun ~= tool then return end
            if CURRENT_STYLE == "Normal" then return end

            watchGunBeam(tool, object)
            applyObject(object, originalGunProperties)
        end)
    end)

    tool.Destroying:Connect(function()
        if equippedGun == tool then
            restoreGun(tool)
        end

        clearGunWatchers(tool)
        connectedTools[tool] = nil
    end)
end

local function setupContainer(container)
    for _, object in ipairs(container:GetChildren()) do
        setupTool(object)
    end

    container.ChildAdded:Connect(function(object)
        setupTool(object)
    end)
end

local backpack = player:WaitForChild("Backpack")
setupContainer(backpack)

if player.Character then
    setupContainer(player.Character)
end

player.CharacterAdded:Connect(function(character)
    if equippedGun then
        restoreGun(equippedGun)
    end

    setupContainer(character)

    task.defer(function()
        if CURRENT_STYLE ~= "Normal" then
            applyToDisplay()
        end
    end)
end)

-- DISPLAY WATCHER
workspace.DescendantAdded:Connect(function(object)
    if object.Name ~= "GunDisplay" then return end

    task.defer(function()
        if CURRENT_STYLE ~= "Normal" then
            applyToDisplay()
        end
    end)
end)

-- INITIAL DISPLAY APPLICATION
task.defer(function()
    if CURRENT_STYLE ~= "Normal" then
        applyToDisplay()
    end
end)

print("[MMV] Six-style recolor loaded successfully.")
