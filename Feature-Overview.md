This page gives an overview and a short description of the features of IL2DCE. 

IL2DCE is developed using [Agile](https://en.wikipedia.org/wiki/Agile_software_development) principles. This means there is an ongoing development of the features beginning with a first basic implementation. The features are then improved over time until all requirements are fullfilled. The development of features in brackets has not started yet.

# Game modes
## Singleplayer
### Pilot Career
Player can create multiple pilots careers. Every pilot has a name, nation and rank. Pilot gains experience points and is eventually promoted in rank. For a new pilot one of the available campaigns is started and the squadron needs to be selected. After one campaign is finished the pilot can start new campaign.

### (Squadron Management)
With increasing rank the player can determine certain mission parameters:
* loadout
* altitude
* waypoints
* select targets
* select pilots

## (Quick Mission)
Use the same mission generate as Singleplayer Campaign. The user can choose the parameters for the generated mission. Different special mission templates are provided that allow different engagements.
 
## (Cooperative Multiplayer)
Similar to Singleplayer Campaign, however multiple player squadrons can be used and missions can be started and reported manually.

# Generator
## Mission Template Generator
For every time interval (e.g. every day) of the campaign a mission template is generated. The mission template contains the definition of the current situation of the campaign:
* frontline
* amount and locations of supplies (either on route or within depots)
* type, strength, skill and location of air 
* type and strength of ground units

The generated mission template is generated based on the previous mission template under consideration of the results of the played mission (e.g. destroyed or damaged units). 

There are different progress schemas for the mission template generation: 
* Random: Progress is not tracked and the mission template is randomly generated using configuration parameters (e.g. rate of supplies). Actual events have no influence on the campaign.
* (Persistant player squadron: Only the progress of the player squadron is tracked and considered. Overall campaign progress is not influenced by the actual events.)
* (Persistant world: Progress of all units is tracked and considered. Campaign progress is completely defined by the actual events.)

## Mission Generator
Based on the situation described in the mission template a mission file that contains a limited amount of air and ground operations is generated. This approach allows to simulate a much larger scale of the campaign as only much smaller number of units is included within the played mission.

Different mission types are available for air units:
* Cover, Intercept, Esort
* Attack ship, train, vehicle, armor
* Attack depot, radar, stationary aircraft, artillery

A configuration file (AircraftInfo.ini) defines available mission types for every aicraft and the parameters (e.g. loadout and altitude for attack on ship). There is a global file that contains a generic configuration, but every campaign can provide a own configuration to overwrite the parameters (e.g. to disable certain loadouts or mission types that would be unhistorical to the context of the campaign). 

# Campaigns
Historical campaigns:
* (Dunkirk)
* Kanalkampf
* (Adlertag)
* 

The user has the ability to create own campaigns, see [Campaign Creation Instruction](https://github.com/il2dce/il2dce/wiki/Campaign-Creation-Instructions) for details.

# Installer
An installer and uninstaller is available, see [Install Instructions](https://github.com/il2dce/il2dce/wiki/Install-Instructions) for details.


