-- Blox Fruits — PvP Practice HUD
-- Purely informational: tracks ability cooldowns from YOUR key presses.
-- Does not read, write, or inject into game state.

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- ============================================================
-- CONFIG — edit these to match your loadout
-- ============================================================
local CONFIG = {
    -- Ability slots: key -> {label, cooldown in seconds}
    -- Adjust cooldowns to your fruit/sword/race. These are defaults.
    abilities = {
        { key = Enum.KeyCode.Z, label = "Z", cooldown = 6  },
        { key = Enum.KeyCode.X, label = "X", cooldown = 8  },
        { key = Enum.KeyCode.C, label = "C", cooldown = 10 },
        { key = Enum.KeyCode.V, label = "V", cooldown = 15 },
        { key = Enum.KeyCode.F, label = "F", cooldown = 12 },
        { key = Enum.KeyCode.G, label = "G", cooldown = 20 },
    },

    -- Toggleable states (no fixed cooldown; tracks active time)
    states = {
        { key = Enum.KeyCode.K, label = "Ken (Obs Haki)" },
        { key = Enum.KeyCode.J, label = "Buso (Aura)"   },
    },

    comboKey    = Enum.KeyCode.Q,  -- tap to increment combo
    comboWindow = 3.0,             -- seconds before combo resets
    toggleKey   = Enum.KeyCode.RightControl,
}
-- ============================================================

-- GUI root
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "PvPPracticeHUD"
screenGui.ResetOnSpawn = false
screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
screenGui.Parent = playerGui

local mainFrame = Instance.new("Frame")
mainFrame.Name = "MainFrame"
mainFrame.Size = UDim2.new(0, 280, 0, 60)
mainFrame.Position = UDim2.new(0, 20, 0, 100)
mainFrame.BackgroundColor3 = Color3.fromRGB(18, 18, 22)
mainFrame.BackgroundTransparency = 0.08
mainFrame.BorderSizePixel = 0
mainFrame.Active = true
mainFrame.Parent = screenGui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 8)
corner.Parent = mainFrame

local stroke = Instance.new("UIStroke")
stroke.Color = Color3.fromRGB(60, 60, 70)
stroke.Thickness = 1
stroke.Parent = mainFrame

-- Title bar
local titleBar = Instance.new("Frame")
titleBar.Name = "TitleBar"
titleBar.Size = UDim2.new(1, 0, 0, 36)
titleBar.BackgroundColor3 = Color3.fromRGB(28, 28, 34)
titleBar.BorderSizePixel = 0
titleBar.Parent = mainFrame

local titleCorner = Instance.new("UICorner")
titleCorner.CornerRadius = UDim.new(0, 8)
titleCorner.Parent = titleBar

local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1, -90, 1, 0)
titleLabel.Position = UDim2.new(0, 12, 0, 0)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "PvP Practice HUD"
titleLabel.TextColor3 = Color3.fromRGB(220, 220, 230)
titleLabel.TextXAlignment = Enum.TextXAlignment.Left
titleLabel.Font = Enum.Font.GothamBold
titleLabel.TextSize = 14
titleLabel.Parent = titleBar

local sessionLabel = Instance.new("TextLabel")
sessionLabel.Size = UDim2.new(0, 80, 1, 0)
sessionLabel.Position = UDim2.new(1, -86, 0, 0)
sessionLabel.BackgroundTransparency = 1
sessionLabel.Text = "0:00"
sessionLabel.TextColor3 = Color3.fromRGB(140, 140, 150)
sessionLabel.TextXAlignment = Enum.TextXAlignment.Right
sessionLabel.Font = Enum.Font.Gotham
sessionLabel.TextSize = 12
sessionLabel.Parent = titleBar

-- Content container
local content = Instance.new("Frame")
content.Name = "Content"
content.Size = UDim2.new(1, 0, 0, 0)
content.Position = UDim2.new(0, 0, 0, 36)
content.BackgroundTransparency = 1
content.Parent = mainFrame

local contentLayout = Instance.new("UIListLayout")
contentLayout.Padding = UDim.new(0, 4)
contentLayout.SortOrder = Enum.SortOrder.LayoutOrder
contentLayout.Parent = content

local contentPad = Instance.new("UIPadding")
contentPad.PaddingTop = UDim.new(0, 6)
contentPad.PaddingBottom = UDim.new(0, 8)
contentPad.PaddingLeft = UDim.new(0, 10)
contentPad.PaddingRight = UDim.new(0, 10)
contentPad.Parent = content

-- Row factory
local function makeRow(parent, labelText, order)
    local row = Instance.new("Frame")
    row.Name = "Row_" .. labelText
    row.Size = UDim2.new(1, 0, 0, 26)
    row.BackgroundColor3 = Color3.fromRGB(26, 26, 32)
    row.BorderSizePixel = 0
    row.LayoutOrder = order

    local rc = Instance.new("UICorner")
    rc.CornerRadius = UDim.new(0, 4)
    rc.Parent = row

    local nameLabel = Instance.new("TextLabel")
    nameLabel.Size = UDim2.new(1, -74, 1, 0)
    nameLabel.Position = UDim2.new(0, 8, 0, 0)
    nameLabel.BackgroundTransparency = 1
    nameLabel.Text = labelText
    nameLabel.TextColor3 = Color3.fromRGB(200, 200, 210)
    nameLabel.TextXAlignment = Enum.TextXAlignment.Left
    nameLabel.Font = Enum.Font.Gotham
    nameLabel.TextSize = 13
    nameLabel.Parent = row

    local valueLabel = Instance.new("TextLabel")
    valueLabel.Size = UDim2.new(0, 62, 1, 0)
    valueLabel.Position = UDim2.new(1, -66, 0, 0)
    valueLabel.BackgroundTransparency = 1
    valueLabel.Text = "--"
    valueLabel.TextColor3 = Color3.fromRGB(120, 120, 130)
    valueLabel.TextXAlignment = Enum.TextXAlignment.Right
    valueLabel.Font = Enum.Font.GothamBold
    valueLabel.TextSize = 13
    valueLabel.Parent = row

    return row, valueLabel
end

local abilityRows = {}
local stateRows   = {}
local order = 1

-- Header: ABILITIES
local abilityHeader = Instance.new("TextLabel")
abilityHeader.Size = UDim2.new(1, 0, 0, 18)
abilityHeader.BackgroundTransparency = 1
abilityHeader.Text = "ABILITIES"
abilityHeader.TextColor3 = Color3.fromRGB(110, 110, 120)
abilityHeader.TextXAlignment = Enum.TextXAlignment.Left
abilityHeader.Font = Enum.Font.GothamBold
abilityHeader.TextSize = 10
abilityHeader.LayoutOrder = order
abilityHeader.Parent = content
order = order + 1

for _, ability in ipairs(CONFIG.abilities) do
    local row, valueLbl = makeRow(content, ability.label, order)
    order = order + 1
    abilityRows[ability.key] = {
        row = row,
        valueLabel = valueLbl,
        remaining = 0,
        cooldown = ability.cooldown,
        flashUntil = 0,
        pressedWhileCooling = 0,
    }
end

-- Header: STATES
local stateHeader = Instance.new("TextLabel")
stateHeader.Size = UDim2.new(1, 0, 0, 18)
stateHeader.BackgroundTransparency = 1
stateHeader.Text = "STATES"
stateHeader.TextColor3 = Color3.fromRGB(110, 110, 120)
stateHeader.TextXAlignment = Enum.TextXAlignment.Left
stateHeader.Font = Enum.Font.GothamBold
stateHeader.TextSize = 10
stateHeader.LayoutOrder = order
stateHeader.Parent = content
order = order + 1

for _, state in ipairs(CONFIG.states) do
    local row, valueLbl = makeRow(content, state.label, order)
    order = order + 1
    stateRows[state.key] = {
        row = row,
        valueLabel = valueLbl,
        active = false,
        startedAt = 0,
    }
end

-- Combo row
local _, comboValue = makeRow(content, "Combo (" .. CONFIG.comboKey.Name .. ")", order)
order = order + 1

local comboCount     = 0
local comboTimer     = 0
local comboFlashUntil = 0

-- Resize frame as content grows
local function refreshSize()
    local absY = contentLayout.AbsoluteContentSize.Y
    mainFrame.Size = UDim2.new(0, 280, 0, 36 + absY + 10)
end
contentLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(refreshSize)
task.defer(refreshSize)

-- Dragging
local dragging = false
local dragStart, startPos

titleBar.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.MouseButton1
        or input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
        dragStart = input.Position
        startPos = mainFrame.Position
        input.Changed:Connect(function()
            if input.UserInputState == Enum.UserInputState.End then
                dragging = false
            end
        end)
    end
end)

UserInputService.InputChanged:Connect(function(input)
    if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement
        or input.UserInputType == Enum.UserInputType.Touch) then
        local delta = input.Position - dragStart
        mainFrame.Position = UDim2.new(
            startPos.X.Scale, startPos.X.Offset + delta.X,
            startPos.Y.Scale, startPos.Y.Offset + delta.Y
        )
    end
end)

-- Input
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end

    local key = input.KeyCode

    if key == CONFIG.toggleKey then
        mainFrame.Visible = not mainFrame.Visible
        return
    end

    if abilityRows[key] then
        local entry = abilityRows[key]
        if entry.remaining <= 0 then
            entry.remaining = entry.cooldown
        else
            -- pressed while still on cooldown: brief red flash
            entry.pressedWhileCooling = os.clock() + 0.15
        end
        return
    end

    if stateRows[key] then
        local entry = stateRows[key]
        entry.active = not entry.active
        entry.startedAt = os.clock()
        return
    end

    if key == CONFIG.comboKey then
        if os.clock() - comboTimer > CONFIG.comboWindow then
            comboCount = 0
        end
        comboCount = comboCount + 1
        comboTimer = os.clock()
        comboFlashUntil = os.clock() + 0.15
        return
    end
end)

-- Update
local sessionStart = os.clock()

RunService.RenderStepped:Connect(function(dt)
    local now = os.clock()

    -- Session timer
    local elapsed = now - sessionStart
    sessionLabel.Text = string.format("%d:%02d",
        math.floor(elapsed / 60), math.floor(elapsed % 60))

    -- Abilities
    for _, entry in pairs(abilityRows) do
        if entry.remaining > 0 then
            entry.remaining = math.max(0, entry.remaining - dt)
            if entry.remaining == 0 then
                entry.flashUntil = now + 0.4
            end
        end

        if entry.pressedWhileCooling > now then
            entry.valueLabel.TextColor3 = Color3.fromRGB(255, 90, 90)
        elseif entry.remaining > 0 then
            entry.valueLabel.Text = string.format("%.1fs", entry.remaining)
            entry.valueLabel.TextColor3 = Color3.fromRGB(255, 180, 80)
        elseif entry.flashUntil > now then
            entry.valueLabel.Text = "READY"
            entry.valueLabel.TextColor3 = Color3.fromRGB(160, 255, 180)
        else
            entry.valueLabel.Text = "READY"
            entry.valueLabel.TextColor3 = Color3.fromRGB(120, 220, 140)
        end
    end

    -- States
    for _, entry in pairs(stateRows) do
        if entry.active then
            local t = now - entry.startedAt
            entry.valueLabel.Text = string.format("%d:%02d",
                math.floor(t / 60), math.floor(t % 60))
            entry.valueLabel.TextColor3 = Color3.fromRGB(120, 220, 140)
        else
            entry.valueLabel.Text = "OFF"
            entry.valueLabel.TextColor3 = Color3.fromRGB(110, 110, 120)
        end
    end

    -- Combo
    if now - comboTimer > CONFIG.comboWindow then
        comboCount = 0
    end
    if comboFlashUntil > now then
        comboValue.Text = "x" .. comboCount
        comboValue.TextColor3 = Color3.fromRGB(255, 255, 255)
    else
        comboValue.Text = comboCount > 0 and ("x" .. comboCount) or "0"
        comboValue.TextColor3 = comboCount > 0
            and Color3.fromRGB(220, 220, 230)
            or  Color3.fromRGB(110, 110, 120)
    end
end)
