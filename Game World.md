The whole game is running on several almost isolated 2D plain, called **shard**s, using Descartesain Coordinate System whose origin (0, 0) is situated at the top-left corner. There are intershard portals connecting adjacent **shard**s. The origin of each **shard** is situated at the its center.



### Room

Each **shard** is divided into interconnected **room**s. A **room** is a closed rectangular space with discrete cells in fixed size. All physical events occur within a specific **room**. Each **Room** has:

- `name` - unique string representing the position in the **shard**, such as `W35N28`. It can be denoted as regular expression: `/[WE]\d+[NS]\d+^/`, where:
  - `[WE]` - if the room is located at the western half `W` or the eastern half `E`.
    - the following number is the offset relative to center axis, starting from 0.
  - `[NS]` - same above, representing northern `N` or southern `S`.



#### Room Position

Cells in room are represented by **room position**s. Each **room position** consists of three parts:

- `x` - x coordinate of cell, relative to **room**'s origin.
- `y` - y coordinate of cell, relative to **room**'s origin.
- `roomName` - name of the **room**, which the cell is belonged to.



#### Room Terrain

Each **room**'s landscape is consistant and unique, called **room terrain**. **Terrain**s are generated as a whole during the initialization procedure of the game world and stay unchanged afterwards. It consists of three types of surface:

- `Plain` - simple ground, easy to move and build.
- `Swamp` - increases move cost but does not affect object construction.
- `Wall` - blocks all physical entity.

You can obtain detailed cell-wise **room terrain** information as long as you have visiability to its corresponding room.



#### Room Object

**Room object**s are physical entities. Almost enery object in the game is a **room object**. Each **room object**s have:

- `pos` - the position of **room object**. Therefore the **room** which **room object** is in can be always obtained.
- `id` - the consistent identification string. It's generated automatically randomly on the creation of this **room object**. It is unique accross all **room object**s so you can index every **room object** via its **id** as long as it's visible to you.



### Creep

**Creep**s are your mobile units. It is a **room object** and is created by a **spawn**. Most actions in the game are conducted by a certain **creep**. They can move, collect resources, defense your colony and attack other player's **creep**s to expand your territory. Any **Creep** has a life cycle, after which it will die but leave its resource in place. So you not only need to control existing creeps but set up manufacturing and automatic control of superseding generations of your creeps as well. **Creep**s have:

- `name` - determined by player on the creation of them. It is unique only across *your* creeps, which means **creep**s belonged to different players can have the same `name`.
- `fatigue` - represent **creep**'s ability to move at a certain **tick**. If `fatigue` > 0 then **creep** can't move temporarily.
  - Each **bodypart** (except `MOVE` or *empty* `CARRY`) increases `fatigue` when the **creep** moves:
    -  1 on **road**.
    -  2 on **plain**.
    -  10 on **swamp**.
    -  a **creep** can't move into **wall**.
  - A `MOVE` reduces **creep**'s `fatigue` by 2 per tick until it reaches 0.
- `body` - a sequence up to 50 **bodypart**s. There are 7 avaliable **bodypart** types:
  - `MOVE` - ability to move. The more `MOVE` a **creep** is equipped, the faster (which means more frequently) it can move without being over fatigued.
  - `WORK` - ability to harvest energy, construct and repair structures, upgrade controllers.
  - `CARRY` - ability to transfer resources.
  - `ATTACK` – ability of short-range attack.
  - `RANGED_ATTACK` – ability of ranged attack.
  - `HEAL` – ability to heal other **creep**s.
  - `CLAIM` - ability to claim territory control.
  - `TOUGH` – sole purpose of defense.



### Structure

**Structure**s are your static units. It's a **room object** and is built by **creep** (except the initial **spawn**, which is directly allocated after respawn by player). There are two types of **structure**:

- **public structure** - everyone have access to it. It's denoted directly by **structure**.
- **owned structure** - only its owner (typically its builder) can operate on it.

