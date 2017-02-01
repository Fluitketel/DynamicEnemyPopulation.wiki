# Dynamic Enemy Population
Dynamic Enemy Population or DEP is a script for Arma 3 which populates the entire map with enemies. A built in caching system is used to only spawn enemies when players are close.
## DEP includes
* garrisoned buildings
* patrolling squads
* patrolling vehicles and aircraft
* roadblocks
* anti-air camps
* anti-tank camps
* IED's
* mines (AT & APERS)

## Installation
1. Copy the DEP folder to your mission root folder
2. Put the following code in your mission's init.sqf:
`[] execVM "DEP\init.sqf";`
3. Modify the DEP/settings.sqf file to set custom units and vehicles, custom enemy amounts and more!
4. [More information](https://fluitarma.wordpress.com/dep-settings/) about possible settings.
