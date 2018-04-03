## Framework/Program Structure

Right away, the program will be structured in the following way: The game is always running in a Server/Client-Mode to better prepare for a later addition of a multiplayer mode.

We will have a local game server that runs in the background and manages shared entities like the state of the map, the NPCs on it, the structures and anything else that eventually needs to be transmitted to all players simultaneously.

The Client will connect to the local server, much like a website frontend connects to a backend. It will receive the aforementioned information from the server and render it to create the game environment for the player to interact with. If anything is changed by the player, e.g. a structure is placed, the changes are transmitted back to the server so the change can be propagated to all players.

The client and server will be separate models.

* In single player mode the client starts the server as subprocess.
* Server is always authorative and holds the state of the game, the client only displays it
* All events are sent as request to the server and are only valid when confirmed by the server (persisted in the game state)
* plain udp socket connection
* Game state is held in an object, changes are sent to the clients
* each client has an own thread, requests are handled in a queue
* server sends game status updates of the state object to the client
* client-server heartbeats synchronising the hash of the game state
* server sends hashes of important state information for each client
* client confirms health state
* last few (small number/ amount of time) changes are cached an may be reapplied otherwise the whole state is sent again
* the server has an internal "tick" which triggers update for ressource calculation etc.
* per tick amount x of ressource is produced and player state is updated
* tick trigger is an element of the main game logic and independent of the client threads

## User Interface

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

* Resources:

* Enemies: 

* Buildings

    | category | building ressources | foodstuffs | accomodations | military |
    | --- | --- | --- | --- | --- |
    | basic | [basic \| building ressources](#basic_buildingressources) | [basic \| foodstuffs](#basic_foodstuffs) | [basic \| accomodations](#basic_accomodations) | [basic \| military](#basic_military) |
    | intermediary |  |  |  |  |
    | advanced |  |  |  |  |

    ### basic \| foodstuffs <a text="basic_buildingressources"></a>


    <a text="intermediary_buildingressources"></a>

    <a text="advanced_buildingressources"></a>

    <a text="basic_foodstuffs"></a>

    <a text="intermediary_foodstuffs"></a>

    <a text="advanced_foodstuffs"></a>

    <a text="basic_accomodations"></a>

    <a text="intermediary_accomodations"></a>

    <a text="advanced_accomodations"></a>

    <a text="basic_military"></a>

    <a text="intermediary_military"></a>

    <a text="advanced_military"></a>

    
* Units:
	* Need certain amount of food per minute
	* People are equal at start (villager). To train them buildings are needed.

## Story

## AI/Bots
