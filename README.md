# MoonGame
Collaborative Project

Link to Github Repo: https://github.com/isyvanenko/To-The-Moon

Link to Project Build : https://ucreative-my.sharepoint.com/:u:/g/personal/2106125_students_ucreative_ac_uk/IQCIhUeRTjc_TLLhgTbI2gkRAXzZ3D9HedgXLwo7Nnusmkw?e=7GlUPw

I attended To The Moon Hackathon in a team of 5 and will be using this as my collaborative project for this Unit. We had a balanced team of one Game Artist, two Game Designers and two Game Developers which I think was a good simulation of real life team environments within Game Development, and an opportunity to work with other specialists. The project was completed over 2 days and 1 night whic was a real test of our focus, technical skills and ability to collaborate.

Due to technical issues with hotel wifi I had to use a colleagues spare laptop to work on the project. This meant my commits did not come under my name. I have tried my best to select my commits however it is difficult to discern who was responsible for the branch merges. This is a log of my contributions:

- b149907 collectible spawn manager system
- bdf0dee spawn manager system
- a4c604a Merge branch 'Collectible'
- 0f42e4d (origin/Main-Menu) The main menu
- 25e1831 (origin/PauseMenu) Created pause menu
- 073c63b (origin/Audio) background music and true first person (vicky)

## UI Systems and Menu Logic

I was responsible for creating the game’s main menu, pause menu, and death menu using Unreal Engine’s UMG system. This involved building Widget Blueprints for each menu and adding and removing them from the player’s viewport based on the current game state.

I implemented button logic for starting the game, resuming play, restarting the level, and exiting the application. I also managed switching between gameplay and UI input modes and controlled mouse cursor visibility so the player could interact with menus correctly. The pause menu required gameplay to be frozen while still allowing the UI to function.

The UI logic and visual layout were kept separate to support collaboration. Once the core functionality was complete, my collaborator adjusted the layout and added visual assets. This allowed us to iterate on the menu design based on feedback without needing to rework the underlying logic.

![Menus GIF](assets/moon-game-menus.gif)

*Figure 1. Working Game Menus, visuals not by me*


## Audio Implementation

I selected and implemented the background music for the level to support the game’s humour and goofiness. The music was added as a looping ambient sound that plays during gameplay.

Due to the short development time, audio was kept minimal. With more time, I would add event-based sound effects such as footsteps, enemy sounds, and metallic interaction audio for the spaceship environment. These additions would improve player feedback and immersion.



## First-Person Camera Conversion

I converted the default third-person character setup into a true first-person camera. Unlike a simple camera swap, this approach allows the player to see their own legs and feet, making the character feel more physically present in the world.

This required repositioning the camera within the character and adjusting the character mesh so it displayed correctly from a first-person view. Player movement and camera controls were kept responsive. This change was made after feedback that a first-person perspective would better suit the game’s design and increase immersion.

## Dynamic Random Item Spawning System

To increase variety and replayability, I created a random item spawning system using Unreal Engine 5 Blueprints. This system ensures that collectible items appear in different locations each time the game is played, while preventing items from spawning in the same place twice.

The system uses BP_ItemSpawnPoint actors placed throughout the level to mark possible spawn locations. These use billboard components so they are easy to see and adjust in the editor, allowing collaborators to place them alongside their level assets. More spawn points were placed than items, which creates variation without needing procedural level generation.

The spawning logic is controlled by BP_ItemSpawnerManager, which runs when the level starts. It gathers all spawn points, checks that there are enough available locations, and adjusts the number of items if needed to avoid errors.

To choose spawn locations, I implemented a shuffle-based random selection. This randomises the list of spawn points so each one has an equal chance of being chosen and can only be selected once per session. This avoids repeated or biased results.

Once the locations are chosen, the system spawns collectible items at those points. These items use collision overlap events to trigger pickups, making the system event-driven and directly linked to player movement and interaction.

The system was designed to be flexible and easy to extend. Key values such as item count and item type are exposed, allowing changes without editing logic. The structure also supports future features such as multiple item types or different spawn rules.

![Spawn Manager GIF](assets/moon-game-spawn-system.gif)

*Figure 2. Spawn System*

## Feedback

We received feeedback, mainly from the event organisers, throughout development which really helped our team stay on track and complete the prototype. I think the most useful feedback came from our initial idea pitch, we had a quick brainstorm with lots of ideas and the event organisers helped us narrow down what is possible within our time limit.

## Collaboration

This project was developed collaboratively, and art and design assets created by other team members were fully integrated into the game. My systems were built to support iteration, allowing visual and layout changes based on feedback without breaking functionality.

The game includes player-driven interaction through movement, camera control, and item collection. Several event-driven systems are used, including UI updates, item pickup triggers, and level start logic. Audio and UI elements are fully integrated into gameplay, and collaborator contributions are clearly visible in both presentation and level design.

Considering the very limited development time of one night and one and a half days, I think the project was very successful and I enjoyed working in a team of 5. Everyone did their part which made development faster and easier. I also enjoyed the strict time limit as it really pushed my skills and my ability to focus. 

## Outcome

[![Gameplay demo](https://img.youtube.com/vi/mxwA9i9-hys/0.jpg)](https://youtu.be/mxwA9i9-hys)

Link: https://youtu.be/mxwA9i9-hys

*Figure 3. Final Outcome*





### Declared Assets:

Humor Comic Silly Background Music | Royalty-free Music (s.d.) At: https://pixabay.com/music/sneaky-humor-comic-silly-background-music-373168/ (Accessed  03/01/2026).

Chat GPT: used for summarising contributions concisely



