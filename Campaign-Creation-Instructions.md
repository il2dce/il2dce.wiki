This page contains instructions on how to create or customize a campaign.

One requirement for the IL2DCE is that it shall be _effortless_ to great a new historical campaign. IL2DCE uses a "Convention over Configuration" approach that allows to reduce the amount of configuration files (text files) necessary to create the campaign. 

# Campaign Folder

`<CampaignFolder>/CampaignInfo.ini`  
`<CampaignFolder>/AircraftInfo.ini (Optional)`  
`<CampaignFolder>/<script>.cs`  
`<CampaignFolder>/<several templates>.mis`  

# CampaignInfo.ini

This is the only configuration file that is necessary. 

# AircraftInfo.ini (Optional)

Defines the mission types and the loadouts for each aircraft type. This file is optional as there is a global AircraftInfo.ini that defines the default configuration for every aircraft type. If the campaign requires a configuration for a certain aicraft type that differs from the default configuration this file allows to overwrite it.

# Templates

Template missions are used to define location based data of the campaign. For example:
* Location and type of air groups
* Location and type of ground groups
* Supply routes
* Target locations

These templates can be created within the Full Mission Builder and afterwards don't need any further modification. 

## Environment Template
Defines location of scenery and buildings.

## Static Template
Defines location of depots, supply routes, ...

Conventions:
* ...

## Initial Template Conventions
Defines the initial location of air and ground units.

Conventions:
* ...



