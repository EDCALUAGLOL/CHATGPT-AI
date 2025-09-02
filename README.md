-- Example: Universal Keyless AI for educational purposes
-- Works in any Roblox game via loadstring

-- Services
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

-- Create RemoteEvent if missing
local ChatEvent = ReplicatedStorage:FindFirstChild("AIChatEvent")
if not ChatEvent then
    ChatEvent = Instance.new("RemoteEvent")
    ChatEvent.Name = "AIChatEvent"
    ChatEvent.Parent = ReplicatedStorage
end

-- AI response table
local AIResponses = {
    hello = "Hello there! Welcome to the game!",
    hi = "Hi! How's it going?",
    ["how are you"] = "I'm an AI bot in Roblox! Feeling good!",
    bye = "Goodbye! See you soon!",
    ["default"] = "I don't know how to respond to that yet."
}

-- Function to handle chat
local function onChat(player, message)
    local lowerMsg = message:lower()
    local response = AIResponses[lowerMsg] or AIResponses["default"]
    ChatEvent:FireClient(player, response)
end

-- Connect existing players
for _, player in pairs(Players:GetPlayers()) do
    player.Chatted:Connect(function(msg)
        onChat(player, msg)
    end)
end

-- Connect future players
Players.PlayerAdded:Connect(function(player)
    player.Chatted:Connect(function(msg)
        onChat(player, msg)
    end)
end)

-- Client-side: Show response in chat
ChatEvent.OnClientEvent:Connect(function(response)
    game.StarterGui:SetCore("ChatMakeSystemMessage", {
        Text = "[AI]: " .. response,
        Color = Color3.fromRGB(0, 255, 0),
        Font = Enum.Font.SourceSansBold,
        FontSize = Enum.FontSize.Size18
    })
end)
