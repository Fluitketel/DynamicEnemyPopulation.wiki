# Table of contents
- [General settings](#general-settings)
- [Performance settings](#performance-settings)
- [Location types](#location-types)
- [Class names](#class-names)
  * [Military forces](#military-forces)
  * [Guerilla forces](#guerilla-forces)
  * [Vehicles](#vehicles)
  * [Static weapons](#static-weapons)

# General settings
### dep_side
* Units spawned by DEP will be on this side
* Possible values: east, west, independent
* Default value: east

### dep_own_side
* Units spawned by DEP will be hostile to this side
* Possible values: east, west, independent
* Default value: west

### dep_despawn
* Time in minutes after which a location will despawn if no players are close to it
* possible values: integer greater than 0
* default value: 5

### dep_respawn_timeout
* Time in minutes after which a cleared location will respawn.
* possible values: integer
* default value: 0 (disabled)

### dep_debug
* Enables debug mode (shows enemy locations on the map)
* possible values: boolean (true or false)
* default value: false

### dep_logging
* Writes debug messages to the server log file
* possible values: boolean (true or false)
* default value: true

### dep_chat_logging
* Shows debug messages in the in-game chat window
* possible values: boolean (true or false)
* default value: false

### dep_safe_zone
* Define locations where you don’t want enemy locations, like your base.
* possible values: position or array of positions
* default value: []

### dep_safe_rad
* Safe zone radius in meters. Each safe zone defined in dep_safe_zone will have this radius.
* possible values: integer greater than 0
* default value: 800

### dep_act_bl
* Define blacklisted locations where you temporarily don’t want enemy locations to spawn. Can be changed while during the mission.
* possible values: array of positions
* default value: []

### dep_act_bl_force
* Force despawning of enemies in blacklisted locations
* possible values: boolean (true or false)
* default value: false

### dep_map_margin
* Distance in meters from the edges of the map where enemies can spawn.
* possible values: integer
* default value: 400

### dep_ieds
* Enemy locations can have IED’s
* possible values: boolean (true or false)
* default value: true

### dep_mines
* Enemy locations can have mines (AP and AT)
* possible values: boolean (true or false)
* default value: true

### dep_ied_chance
* Chance of objects and rubble being a real IED
* possible values: decimal number from 0 to 1
* default value: 0.7

### dep_cr_ied
* Restrict possibility to defuse and IED to Explosives Specialist class
* possible values: boolean (true or false)
* default value: false

### dep_veh_chance
* Chance of having a high number of patroling vehicles
* possible values: decimal number from 0 to 1
* default value: 0.3

### dep_unit_init
* Code to execute on every spawned enemy’s init
* possible values: string
* default value: ""

### dep_useheadless
* When true DEP is ran on the Headless Client instead of the server
* possible values: boolean (true or false)
* default value: false

### dep_headlessclient
* Specify the headless client if there is more than one
* possible values: Player or empty string
* default value: ""

### dep_allow_mortars
* Allows players to use enemy mortars
* possible values: boolean (true or false)
* default value: true

### dep_civilians
* Spawn civilians in urban environments and on roads
* possible values: boolean (true or false)
* default value: false

### dep_fail_civilians
* Number of civilian casualties before mission fail. Mission will never fail if set to 0.
* possible values: positive integer
* default value: 0

### dep_civ_fail_script
* Run this scrip when too many civilians have been killed.
* possible values: string
* default value: ""

### dep_zone_markers
* Set which markers show up on the map.
* possible values: [], ["all"],["patrol","forpat","antiair","roadblock","town","roadpop","military","bunker","ambush"]
* default value: []

# Performance settings
### dep_max_ai_loc
* Maximum amount of enemies per location
* possible values: integer greater than 0
* default value: 8

### dep_aim_player
* AI multiplier for on the fly modifying the maximum amount of enemies per location
* possible values: decimal number from 0 to 1
* default value: 0

### dep_max_ai_tot
* Maximum total amount of enemy that can be alive at once
* possible values: integer greater than 0
* default value: 200

### dep_act_dist
* Minimum distance in meters from player to activate a location
* possible values: integer greater than 0
* default value: 800

### dep_act_height
* Player must be below this height in meters to be able to activate a location
* possible values: integer greater than 0
* default value: 80

### dep_act_speed
* Player must be below this speed to activate location
* possible values: integer greater than 0
* default value: 160

# Location types
### dep_roadblocks
* Number of roadblocks
* possible values: integer
* default value: <map specific>

### dep_bunkers
* Number of bunkers
* possible values: integer
* default value: <map specific>

### dep_patrols
* Number of vehicle patrol areas
* possible values: integer
* default value: <map specific>

### dep_forest_patrols
* Number of forest patrols (works best on Tanoa)
* possible values: integer
* default value: <map specific>

### dep_air_patrols
* Number of patroling air vehicles
* possible values: integer
* default value: 1

### dep_aa_camps
* Number of AA camps
* possible values: integer
* default value: <map specific>

### dep_housepop
* Number of house population zones
* possible values: integer
* default value: <map specific>

### dep_ambushes
* Number of ambush zones
* possible values: integer
* default value: <map specific>

### dep_military
* Number of occupied military installations
* possible values: integer
* default value: <map specific>

### dep_town_occupation
* Percentage of towns that are occupied by the enemy
* possible values: decimal number from 0 to 1
* default value: 0.7

# Class names
## Military forces
### dep_u_soldier
Soldier "O_soldier_F"

### dep_u_gl
Grenadier "O_Soldier_GL_F"

### dep_u_ar
Automatic rifleman "O_Soldier_AR_F"

### dep_u_at
Anti tank "O_Soldier_LAT_F"

### dep_u_medic
Medic "O_medic_F"

### dep_u_aa
Anti air "O_Soldier_AA_F"

### dep_u_aaa
Assistant anti air "O_Soldier_AAA_F"

### dep_u_sl
Squad leader "O_Soldier_SL_F"

### dep_u_marksman
Marksman "O_soldier_M_F"

### dep_u_sniper
Sniper = "O_Sniper_F"

## Guerilla forces
### dep_u_g_soldier
Soldier "O_G_Soldier_F"

### dep_u_g_gl
Grenade launcher "O_G_Soldier_GL_F"

### dep_u_g_ar
Assault rifle "O_G_Soldier_AR_F"

### dep_u_g_at
Anti tank "O_G_Soldier_LAT_F"

### dep_u_g_medic
Medic "O_G_medic_F"

### dep_u_g_sl
Squad leader "O_G_Soldier_SL_F"

### dep_u_g_marksman
Marksman "O_G_Soldier_M_F"

## Vehicles
### dep_civ_veh
Array containing possible civilian vehicles.

### dep_ground_vehicles
Array containing possible enemy ground vehicles

### dep_air_vehicles
Array containing possible enemy air vehicles

## Static weapons
### dep_static_aa
Anti air launcher

### dep_static_at
Anti tank launcher

### dep_static_hmg
Heavy machine gun

### dep_static_hmg_tri
Heavy machine gun tripod

### dep_static_gmg
Grenade machine gun
