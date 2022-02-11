# Skill Listeners  

LeaderLib provides an easy way to listen for skills being used.

```lua
---@alias LeaderLibSkillListenerCallback fun(skill:string, char:string, state:SKILL_STATE, data:SkillEventData|HitData|ProjectileHitData)

---Registers a function to call when a specific skill's events fire.
---@param skill string|string[]
---@param callback LeaderLibSkillListenerCallback
---@see SkillEventData#ForEach
---@see HitData#Success
---@see ProjectileHitData#Projectile
function RegisterSkillListener(skill, callback)
```

## Skill State

Each time a skill enters a "state", it will call the function registered to the skill. The various skill states are:

| State | Description | SkillData Type |
| ----------- | ----------- | ----------- |
| SKILL_STATE.PREPARE | When the skill is preparing. | nil |
| SKILL_STATE.USED | After CharacterUsedSkill, but before SkillCast. Has all the targeted objects, if any. | [SkillEventData](https://github.com/LaughingLeader-DOS2-Mods/LeaderLib/blob/7e224afdd8a900373f61cce727b89411bab4c905/Mods/LeaderLib_543d653f-446c-43d8-8916-54670ce24dd9/Story/RawFiles/Lua/Server/Classes/SkillData/SkillEventData.lua) |
| SKILL_STATE.CAST | When the skill has been cast, after SkillCast. Has all the targeted objects, if any. | [SkillEventData](https://github.com/LaughingLeader-DOS2-Mods/LeaderLib/blob/7e224afdd8a900373f61cce727b89411bab4c905/Mods/LeaderLib_543d653f-446c-43d8-8916-54670ce24dd9/Story/RawFiles/Lua/Server/Classes/SkillData/SkillEventData.lua) |
| SKILL_STATE.HIT | When the skill hit an object during NRD_OnHit. | [HitData](https://github.com/LaughingLeader-DOS2-Mods/LeaderLib/blob/7e224afdd8a900373f61cce727b89411bab4c905/Mods/LeaderLib_543d653f-446c-43d8-8916-54670ce24dd9/Story/RawFiles/Lua/Server/Classes/SkillData/HitData.lua) |
| SKILL_STATE.PROJECTILEHIT | When a projectile skill has hit something, such as the ground or a target. This fires during the extender's 'ProjectileHit' event. | [ProjectileHitData](https://github.com/LaughingLeader-DOS2-Mods/LeaderLib/blob/7e224afdd8a900373f61cce727b89411bab4c905/Mods/LeaderLib_543d653f-446c-43d8-8916-54670ce24dd9/Story/RawFiles/Lua/Server/Classes/SkillData/ProjectileHitData.lua) |

Thanks to states, one function can be used for every step of a skill.

## Example Usage  

```lua
RegisterSkillListener("Projectile_LLWEAPONEX_Rifle_AimedShot", function(skill, char, state, data)
	if state == SKILL_STATE.PREPARE then
		ApplyStatus(char, "LLWEAPONEX_FIREARM_AIMEDSHOT_ACCURACY", -1.0, 0, char)
	elseif state == SKILL_STATE.USED then
		data:ForEach(function(target)
			if HasActiveStatus(target, "MARKED") == 1 and HasActiveStatus(char, "LLWEAPONEX_FIREARM_AIMEDSHOT_CRITICAL") == 0 then
				ApplyStatus(char, "LLWEAPONEX_FIREARM_AIMEDSHOT_CRITICAL", 12.0, 1, char)
			end
		end)
	elseif state == SKILL_STATE.CAST then
		Osi.LeaderLib_Timers_StartObjectTimer(char, 1500, "Timers_LLWEAPONEX_Rifle_AimedShot_ClearBonuses", "LLWEAPONEX_Rifle_AimedShot_ClearBonuses")
	elseif state == SKILL_STATE.HIT then
		Osi.LeaderLib_Timers_CancelObjectObjectTimer(char, "Timers_LLWEAPONEX_Rifle_AimedShot_ClearBonuses")
		SetStoryEvent(char, "LLWEAPONEX_Rifle_AimedShot_ClearBonuses")
	end
end)
```