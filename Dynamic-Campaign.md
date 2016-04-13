# Supply lines

## Fuel
* Refinery (off map) > Ship > Port > Column > Depot > Column > Airfield

* _Later: Refinery (off map) > Train > Station > Column > Depot > Column > Airfield_

* _Later: Refinery (on map) > Column > Depot > Column > Airfield_

AI tries to have an equal amount of fuel in every depot of the map. The depot that is closest to an airfields is responsible to supply it with fuel. Depot and airfield can store only a limited amount of fuel. If all depots are full no more fuel is produced. Each air operation reduces the amount of fuel of the airfield.

The supply line can be interrupted by air attacks at every stage for at least 1 day (ship, port, column, depot, column, airfield).

(The number of refineries is equal to the amount of air groups. This allows every air group to fly one operation per day as long as the supply line is not interrupted.)

### Day x+0: Ship
The Waterways.mis contains a number of ports. Each refinery fills a convoy of ships that brings fuel to the port that is closest to the depot with the least amount of fuel. If there are several candidates one is randomly selected.

Waterways.mis contains a number of routes accross the map. Each route contains several waypoints and it gets close to every port on the map. The tanker ship convoy spawns in the mission template at a random waypoint on one of the routes and follows the route to the waypoint closest to the destination port. 

### Day x+1: Port
The ship convoy with the fuel has arrieved at the port and the fuel is stored in a small temporary depot. For each fuel delivery a fuel depot building is represented in the mission template. The Waterways.mis contains a fuel depot building close to each port that marks the location for the depot area.

### Day x+2: Column to depot
For each depot building in the mission template the port spawns a column that brings the fuel to the closest depot with the least amount of fuel.

### Day x+3: Depot
The fuel of each column that arrives in the depot is represented as a fuel depot building in the mission template. The Depots.mis contains several fuel depot buildings to mark the location for these depots. 

### Day x+4: Column to airfield
If one of the airfields close to the depot doesn't have full fuel storages a ocolumn is spawned in the mission template to bring the fuel to airfield. 

### Day x+5: Airfield
The Airfield.mis contains a fuel depot building to mark the location of the depot area of the airfield. Each fuel column that arrives at the airfield is represented as a fuel depot building at that location.

# Sattelite airfiels
The Airfiels.mis contains waypoints from the sector airfield to the assigned sattelite airfields.
...