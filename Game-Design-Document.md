# Dungeons & Deceit GDD

[As of 09/18/2024]

# Introduction

[Dungeons & Deceit](https://impstudio2024.itch.io/dungeons-deceit) is a 2D tile-based game where the player attempts to escape a series of levels, fighting off the enemies that a Game Master (GM) spawns to destroy them.


## Inspirations / Analogues:

We intended to make our game a rougelike game. Hero Quest was another inspiration, although there are a few more games that are similar in hindsight:
 
* Dungeon Crawl Stone Stoup

* Desktop Dungeon

* Crypt of the Necrodancer

## Player Experience:

The player will navigate through tile-based levels in a turn-based manner, where they are free to search for the exit without danger, until the GM becomes angry and begins spawning enemies. 

The player has access to a few different weapon types that offer differing levels of range. We initially planned for health pickups to be a core element of the game, but were unable to implement them under the time constraint of the Game Jam.
 
A player can move / attack once per turn, and when their turn is over, the enemies take all of their turns at once. The player can also traverse holes placed throughout the levels and can use this to their advantage, as enemy mobs cannot do this and will fall into the holes, effectively killing them.

Platform: 
---------
This game can be run and built for Windows, Mac*, and HTML5

(* Requires Apple Developer Certificate for smooth package signing and execution process)


Development Software:
---------------------
Godot Game Engine for programming, building, and exporting the game

Genre:
------
Our game is a rougelike dungeon-crawler with rpg elements, although it does not currently contain a story.

(Single player, rougelike, dungeon-crawler)

Target Audience:
----------------
We did not have a target audience in mind at the time of development 
as this game was developed for Brackeys Game Jam 2024.2. This is something that can be expanded upon as we move to update and further polish the game.


# Concept


## Gameplay Overview:

 - The player controls a single character, and navigates them using the
   keyboard (WASD and arrow keys). They move in turns and seek the exit
   tile that will take them to the next level.

 - There are weapons strewn about in each level that offer the player different attack styles (ranged vs. melee), and there are holes that they can use to escape from enemies and lure them to their death.

- The levels are maze-like and have walls that guide the player through each level map. 

- The GM gets angry at predetermined amount of turns, which leads to the consistent and unending spawn of enemies.

## Theme Interpretation:

The theme of the game jam that we developed this game under was "Calm Before the Storm". 

With the theme in mind, we created a game that has a relatively calm preparation-phase that moves into chaos as the GM gets angry. Players must be able to weather the storm and plan their movements carefully in order to avoid being overwhelmed and overrun.

Once the jam rating is phase is over, we have the freedom to choose a different theme and change the game design as we see fit.

# Primary Mechanics:

## Movement:

Movement is THE primary mechanic of the game, as it is the main means of the player's interaction with the game, and is also the trigger for the other elements of the game (enemies and GM state).

Our movement is designed around a tile-based system, where the player moves between cells in a grid surrounded by walls that prevent the player from escaping the map. 

Enemies follow the same movement system as the player, minus the enemies's inability to traverse holes in the map the way the player can.

## Game Master States:

At the start of a level, the GM starts off in an idle state, until a predetermined move count is triggered, upon which the GM will begin spawning enemies at pre-placed spawner locations. 

The GM is displayed on the bottom-right corner of the screen and has animations that express the current GM state.


## Enemy State System:
The enemy state system is the next most important mechanic of our game as it determines the function of the enemies. The state machine is what programs the enemies to seek the player out in tile-based system as they are not aware of where the player is, until they enter line-of-sight*. 

When the player enters line-of-sight, the enemies will make their movements towards the player and form the backbone for our next core mechanic, combat.

(* Pending verification by state machine programmers)

## Combat:

Players can engage in combat with enemies in three different manners by picking weapons up off of the floor:
	
	* Unarmed (Single cell of reach)

	* Sword (3 cells of wide reach)

	* Bow (7 cells of long reach in front of the player)

	* Spear (3 cells of long reach, but deals 2 hearts of damage instead of 1)

A player attacks an enemy by making a movement while the enemy is in their reach, which is currently highlighted by a red square. Each attack does a predetermined amount of damage to the enemy's health on collision. The enemies attack the player in the same manner. Enemy health is displayed above their sprite.

A player has 6 hearts displayed on the upper-left corner of the screen to keep track of their health. Each hit does 1 damage, which means a player will die after being hit 6 times. Player death triggers a game over screen, which will be discussed below in the user experience section.

Enemies have differing health values depending on their type, which will be laid out in Secondary Mechanics.

## Escape Tiles:

Escape tiles are the final primary mechanic, and are placed for players to use to advance to the next level.


# Secondary Mechanics:

## Enemy Types:

As of our 1.0 release, we have three main enemy types:

	* Goblin (1HP)

	* Skeleton (2HP)

	* Dark Knight (4HP)

They all currently do the same amount of damage.

## Pickups:

While not fully implemented due to the time constraints of the jam, we do have working pickups for weapons.  A player picks a weapon up by moving into the same tile as the weapon, and can switch weapons by moving into another weapon's tile. The weapons are not persistent in any form of player inventory.

We do not have loot or health pickups either at this time.


# Assets:


## Art:

Our art is 2D and is of a fantasy medieval-style. We have a dark, yet warmer color palatte that adds
to the dungeon-crawling experience.

The tiles and walls of our dungeons are inspired by Hero Quest, and draw on the tabletop-like design nature of our game.


## Audio / SFX:

The audio of our game begins right at the tile screen with a melodic menu tune. If the player navigates to the credits screen, they are treated with a bard-like tune as the credits
crawl down the screen.

Our GM states have their own music tracks, and they were aligned with the jam theme in mind. When the GM is calm, the level music is calm, and when they move into the angry state, we have a faster-paced
upbeat tune.

We have SFX left over that also did not get implemented due to time shortages, and they are designed around the tabletop-like nature of our game, with sounds for critical hits and death revolving around
TTRPG dice.

## User Experience:

At the title screen and game over screen, the player uses the mouse cursor to interact with UI buttons.   
	
	Main Menu:
	
		* Play

		* Credits

		* Flee (Quit)

	Game Over:

		* Retry

		* Flee (Quit)

The menus of our game are designed to be simple, easy to read, and consistent with the theme of the rest of the game.

As mentioned above in the Primary Mechanics section, the player uses the keyboard (WASD and arrows) to play the game, and no other inputs are used at this time.


## [ THIS IS  IS A LIVING DOCUMENT. WE WILL MAKE UPDATES AS THE GAME DEVELOPMENT CONTINUES ]


