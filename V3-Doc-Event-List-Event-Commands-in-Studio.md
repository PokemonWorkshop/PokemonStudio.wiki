# List of Event Commands in Studio

This document provides an overview of all event commands available in Pokémon Studio, organized by Category.

Each command is described using the following structure:

* Description and use
* Required and optional parameters
* Representation in the interface according to the established pattern:
  * How it appears in the visual scripting workspace (node)
  * How it appears in the edit form

Commands are prioritized using the [MoSCoW Prioritization method](https://github.com/PokemonWorkshop/PokemonStudio/wiki/V3-Doc-Moscow-Prioritization), which helps define the Minimum Viable Product (MVP).

The goal of this document is to facilitate the technical implementation of RPG Maker XP event commands as Pokémon Studio commands.

The MVP is to integrate existing RPG Maker XP commands to ensure project compatibility, while PSDK commands will be added based on priority (usage, relevance, and development cost), the dev team's availability, and update frequency.

## Command Categories

> [!NOTE]  
> 🚧 Work In Progress. This list will be updated and prioritized. In case of doubt on what will be implemented or not, please make sure to check the [Product Backlog](https://github.com/orgs/PokemonWorkshop/projects/1).

Commands are organized into logical categories, making it easier for users to find what they need in the list.

1. Messages – Commands related to displaying text and choices
2. Interactions - Commands related to player interactions
3. Control Flow – Commands controlling event logic flow, including conditions, loops, and script execution
4. Event Parameters – Commands that modify event properties, including appearance, movement, and behavior
5. Game Flow – Commands controlling game progression, like player teleportation, Game Over, or title screen
6. Battle – Commands related to initiating and managing battles
7. Database – Commands that manipulate game database entities such as items, money, and creatures
8. Audio Environment – Commands related to music, sound effects, and audio management
9. Visual Environment – Commands that change visual elements like screen effects, weather, or images
10. Interfaces – Commands for opening and controlling game menus and interfaces
11. Inventory - Commands for managing player inventory (items and money)
12. Saves - Commands for managing player saves
13. Quests ⏩ – Commands for managing quests using the PSDK system
14. Development - Commands for scripting

## List of Commands by Category

> [!NOTE]  
> 🚧 Work In Progress. This list will be updated and prioritized in the [issue #531](https://github.com/PokemonWorkshop/PokemonStudio/issues/531). In case of doubt on what will be implemented or not, please make sure to check the [Product Backlog](https://github.com/orgs/PokemonWorkshop/projects/1).

⏩ = arriving with PSDK, likely postponed to post Version 3.0
❓ = question or doubt to address

### Messages

1. Show a message – Displays text in a configurable message box
2. Narrator settings ⏩ – Sets the narrator when displaying a message
3. Additional options – Additional display options for messages
4. Show a choice – Displays a dropdown list of choices for the player with an optional message if needed for context
5. Ask the player for a number – Prompts the player to enter a number

### Interactions

1. Wait for key press – Waits for the player to press a specific key
2. Record key press – Records the key pressed by the player
3. Change a creature’s name ⏩ – Prompts the player to name a specified creature
4. Change a character’s name – Prompts the player to name a specified character (including the player)

### Flow Control Commands

1. Create a loop – Creates sections that allow replaying part of an event
2. Exit a loop – Exits a loop
3. Manage conditions – Creates conditional branches that execute based on fulfilled conditions
4. Go to – Moves to another point in this event
5. Wait for a set time – Pauses event execution for a certain time (in seconds)
6. Stop event execution – Stops an event’s execution and prevents it from finishing
7. Call an event – Calls another event

### Movement Commands

1. Change event opacity – Changes an event’s transparency
2. Change event parameters ⏩ – ADD ALL PARAMETERS listed on the Event Parameters page (currently managed in PSDK code)
3. Move an event – Controls event movement
4. Teleport event or player – Moves the player or an event to another location
5. Wait for move completion – Pauses event execution until other movements are complete
6. Erase event – Manages an event’s reappearance after execution

### Game Data

1. Manage variables – Configures available variables (booleans, numbers, text, etc.)
2. Manage local variables – Configures available local variables (booleans, numbers, text, etc.)
3. Manage the timer – Manages the game’s timer
4. Manage the Pokédex ⏩ – Enables or disables the Pokédex
5. Set active Pokédex ⏩ – Allows selection of Pokédex mode
6. Give badge ⏩ – Gives one or more badges to the player

### Battle

1. Start a trainer battle ⏩ – Starts a battle against a specified trainer, with various parameters
2. Start a wild encounter ⏩ – Starts a battle against a specified wild creature, with various parameters (from a group, random or not, or generated)
3. Start a scripted battle ⏩ – Starts a battle where certain events are scripted
4. Manage random encounters – Enables or disables wild encounters on the map
5. Change battle background – Changes the battle background

### Audio Environment

1. Change battle music – Changes the music played during battles
2. Change victory music – Changes the music played when the player wins a battle
3. Change background music – Changes the background music when the player moves around the map
4. Change background sound – Changes the background sound played continuously on the map
5. Play a musical effect – Plays a musical effect (ME), like a jingle
6. Play a sound effect – Plays a sound effect (SE)
7. Stop background music – Stops the background music, with possible fade out
8. Stop background sound – Stops the background sound
9. Stop musical effects – Stops all playing musical effects
10. Stop sound effects – Stops all sound effects, including creature cries
11. Memorize background sounds – Saves sounds currently playing for later restoration
12. Restore background sounds – Restores previously memorized sounds
13. Play a creature’s cry ⏩ – Plays a specified creature’s cry

### Visual Environment

1. Change screen tone – Adjusts the screen tone with multiple parameters
2. Flash screen – Displays a light flash on the screen with various parameters
3. Shake screen – Shakes the screen with various parameters
4. Change weather – Starts or changes the current weather effect
5. Manage map fog – Changes the fog displayed on the map
6. Manage map panorama – Changes the panorama displayed behind the map
7. Move camera – Scrolls the camera to another point on the map
8. Display an animation – Plays an animation on the map or a specific event
9. Display an emotion ⏩ – Shows an emotion on the player or a specified event
10. Display an image – Shows an image on the screen
11. Animate an image – Animates an existing image
12. Erase an image – Erases an existing image from the screen

### Interfaces

1. Open a scene – Launches a specific scene or menu in the game
2. Open the shop – Opens the shop interface to buy or sell items
3. Open a custom scene ⏩ – Launches a scene not native to PSDK
4. Manage access to the main menu – Controls whether the player can access the main menu
5. Trigger Game Over – Starts the Game Over scene, returning the player to the title screen
6. Return to title screen – Returns the player to the title screen

### Inventory

1. Manage items – Modifies the player’s inventory by adding or removing items (classic + add/give/pick_item)
2. Manage money – Modifies the player’s money by adding or removing currency

### Save

1. Manage access to the save menu – Controls whether the player can access the save menu
2. Enable autosave ⏩ – Manages autosave activation
3. Force autosave ⏩ - Force autosave if the autosave option is enabled (or not if the maker want to force it)

### Quests

1. Start a quest ⏩ – Starts a quest (integrates check_up_signal command at exit)
2. Display a hidden objective ⏩ – Shows a hidden objective for a specific quest to the player
3. Validate quest objectives ⏩ – Validates one or more objectives of a quest
4. Check quest completion ⏩ – Checks and validates quest completion
5. Distribute quest rewards (validate completion + announce completion) ⏩ – Validates quest completion, distributes rewards, and announces quest end

### Scripting

1. Insert a script – Inserts custom Ruby script
