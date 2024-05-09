# Mission Parameter File Example
    class Missions {
        class Mission_deadsotrhsaltis_altis {
            template = "deadsotrhsaltis.altis";
            difficulty = "Custom";
            class Params {
                ot_start_autoload = 0;
                ot_start_difficulty = 1;
                ot_start_fasttravel = 1;
                ot_start_popModifier = 1;
                ot_start_tutorial = 1;
                ot_showplayermarkers = 1;
                ot_showenemygroup = 1;
                ot_armedres = 1;
                ace_medical_blood_enabledFor = 1;
                AutoDespawnBodies = 1;
                headlessClient = 0;
                IDAPAirdrops = 0;
                IncreasedPlayerDamage = 1;
            };
        };
    };

# Parameter Information

>These settings are identical to the ones found in the Start Game UI, in fact changing those settings will overwrite the mission parameter file where appropriate.

## ot_start_autoload
Controls whether or not a new game will be started automatically, skipping over the main menu. If enabled and there is no current persistent save on the server profile, a new game will be started using the other parameter settings. If set as 0, the main menu will be shown to the "bigboss" player as normal.

>Description: "Autoload a save or start a new game"

>Accepted Values = [0 (yes), 1 (no)]

>Default Value = 0

**NOTE:** loading a game will overwrite certain settings with the settings used when that game was started. Changing settings in new game option menu will also overwrite the values set in the mission parameters.

## ot_start_difficulty
Sets the difficulty for the same when creating a new game via autoload. Difficulty effects taxes in shops, money and influence lost on death, random search chance,  NATO units skill and accuracy, fast travel cost, NATO AI resources and aggressiveness, and more.

>Description: "Game difficulty (Only with autoload)"

>Accepted Values = [0 (easy),1 (normal), 2 (hard)]

>Default Value = 1

## ot_start_fasttravel

Controls restrictions/ requirements for fast travel. Rules for fast travel based off setting are as follows:

_Assume "Vehicle" references the vehicle the player is currently the driver of (if applicable). Crew refers to all passengers of a vehicle which the player is the driver of._

_An exception to these rules is with airplanes, which can always be fast traveled in (so they can be teleported to a runway.) Note that attempting to exploit this will most likely end in a fiery death._

### Open
* The player and crew must not be holding a weapon.
* The player must have a map in their inventory.
* The player, vehicle, and crew must not be wanted.
* The player must not be holding a tow rope, or the vehicle must not be attached to a tow rope.
* The player must not have any drugs in their inventory.
* The vehicle must not have any cargo in its inventory, or any ACE cargo loaded.
* The vehicle must not be a military vehicle.
* The current location and target location must be connected by land bridge. (For Malden and Tanoa.)
* The distance to fast travel must be greater than 150m. (This both to prevent exploitation, and a bug with the ARMA 3 engine.)

### Restricted
* Players can only fast travel on foot
* Same rules from above "Open" apply

### Disabled
* Players are completely unable to fast travel

Regardless of the fast travel setting, players can only fast travel to owned GUER assets. Objects that can be fast travel to include:
* Placeable camps
* GUER FOBs
* Controlled towns
* Controlled bases
* Owned houses
* Owned businesses
* The factory if owned

Fast travel price costs an amount based off distance, difficulty, and the weight of the vehicle. The calculation for fast travel cost is:

On Foot:

    _Cost = (Distance_In_Meters/1000) * Fast_Travel_Rate

In Vehicle:

    (Distance_In_Meters/1000) * (Mass_Of_Vehicle / 1000) * Fast_Travel_Rate

Where Fast_Travel_Rate = 100$ on Easy, 250$ on Normal, and 500$ on Hard.

>Description: "Fast Travel (Only with autoload)"

>Accepted Values = [0 (open), 1 (restricted), 2 (disabled)]

>Default Value = 1

## ot_start_popModifier
Affects the percentage of a town's population that is spawned as an actual entity. **NOTE:** civilian spawning is limited based on the number of total units on the map. At Low, 2% of a town's population is spawned, with a maximum of 20 units. Medium has 5% with a max of 40, high has 10% with a max of 60.

>Description: "Population Modifier (Only with autoload)"

>Accepted Values = [0 (low), 1 (medium), 2 (high)]

>Default Value = 0

## ot_start_tutorial
Controls whether tutorial is completable or not for the first-time players join the mission. If not, whether or not the items the player would have received should appear in the ammo net in their starting house.

>Description: "Tutorial Rules (Only with autoload)"

>Accepted Values = [0 (skip), 1 (skip, items), 2 (allow)]

>Default Value = 2

## ot_showplayermarkers

>Description: "Show Player Markers on HUD"

>Accepted Values = [0 (no), 1 (yes)]

>Default Value = 1


