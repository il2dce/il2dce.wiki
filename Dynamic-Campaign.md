Supply lines

Fuel:
* Refinery (off map) > Ship > Port > Column > Depot > Column > Airfield

* Refinery (off map) > Train > Station > Column > Depot > Column > Airfield

* _Refinery (on map) > Column > Depot > Column > Airfield_

AI tries to have an equal amount of fuel in every depot of the map. The depot that is closest to an airfields is responsible to supply it with fuel. Depot and airfield can store only a limited amount of fuel. If all depots are full no more fuel is produced. Each air operation reduces the amount of fuel of the airfield.

Day x+0: The refinery spawns a ship that brings fuel to the port that is closest to the depot with the least amount of fuel. If there are several candidates one is randomly selected.

Day x+1: On the next day the fuel has arrieved at the port. It is stored there in a small temporary depot.

Day x+2: The port spawns a column that brings the fuel to the closest depot with the least amount of fuel.

Day x+3: The fuel arrived in the depot and is stored there until it is needed.

Day x+4: If one of the airfields close to the depot doesn't have full fuel storages the depot spawns a column that brings the fuel to airfield.

The supply line can be interrupted by air attacks at every stage (ship, port, column, depot, column, airfield).