# The Entity System
Entities are objects that live on top of the tile map. Entities also have functionality unlike the static tiles that are part of the tilemap. In order to interface with the engine's Entity system, a user must use the Entity Lua user type. 

First lets look at how to write a new type of entity:
```lua
--[[ first we will setup a metatable for our new entity
     this metatable will define some of the common functions
     that every entity should have like the update function ]]
local PlayerMetatable = {
	update = function(self)
		--TRACE("Update called for '" .. self.cpp_entity:get_name() .. "'")
		--INFO('Player update called')
	end,
	entity_type = 'Player'
}

-- for object orientedness
PlayerMetatable.__index = PlayerMetatable

-- to make a new player 
local PlayerConstructor = {
	new = function(name, x, y)
		DEBUG('Created Player, Name: ' .. name .. ' X: ' .. x .. ' Y: ' .. y)
		
		-- create new player
		local player_en = setmetatable({}, PlayerMetatable)

		-- Add C++ entity reference
		player_en.cpp_entity = GameManager.get_tile_map():new_entity(name, x, y, 1, 1)
		player_en.cpp_entity:set_texture_sheet(0)

		-- return it
		return player_en
	end
}

-- load constructor into global table
EntityCreator.Player = PlayerConstructor
```