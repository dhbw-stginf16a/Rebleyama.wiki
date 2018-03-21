## Framework/Program Structure

Right away, the program will be structured in the following way: The game is always running in a Server/Client-Mode to better prepare for a later addition of a multiplayer mode.

We will have a local game server that runs in the background and manages shared entities like the state of the map, the NPCs on it, the structures and anything else that eventually needs to be transmitted to all players simultaneously.

The Client will connect to the local server, much like a website frontend connects to a backend. It will receive the aforementioned information from the server and render it to create the game environment for the player to interact with. If anything is changed by the player, e.g. a structure is placed, the changes are transmitted back to the server so the change can be propagated to all players.

## User Interface

Every tile has a contet menu that shows the available for this specific tile, depending on the type and buildings in its proximity.

## Setting

In the year 2418, you lead a few brave souls on a journey through space to colonize a far-away earth-like planet. While trying to land on this foreign rock, your crew loses control over the craft and has to initiate the emergency landing procedure. As the ship hits the ground, the beacon is damaged and your FTL connection to earth is lost.

Fortunately the ship's computer is still intact. It can synthesize a lot of technologies, as long as it is provided with the basic materials needed for their construction.

You set out to to collect first resources and repair the beacon, to restore contact with earth, as this is your only chance to get more advanced blueprints and request more colonists.

In the meantime it is your goal to claim this world as your own by building Farms, Accomodations and Defense systems.

Survive and thrive, colonist!

## Gameplay

This is a slanted 3D-Game with 2D-Graphics, where the player interacts with the envrioment by placing buildings on the map, which is tiled.
The player manages direct ressources (wood, stone, metals, food, etc.) and indirect ressources (time, availabilty of NPCs, ...).
The goal is to expand the colony, starting out from the 'town square', which is the crash site of the space ship.
The buildings are grouped by category (building ressources, foodstuffs, accomodations, military) and tiered by the materials they require (basic, intermediate, advanced). Buildings can not be upgraded from tier to tier, but instead need to be replaced or accompanied by higher tiered buildings. The higher the tier, the more tiles a building will take up. 

## Requirements

* Environment: 
    * Tiles:
        * forest
        * stone
        * grass
        * water
        * ores (iron, copper, gold, silver...)
        * coal
        * mud
    * Icons:
        * wood
        * stone
        * food (issue: different icons for different food types? also: effects of different types? -> food dynamics in general)
        * ores (one symbol with different colors + coal)
        
* Units:
    * Settlers
    * Soldiers (different sprites for different units)

* Enemies: 
    * issue: fighting system: weapons acquisition, who is the enemy (in single player mode)?

* Buildings
    * crops (realistic or not realistic? event idea: find some alien vegetable species randomly on your field -> you are able to cultivate it now)
    * orchards (realistic or not realistic? same event as above)
    * cattle (stable, alien cattle)

    | category | building ressources | foodstuffs | accomodations | military |
    | --- | --- | --- | --- | --- |
    | basic | [basic \| building ressources](#basic_buildingressources) | [basic \| foodstuffs](#basic_foodstuffs) | [basic \| accomodations](#basic_accomodations) | [basic \| military](#basic_military) |
    | intermediary |  |  |  |  |
    | advanced |  |  |  |  |

     ### basic \| building resources <a text="basic_buildingressources"></a>
     * mine
     * quarry
     * forester

    ### basic \| foodstuffs <a text="basic_foodstuffs"></a>
     * farm (different coloring roof e.g.)
     * hunter's hut

    ### basic \| accomodations <a text="basic_accomodations"></a>
    * basic wooden hut

    ### basic \| military <a text="basic_military"></a>
    * basic (small) military base

    <a text="intermediary_buildingressources"></a>

    <a text="advanced_buildingressources"></a>

    <a text="intermediary_foodstuffs"></a>

    <a text="advanced_foodstuffs"></a>

    <a text="intermediary_accomodations"></a>

    <a text="advanced_accomodations"></a>

    <a text="intermediary_military"></a>

    <a text="advanced_military"></a>

    
* Units (Behavior):
	* Need certain amount of food per minute
	* People are equal at start (villager). To train them buildings are needed.

## Story

## AI/Bots

Whenever a building is placed, it scans its surroundings for tiles it can use. It does this in regular time intervals. In addition, the tile has a property to remember which building to contact for foraging, mining etc.