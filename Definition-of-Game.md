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

Every tile has a contet menu that shows the available for this specific tile, depending on the type and buildings in its proximity.

## Setting
In the year 2418, you are part of the few brave souls that set out on a journey through space to colonize a far-away earth-like planet. While trying to land on this foreign rock, your crew loses control over the craft and has to initiate the emergency landing procedure. As the ship hits the ground, the beacon is damaged and your FTL connection to earth is lost.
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
        * ores (iron, copper, gold, silver... (lead?))
        * coal
        * mud
    * Icons:
        * wood
        * stone
        * food (issue: different icons for different food types?)
        * ores (one symbol with different colors + coal)
        
* Enemies: 
	* Who is the single player enemy?
		Non-humaniod life form. Green, scaly skin. Their colour leads to the first assumption that they are some kind of reptile life form. This proves wrong later on though. This alien species lives entirely off water and sunlight. Essentially they are a kind of sentient, thinking and highly dangerous plant. They bleed viscous-gooy yellow, looking something like a mix between honey and resin.
    * issue: fighting system: weapons acquisition: , who is the enemy (in single player mode)?

* Fighting:
    * units: 
        * light/ heavy infantry
        * light/ heavy cavalry (domesticated animals)
        * light/ heavy artillery (tanks, flying tanks!)
    * resource requirements (for 1 unit):
        * infantry: wood, iron
        * cavalry: wood, iron, mountable animals
        * artillery: iron, coal, lead?, ammunition?

        | category | name | resources needed | unit size | description |
        | --- | --- | --- | --- | --- |
        | basic | light infantry | wood, iron | 1 | simple light soldiers |
        | | heavy infantry | wood, iron | 1 | heaily armored soldiers |
        | intermediate | light cavalry | wood, iron, mountable animals | 1 | simple mounted soldiers |
        | | heavy cavalry | wood, iron, mountable animals | 1 | heavily armored mounted soldiers |
        | advanced | tank | iron, coal, higher tier stuff, lead? | 1 | a tank. |
        | | flying tank | iron, coal, higher tier stuff, lead? | 1 | a fucking flying tank!! |

* Building
    * crops (realistic or not realistic? event idea: find some alien vegetable species randomly on your field -> you are able to cultivate it now)
    * orchards (realistic or not realistic? same event as above)
    * cattle (stable, alien cattle)

    | category | building ressources | foodstuffs | accomodations | military |
    | --- | --- | --- | --- | --- |
    | basic | [basic \| building resources](#basic_buildingressources) | [basic \| foodstuffs](#basic_foodstuffs) | [basic \| accommodations](#basic_accomodations) | [basic \| military](#basic_military) |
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
	
* Units:
    * Settlers
    * Soldiers (different sprites for different units) 
* Units (Behavior):
    * Need certain amount of food per minute. Type of food is not relevant. All food items are stored in the same building (warehouse??). 
		- Possibility for advanced gaming: Different types of food keep sated differently.
    * People are equal at start (villager). To train them buildings are needed.
* Events
	* Unlock new vegetables, fruit and huntable/ domesticable(?) animals -> unlock mounted soldiers
	* Random decision making events. Some affect game play (earn extra resources), some don't and only exist for an enhanced gaming experience.

## Story
### Rebleyama – A new horizon
Last Log Book Entry of the OSS Stellar-Hope
“This is Captain Jordan T. Kick. We are about to reach an unexplored class M planet. We are currently 3.51 light years away from the Yodanian Nebula. Our hails haven’t been answered and all scans indicate no humanoid life forms present on the surface. We are currently in the middle of the necessary preparations for a shuttle landing. First officer Chuba and science officer Tanner will be leading the expedition. If everything is as indicated by the surface scan, we can expect to begin the preparations and tests for a possible colonization process presently.
Following is all the known information about the unexplored planet - our medical assistant Willy Wheat lovingly named it ‘Rebleyama’ -as a summarized extract from Mr Tanners report:
-    The planet is class M which qualifies it for the possibility of human life forms.
-    60% of the planet is water, whereas the rest is sand, stone, different ores and a variety of flora.
-    No human life forms have been detected through initial scans.

As we speak the landing party is… 
RED ALERT. COMPUTER TO CAPTAIN KICK. A SEVERE SYSTEM MALFUNCTION HAS BEEN DETECTED.  I REPAT SHIP WENT TO RED ALERT. SEVERE SYSTEM MALFUNCTION. PLEASE ENGAGE IN EVACUATION. RED ALERT. SYSTEMS ARE FAILING. EMERGENCY LANDING SUGESTED.”

“That’s all we have” Someone from your small crew says looking at you with tears in their eyes. You don’t recognise his face, but you heard enough about the young and eager new medical recruit. Standing in front of you is Willy Wheat one of the fifty sole survivors of a crew of a three hundred brave men and women. “What are we supposed to do?”
“We, Mr Wheat, will continue the mission” Another voice says. The man speaking up stands taller than all the other men and women gathered next to your broken and partially burned out ship. “We were send here to explore and colonize. And we will do so until we can establish a connection back to earth. As the highest ranking officer the command falls to me, so from now on you will report to me.” His back was straight and you strongly suspected a military background even from before his time as a high-ranking Sky Explorer. This man was trained to stay calm and in control.
The new acting captain looked at everyone in your small remaining crew. His stance was strict, yet his eyes softened. “My name is Marvin Reynold and I promise I will get us all home.”

Story after that: Tutorial process with Reynold as help follows. End if Tutorial: Large attack of aliens. Reynold gets killed. Protagonist gets voted new leader of the colony. Free play mode begins.
### Events
* Alien Fruit:
	- Granana, looks like banana but grows upwards is bright purple and contains seeds comparable to a pomegranate
	- Sunberry, grows only during the ‘summer’, yellow
	- Shadow-Pom: Grey and hard paring, looks yuck on the outside, grows in ground, beige flesh tastes bitter-sweet
* Alien Veggie:
	- Daucorn: Green leaves around eatable fruit, comparable to corn, fruit is orange and has an earth-like, carrot taste
	- Peporinas: Medium sized vegetable with hard paring, pulp is blood-red and firm. Makes great soups, ‘Blood Pot’.	
    - Blue-blossomed Pumpkin: Blossoms bright blue, however fruit itself is more green-grey. Grows smaller than earth pumpkins. Peatiness.
* Alien Animlas:
	- Cowgaroo: Horned kangaroo that produces milk and has spotted fur
    - "Horse": Built like an earth horse, however it's taller and loves to bite. Carnivore!

## AI/Bots
Whenever a building is placed, it scans its surroundings for tiles it can use. It does this in regular time intervals. In addition, the tile has a property to remember which building to contact for foraging, mining etc.