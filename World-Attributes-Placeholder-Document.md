# Description
This is the world attributes placeholder document for this plugin. Based on **BukkitAPI/Minecraft version 1.16.5**, some placeholders may not be effective. (This feature will continue to be expanded and optimized in the future)  
For the purpose and explanation of built-in placeholders, please refer to: [**Built in placeholder document**](https://github.com/TRCStudioDean/LiteCommandEditor/wiki/Built-in-Placeholder-Document)  
You can view the format and functional description of each placeholder here.  

# Placeholder List
- [**Placeholders for fixed usage**](https://github.com/TRCStudioDean/LiteCommandEditor/wiki/World-Attributes-Placeholder-Document#Placeholders-for-fixed-usage)
- [**Placeholders with special usage**](https://github.com/TRCStudioDean/LiteCommandEditor/wiki/World-Attributes-Placeholder-Document#Placeholders-with-special-usage)

## Placeholders for fixed usage
| Format | Result |
|:- |:- |
| {world:[Name]:name} | Target world's name |
| {world:[Name]:can_generate_structures} | Whether the target world can generate structures |
| {world:[Name]:allow_animals} | Whether the target world allow animals |
| {world:[Name]:allow_monsters} | Whether the target world allow monsters |
| {world:[Name]:ambient_spawn_limit} | Target world's ambient spawn limit |
| {world:[Name]:animal_spawn_limit} | Target world's animal spawn limit |
| {world:[Name]:clear_weather_duration} | Target world's clear weather duration |
| {world:[Name]:difficulty} | Target world's difficulty |
| {world:[Name]:environment} | Target world's environment |
| {world:[Name]:time} | Target world's time |
| {world:[Name]:full_time} | Target world's full time |
| {world:[Name]:keep_spawn_in_memory} | Whether the target world can keep spawn in memory |
| {world:[Name]:max_height} | Target world's max height |
| {world:[Name]:min_height} | Target world's min height |
| {world:[Name]:monster_spawn_limit} | Target world's monster spawn limit |
| {world:[Name]:pvp} | Whether the target world enabled PvP |
| {world:[Name]:sea_level} | Target world's sea level |
| {world:[Name]:seed} | Target world's seed |
| {world:[Name]:thunder_duration} | Target world's thunder duration |
| {world:[Name]:ticks_per_ambient_spawns} | Target world's ticks per ambient spawns |
| {world:[Name]:ticks_per_animal_spawns} | Target world's ticks per animal spawns |
| {world:[Name]:ticks_per_monster_spawns} | Target world's ticks per monster spawns |
| {world:[Name]:ticks_per_water_ambient_spawns} | Target world's ticks per water ambient spawns |
| {world:[Name]:ticks_per_water_spawns} | Target world's ticks per water spawns |
| {world:[Name]:uid} | Target world's UID |
| {world:[Name]:view_distance} | Target world's view distance limit |
| {world:[Name]:water_ambient_spawn_limit} | Target world's water ambient spawn limit |
| {world:[Name]:water_animal_spawn_limit} | Target world's water animal spawn limit |
| {world:[Name]:weather_duration} | Target world's weather duration |
| {world:[Name]:world_type} | Target world's type |
| {world:[Name]:has_storm} | Whether the target world has storm |
| {world:[Name]:auto_save} | Whether the target world can auto save data |
| {world:[Name]:clear_weather} | Whether the target world is clear weather |
| {world:[Name]:hard_core} | Whether the target world is hard core |
| {world:[Name]:thundering} | Whether the target world is thundering |

## Placeholders with special usage
| Format | Result |
|:- |:- |
| {world:[Name]:game_rule_value_[GameRule]} | The value of the specified GameRule |
| {world:[Name]:is_game_rule_[GameRule]} | Checks if string is a valid game rule |
| {world:[Name]:is_chunk_force_loaded_[X]_[Z]} | Whether the chunk at the specified chunk coordinates is force loaded |
| {world:[Name]:is_chunk_generated_[X]_[Z]} | Checks if the Chunk at the specified coordinates is generated |
| {world:[Name]:is_chunk_loaded_[X]_[Z]} | Checks if the Chunk at the specified coordinates is loaded |
| {world:[Name]:humidity_[X]_[Z]} | Gets the humidity for the given block coordinates (1.12.2 and below) |
| {world:[Name]:humidity_[X]\_[Y]\_[Z]} | Gets the humidity for the given block coordinates |
| {world:[Name]:temperature_[X]_[Z]} | Gets the temperature for the given block coordinates (1.12.2 and below) |
| {world:[Name]:temperature_[X]\_[Y]\_[Z]} | Gets the temperature for the given block coordinates |

**Chunk Details**:

  | Format | Result |
  |:- |:- |
  | {world:[Name]:chunk_at_[X]\_[Z]\_[Options] | Gets various parameters of a chunk at a certain location in the target world |
  
  | Option | Result |
  |:- |:- |
  | is_force_loaded | Whether the chunk is force loaded |
  | is_loaded | Whether the chunk is loaded |
  | is_slime_chunk | Whether the chunk is slime chunk |
  | contains_[Item] | Checks if the chunk contains a certain block |
  
  | Example | Result |
  |:- |:- |
  | {world:world:chunk_at_0_0_**is_slime_chunk**} | Check if the chunk at X=0 and Z=0 in the world "world" is **Slime Chunk** |
  | {world:world:chunk_at_0_0_**contains_GRASS_BLOCK**} | Check if there is a grass block in the chunk at X=0 and Z=0 in the world "world" |
  
**Block Details**:

  | Format | Result |
  |:- |:- |
  | {world:[Name]:block_at_[X]\_[Y]\_[Z]_[Options] | Gets the various parameters of a block at a certain location in the target world |
  
  | Option | Result |
  |:- |:- |
  | type | Block's type |
  | is_block_indirectly_powered | Checks if the block is being indirectly powered by Redstone |
  | is_block_powered | Checks if the block is being powered by Redstone |
  | is_empty | Checks if this block is empty |
  | is_liquid | Checks if this block is liquid |
  | is_passable | Checks if this block is passable |
  | power | Gets the redstone power being provided to this block |
  | humidity | Gets the humidity of the biome of this block |
  
  | Example | Result |
  |:- |:- |
  | {world:world:block_at_0_64_0_**type**} | Get the **type** of block in the world "world" located at X=0, Y=0, Z=0 |
  | {world:world:block_at_0_64_0_**is_empty**} | Check if the block at X=0, Y=0, and Z=0 in the world "world" are **empty** |
  
**Location Details**:

  | Example | Result |
  |:- |:- |
  | {world:[Name]:spawn_location_[Options] | Gets various parameters of the spawn location in the target world |
  
  | Option | Result |
  |:- |:- |
  | x | X-axis value |
  | y | Y-axis value |
  | z | Z-axis value |
  | block_x | X-axis block value |
  | block_y | Y-axis block value |
  | block_z | Z-axis block value |
  | pitch | Pitch value |
  | yaw | Yaw value |
  | world | World name |
  
  | Example | Result |
  |:- |:- |
  | {world:world:spawn_location_**x**} | Get the X-axis value of the spawn location in the world "world" |