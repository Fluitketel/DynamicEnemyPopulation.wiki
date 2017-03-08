**Dynamic Enemy Population** or **DEP** is a script for Arma 3 which populates the entire map with enemies. A built in caching system is used to only spawn enemies when players are close.

## What's included?
* garrisoned buildings
* patrolling squads
* patrolling vehicles and aircraft
* roadblocks
* anti-air camps
* anti-tank camps
* mortar camps
* IED's
* mines (AT & APERS)

## Installation
1. Copy the DEP folder to your mission root folder
2. Put the following code in your mission's init.sqf:
`[] execVM "DEP\init.sqf";`
3. Modify the `DEP/settings.sqf` file to set custom units and vehicles, custom enemy amounts and more!
4. [More information](https://github.com/Fluitketel/DynamicEnemyPopulation/wiki/DEP-Settings) about possible settings.

## Updating
1. Create a copy of the current `DEP/_settings.sqf` file outside your mission folder.
2. Delete the entire DEP folder from your mission.
3. Copy the new DEP folder into your mission folder.
4. Copy and replace the `DEP/_settings.sqf` file with your backup. 
