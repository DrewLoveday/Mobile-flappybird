
# Flappy Bird Replica (Unity & C#)

A complete replication of the game Flappy Bird, Built within Unity using c#. This project focuses on responsive 2D physics, game state management, world generation and clean object-oriented design.

# Preview

https://github.com/user-attachments/assets/8f842f3a-4694-452d-b0a4-603b6a58a9c3

## Key Technical Features

* **2D physics and Input Handling**: Gravity scaling with Unity's in built Rigidbody2D system for consistency of movement across varying frame rates.
* **Procedural Obstacles**: Automated Obstacle spawner with randomized vertical gaps, and timed cleanup to enhance efficiency and reduce clog up of unnecessary objects.
* **Game state and UI**: Through the use of "Enums" Game states are easily transferable, prioritizing efficiency on gameplay and smoothness between layers.

## Tech

* **Engine**: Unity 6.3 LTS (6000.3.13f1).
* **Language**: c#.
* **Version Control**: Git & GitHub.
* **Platform**: Mobile.

## Project scripts and structure

* **Audio Manager**: Handles Audio Systems for when functions are triggered, specified audio selection is fixated here.
* **Canvas Controller**: Alters UI to fit specified phone resolution to fit all phones.
* **Game Manager**: Handles the connection between all scripts with the majority of references between the game and scripts. 
* **Game State**: Which game state the player is in.
* **Ground Scroller**: Creates the illusion of the ground moving when the pipes pass.
* **Pipe Controller**: Allowance of the pipes movement.
* **Pipe Spawner**: Handles spawning, deletion and vertical randomness of pipe prefab.
* **Player Controller** Handles everything within the player. Movement, rotation, death, Collision, tapping etc.
* **Score Zone**: Handles Score Zone and the refers to the increment of Score.

# How to Run
## Desktop

1. Clone Repository
2. Open Unity Hub, click Add and select the cloned folder.
3. Open Assets - Scenes - MainScene.unity.
4. Make sure the application is set to Android. (*going into Build profiles and setting it to Android*)
5. Click play in the editor.

