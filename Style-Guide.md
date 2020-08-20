# Style Guide
This page covers the style guide for commit/pull requests, updates to mapsdb files, and scripts.


## Commit and Pull Request Guidelines
* All commits and pull request should at a minimum include which maps were changed (filename) and list what was changed in those maps.
* All changes to mapdb files should follow the below listed Map Guidelines


Failure to follow these two guidelines will mean a pull request will be rejected.

**Repeated** failure (everyone makes mistakes from time to time) to follow these two guidelines will mean removal of contributor access to the repository 



## Map Guidelines

### Layout Guidelines
As with many guidelines, "wherever possible" really ought to be tacked on to the end of every rule, since there will undoubtedly be exceptions. 

1. Except for interior buildings, standard node spacing (default spacing at standard zoom using snap to grid) or larger should be used
1. Map paths should not be broken up/hidden (like how Shard west gate was), except for when there is insufficient surrounding space (see Shard Greater Tower and areas like it)
1. Arcs should not cross over other nodes or other arcs
1. Arcs for cardinal directions should follow the direction in a straight line
1. All nodes should be on Level 0, except for secret areas (ex: Necromancer Guild locations).


### \#goto label conventions

Genie maps use the following #goto label conventions. (Many other locations are also #goto labeled.)

#### Bank and Storage

| Label    | Details                       |
|----------|-------------------------------|
| Bank     | lobby, not teller or exchange |
| Debt     | where debts can be paid       |
| Exchange | currency exchange             |
| Teller   | bank teller                   |
| Vault    | Carousel vaults               |

#### Item Shops

Item shops are #goto labeled with their official names and by the NPCs who run them. Some shops also have generic #goto labels.

| Label            | Details                |
|------------------|------------------------|
| Alchemy          | supplies for alchemy   |
| Armor            |                        |
| Bows             |                        |
| Clothing         |                        |
| Deeds            | mining deeds           |
| Fletching        | supplies for fletching |
| General          | general store          |
| Herbs            |                        |
| Jewelry          | not the gem buyer      |
| Locksmith        |                        |
| Magic            |                        |
| Tables           | Trader tables          |
| Tack             | horse gear             |
| Tannery          | not the bundle buyer   |
| Weapons          |                        |

#### Crafting Services

Rooms associated with various crafts and supplies for those crafts.
Use the exp lore name, not a sub discipline, (Alchemy, Enchanting, Engineering, Forging, Outfitting)
Number duplicate rooms sequentially starting with lowest room number as 1  

| Label             | Details                                                              |
|-------------------|----------------------------------------------------------------------|
| (craft) Clerk     | clerk where tools are stored/repaired, eg: Outfitting clerk          |
| (craft) Supplies  | craft consumables (nuggets/herbs/leather/etc), eg: Alchemy Supplies  |
| (craft) Parts     | craft miscillanous parts (cord/padding/etc)                          |
| (craft) Books     | craft bookstore, eg: Enchanting Books                                |
| (craft) Tools     | craft tools store, eg: Forging Books                                 |
| (craft) Prestige  | craft prestige board, eg: Engineering Prestige                       |
| Spinning Wheel#   | Room with spinning wheel                                             |
| Loom#             | Room with loom                                                       |
| Grinder#          | Room with herb grinder                                               |
| Press#            | Room with herb press                                                 |
| Forge#            | Room with anvil                                                      |
| Crucible#         | Room with crucible for mixing metal                                  |

#### Other Services

Service shops are #goto labeled with their official names and by the NPCs who run them. Some shops also have generic #goto labels.

| Label                | Details                |
|----------------------|------------------------|
| Bundles              | the bundle buyer       |
| Gems                 | the gem buyer          |
| AutoHealer/AutoPath  | the auto-healer        |
| MAMAS                | where you weigh things |
| pawn                 |                        |
| Repair Metal/Leather | equipment repairers    |
| Stable               |                        |

### Guilds

Guild services should wherever possible be prefixed with the service, followed by the guild:
* Guildleaders are labeled GL [Guild]. (The guildleader's name is used as an alternate label.)
* Renown Scrolls are labeled RS [Guild] where they exist.

#### Stat Training

Stat Training are labeled based on the full stat name, ex: Intelligence

#### Transportation

| Label                | Details                            |
|----------------------|------------------------------------|
| N/NE/E/SE/S/SW/W/NW  | cardinal directions (e.g., W Gate) |
| Barge                |                                    |
| Ferry                |                                    |
| Gondola              |                                    |
| Repair Metal/Leather | equipment repairers                |
| Stable               |                                    |


#### Other Points of Interest

| Label       | Details                                                         |
|-------------|-----------------------------------------------------------------|
| Citizenship | where to change citizenship                                     |
| Depart      | rooms to which players depart after death                       |
| Favors      | favor orbs                                                      |
| Healer      | General hangout spot for player empaths if it exists on that map|


#### Other Points of Interest


| Label         | Details                                                              |
|---------------|----------------------------------------------------------------------|
| RT-Start-End  | Use the lettercodes in CAPS from the scout holding room, eg: RT-D-K  |
| RTp##         | Use the province and number code form the wiki, eg: RTZ11            |
| RTpCache      | Ranger Cache, eg: RTZCache                                           | 


#### Shrine #goto Labels
The pipe (|) means or. So if it says "Shrine1-01|Tamsine," you can type #goto Shrine1-01 or #goto Tamsine.

##### Zouren
* Shrine1-01|Tamsine
* Shrine1-02|Ushnish
* Shrine1-03|Kertigen
* Shrine1-04|Chapel
* Shrine1-05|Sundering Chapel
* Shrine1-06|Ve Aevan Gaenan|High Altar
* Shrine1-07|Albreda|Old Church|Church
* Shrine1-08|Saemaus|Handfaster's Glade
* Shrine1-09|Glythtide
* Shrine1-10|Damaris
* Shrine1-11|Eluned|Crystal Cavern|Silvery Pool
* Shrine1-12|Misenseor Abbey|High Altar Chamber
* Shrine1-13|Hodierna|Ancient Tree
* Shrine1-14|Kilth Aldiyaus|Prayer Branch

##### Therengia
* Shrine2-01|Divyaush
* Shrine2-02|Harawep
* Shrine2-03|Urrem'tier|Thicket Clearing
* Shrine2-04|Aldauth|Vulture's Maw
* Shrine2-05|Fallen Altar
* Shrine2-06|Berengaria|Church
* Shrine2-07|Kuniyo|Path's End
* Shrine2-08|Huntress|Dark Thicket
* Shrine2-09|Ker'Leor|Zindalyi Lyba
* Shrine2-10|Therenborough Chapel
* Shrine2-11|Chadatru|Theren Keep Chapel
* Shrine2-12|Hav'roth|Temple
* Shrine2-13|Golden Heights

##### Ilithi
* Shrine3-1|Berengaria
* Shrine3-2|Dragon
* Shrine3-3|Secluded Shrine
* Shrine3-4|Chapel
* Shrine3-5|Kuniyo|Prairie Grove

##### Qi'Reshalia
* Shrine4-01|Dark Aspects|Pine Thicket
* Shrine4-02|Hodierna
* Shrine4-03|Phelim|Planetarium
* Shrine4-04|Urrem'tier
* Shrine4-05|Faenella
* Shrine4-06|Everild
* Shrine4-07|Damaris
* Shrine4-08|Glythtide
* Shrine4-09|Chadatru
* Shrine4-10|Kertigen
* Shrine4-11|Halasa Temple
* Shrine4-12|Eluned
* Shrine4-13|Lemicus
* Shrine4-14|Drogor
* Shrine4-15|Chapel

### Color coding
Please use the HEX CODES to ensure maximum compatibility.  Named colors should NOT be used, and should be replaced with their hex RGB representation prior to commit/PR.

#### Ranik-Based Colors
|Color Name  | Hex color |Type of room                                                                          |
|------------|-----------|--------------------------------------------------------------------------------------|
| Red        | (#FF0000) | room where you can purchase an item                                                  |
| Lime       | (#00FF00) | other room of economic interest (bank teller, exchange, loot buyers, services, etc.) |
| Yellow     | (#FFFF00) | stat training room                                                                   |
| Fuchsia    | (#FF00FF) | throughpoint, portal, or transport                                                   |
| Aqua       | (#00FFFF) | PC housing                                                                           |
| Blue       | (#0000FF) | water room (swimming required)                                                       |
| Navy       | (#000080) | underwater room (drowning possible)                                                  |
| Sienna     | (#993300) | mining room                                                                          |

#### Additional Colors
|Color Name  | Hex color |Type of room                              |
|------------|-----------|------------------------------------------|
| Sand       | (#C2B280) | Ranger trailhead                         |
| Orange     | (#FF8000) | guildleader                              |
| Amber      | (#FFBF00) | roundtime or other non-swimming obstacle |
| Olive      | (#808000) | Kraelyst travel script start point       |
| Green      | (#008000) | lumber room                              |
| Mint       | (#00BF80) | auto-healer                              |
| Periwinkle | (#A6A3D9) | pilgrim badge shrine                     |
| Eggplant   | (#400040) | depart room                              |
| Purple     | (#800080) | favor altar                              |

## Script Guidelines 

TBD