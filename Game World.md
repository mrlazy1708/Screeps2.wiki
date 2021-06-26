# Shard

​	The whole game is running on several almost isolated rectangular 2D plain called **shard**s,  The origin of each **shard** is situated at the its center. Each **shard** is divided into several rectangular **room**s, which is the basic unit of territory. The position of each **room** is represented by an unique string, called [**name**](#Room.name) of a **room**.

<br />

# Room

​	Each **shard** is divided into interconnected **room**s. A **room** is a closed rectangular space with discrete cells in fixed size. All physical events occur within a specific **room**. There are three types of **room**s:

- *Claimable room* - it can be occupied as a certain player's territory. There are three states of a *claimable room*:
  - *claimed* - it has been *claimed* by a player. It has more resources than its *neutral* state.
  - *reserved* - it is *reserved* by a certain player. In this state, a **room** will have the same amount of resources as in *claimed* state.
  - *neutral* - it is neither *claimed* nor *reserved*. After the world is initialized, each **room** is *neutral*.

- *Unclaimable room* - there's no way a player can *claim* or *reserve* it. They are typically too fertile or too barren relative to a *claimable room*.

- *Highway* - aligned in grid across the world. They are clean and public, anyone can move through them without being blocked.

#### <span style="color:gray">**Room**</span>.`name`

​	A unique string representing the position in the **shard**, such as `W35N28`. It can be denoted as regular expression: `/[WE]\d+[NS]\d+^/`, where:

- `[WE]` - if the room is located at the western half `W` or the eastern half `E`.
  - `\d+` the offset relative to center origin. Start from 0 if the room is in the eastern half, or start from 1 if in the wastern half.
  - `[NS]` - same above, representing if it is northern `N` or southern `S`.

#### <span style="color:gray">**Room**</span>.`terrain`

​	A link to the corresponding [**room terrain**](#Room-Terrain).

<br />

## Room Position

​	Position of a cell in room are represented by **room position**, using 2D Descartesain Coordinate System whose origin (0, 0) is situated at the top-left corner. It is an atomic representation of position and the minimal scale of physical events.

#### <span style="color:gray">**RoomPosition**</span>.`x`

​	Horizontal coordinate of cell, relative to **room**'s origin.

#### <span style="color:gray">**RoomPosition**</span>.`y`

​	Vertical coordinate of cell, relative to **room**'s origin.

#### <span style="color:gray">**RoomPosition**</span>.`roomName`

​	Name of the **room** which the cell is belonged to.

<br />

## Room Terrain

​	Each **room**'s landscape is consistant and unique, called **room terrain**. **Room terrain**s are generated as a whole during the initialization procedure of the game world and stay unchanged afterwards. It consists of three types of surface:

- `Plain` - simple ground, easy to move and build.
- `Swamp` - increases move cost but does not affect object construction.
- `Wall` - blocks all physical entity.

​	You can obtain detailed cell-wise **room terrain** information as long as you have visiability to its corresponding room.

<br />

## Room Object

​	**Room object**s are physical entities. Almost every object in the game is a **room object**.

#### <span style="color:gray">**RoomObject**</span>.`pos`

​	The position of **room object**. Therefore the **room** which **room object** is in can be always obtained.

#### <span style="color:gray">**RoomObject**</span>.`id`

​	The consistent identification string. It's generated automatically randomly on the creation of this **room object**. It is unique accross all **room object**s so you can index every **room object** via its **id** as long as it's visible to you.

<br />

## Creep <span style="font-size:large">extends [Room Object](#Room-Object)</span>

​	**Creep**s are your mobile units. It is a **room object** and is created by a **spawn**. Most actions in the game are conducted by a certain **creep**. They can move, collect resources, defense your colony and attack other player's **creep**s to expand your territory. Any **Creep** has a life cycle, after which it will die but leave its resource in place. So you not only need to control existing creeps but set up manufacturing and automatic control of superseding generations of your creeps as well.

#### <span style="color:gray">**Creep**</span>.`name`

​	Determined by player on the creation of them. It is unique only across *your* creeps, which means **creep**s belonged to different players can have the same `name`.

#### <span style="color:gray">**Creep**</span>.`body`

​	A sequence up to 50 **bodypart**s. There are 7 avaliable **bodypart** types:

- `MOVE` - ability to move. The more `MOVE` a **creep** is equipped, the faster (which means more frequently) it can move without being over fatigued.

- `WORK` - ability to harvest energy, construct and repair structures, upgrade controllers.

- `CARRY` - ability to transfer resources.

- `ATTACK` – ability of short-range attack.

- `RANGED_ATTACK` – ability of ranged attack.

- `HEAL` – ability to heal other **creep**s.

- `CLAIM` - ability to claim territory control.

- `TOUGH` – sole purpose of defense.

#### <span style="color:gray">**Creep**</span>.`fatigue`

​	Represent **creep**'s ability to move at a certain **tick**. If `fatigue` > 0 then **creep** can't move temporarily.

- Each **bodypart** (except `MOVE` or *empty* `CARRY`) increases `fatigue` when the **creep** moves:
  - 1 on **road**.2 on **plain**.
  - 10 on **swamp**.
  - a **creep** can't move into **wall**.
- A `MOVE` reduces **creep**'s `fatigue` by 2 per tick until it reaches 0.

<br />

## Structure <span style="font-size:large">extends [Room Object](#Room-Object)</span>

​	**Structure**s are your static units. It's a **room object** and is built by **creep** (except the initial **spawn**, which is directly allocated after respawn by player). There are two types of **structure**:

- *public structure* - everyone have access to it. It's denoted directly by **structure**.
- *owned structure* - only its owner (typically its builder) can operate on it.

