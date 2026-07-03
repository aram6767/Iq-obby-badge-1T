local BadgeService = game:GetService("BadgeService")
local Players = game:GetService("Players")

local BADGE_ID = 1168045486706270

local function awardBadge(player)
	local success, errorMessage = pcall(function()
		BadgeService:AwardBadge(player.UserId, BADGE_ID)
	end)

	if success then
		warn("[Бейдж выдан] Игрок " .. player.Name .. " получил бейдж ID: " .. BADGE_ID)
	else
		warn("[Ошибка] Не удалось выдать бейдж игроку " .. player.Name .. ": " .. tostring(errorMessage))
	end
end

for _, player in ipairs(Players:GetPlayers()) do
	awardBadge(player)
end

Players.PlayerAdded:Connect(awardBadge)
