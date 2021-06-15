**Screeps2** is a real-time multiplayer strategy game. It is mostly inherited from the original game without modification. It's about code automation and resource management. Players can create persistent objects and occupy territories via real JavaScript code. Saved scripts are evaluated automatically as long as server is running, regardless of whether each player is online or not. The objective of **Screeps2** is not limited to colony expansion and resource accumulation, each players can pay their own emphasis on different aspects of the game world, such as room planing, resource efficiency and even collaboration with other players.



### Time

Although **Screeps2** is a real-time game, it has its own clocks. The in-game time is denoted as **tick**. It is reset to 0 when the server runs for the first time or reset. Game's **tick** increases by 1 after each game iteration, which means the game engine finished evaluating of all players' script, updating game states and save all current game data to local backup. Therefore **tick** won't update if the server stops running.



### Random

There are several generative actions that requires randomness:

- **room terrain**
- **room object's id**

To obtain both randomness and reproducibility, we use a properly seeded [xorshift64+](https://en.wikipedia.org/wiki/Xorshift#xorshift+) Pseudo-Random Number Generator. The result is irrelevant to real time, determined only by in-game time and generation sequence. So everything is "predictable" once PRNG's seed and players' action are given.
