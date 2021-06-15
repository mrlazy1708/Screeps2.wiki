Welcome to the **Screeps2** [wiki](https://github.com/mrlazy1708/Screeps2/wiki)!

-----

**Screeps2** is a real-time multiplayer strategy game. It is mostly inherited from the original game without modification. It's about **code automation and resource management**. Players can create persistent objects and occupy territories via real JavaScript code. Saved scripts are evaluated automatically as long as server is running, regardless of whether each player is online or not.

The objective of **Screeps2** is not limited to colony expansion and resource accumulation, each players can pay their own emphasis on different aspects of the game world, such as room planing, resource efficiency and even collaboration with other players.

<br />

## Overview

The whole game is running on several almost isolated 2D plain called **shard**s, using 2D Descartesain Coordinate System whose origin (0, 0) is situated at the top-left corner. The origin of each **shard** is situated at the its center. Each **shard** is divided into several **room**s, which is the basic unit of territory.

<br />

## Time

Although **Screeps2** is a real-time game, it has its own clocks. The measure of in-game time is denoted as **tick**. It is reset to 0 when the server runs for the first time or it's on reset. Game's **tick** increases by 1 after each game iteration, which means the game engine finished evaluating of all players' script, updating game states and save all current game data to local backup. Therefore in-game time won't elapse if the server stops running.

<br />

## Operation

You can operate on (command it to **move**, **attack**, etc.) your in-game objects by calling a given method, which referred as an **operation**. These **operation**s affect other in-game objects or create new objects.

It is worth mentioning that calling **operation**s in game doesn't necessarily means **conduct**ing them. Because of the [evaluation](#Evaluation) mechanism of the engine, each **operation** that player called in script isn't **conduct**ed immediately. In essence, they are **schedule**d and carried out together. In this way, it is not possible to make your **creep** moves faster by calling **move** a thousand times. One object can only **conduct** *one* **operation** per **tick**, and only *the last* (or none) **operation** called will be **conducte**d.

<br />

## Resources

There are resources (renewable or unrenewable) distributed in each **room**. You can collect and make use of the resources. **Operation**s require resources of certain type. So how (including How To and How Efficiently) you collect and use resources largely determine your performance in game. 

**Physical resources** are resources that can be derived only by **operation**s. They are denoted directly as **resources**. There are several types of **resources**:

- **Energy** - resources that are largely used to creating objects, conducting **operation**s and affecting other objects. This is the most important **resources** in game.
- **Minerals** - resources that can enhance your units. Currently not implemented.

The computational resources is another type of resources, denoted as **cpu**. Each player has a limited **cpu** to evaluate their script and conducting **operation**s. The cost of **cpu** consists of three parts:

- **Parse Memory** - parse player's [**Memory**]() with `JSON.parse`. Even if the engine will prepare other global objects without comsuming your **cpu**, you have to take the cost of parsing your in-game **Memory**.
- **Evaluate script** - proportional to the *real computional resources* the script consumed.
- **Make operations** - a specific fixed **cpu** cost to **conduct** an **operation**. They are relatively large comparing to the cost of evaluating simple scripts (such as looping through an Array of 10000 elements).

<br />

## Evaluation

Game start running once you launch a server. A typical procedure of a game iteration consists of several processes:

- **Setup environment** - before evaluating their scripts, game engine setup specific lexical environment for each player. Because of the [visiability](https://github.com/mrlazy1708/Screeps2/wiki/Introduction#Visiability) rule, each players' environment varies and it has to be isolated.
- **Evaluate players' scripts** - when your code takes effect on in-game objects. It is worth mentioning that during the same **tick**, objects in your lexical environment won't change even if you call **operation**s on them. They are carried out after all players' scripts have been evaluated, which is explained in the [**operation**](#Operation) section.
- **Update and save game states** - saved in local storage.

<br />

## Visiability

The visibility of each player is not identical. You have full control of your own objects, but only have a limited access of other players'. Specifically, you have visibility of a certain area only if there are your objects in the same **room** (except you are using an **observer**).

<br />

## Random

There are several generative actions that requires randomness:

- **landscape**
- **object's id**

To obtain both randomness and reproducibility, we use a properly seeded [xorshift64+](https://en.wikipedia.org/wiki/Xorshift#xorshift+) Pseudo-Random Number Generator. The result is irrelevant to real time, determined only by in-game time and previous generation sequence. So everything is "predictable" once PRNG's seed and players' action are given.
