# UX Design Elements for Studio V3

## Event Initialization

* A “Start” block (at minimum) is required to initialize the event.
  * A “Start” node is necessary for an event to be recognized by the engine.
* Certain settings are required for initializing an event. These cannot be deleted.
* Initialization nodes can be reset.
* Two options for the event trigger condition block:
  * The Conditions block is integrated into the initialization block
  * The Conditions block follows the initialization block in the execution order
* It’s possible to have multiple “Start” blocks that activate under different conditions.
  * Example: maps with events that differ depending on day or night.

## Event Trigger Types

* Automatic event triggers use a global Interpreter. If the global Interpreter is running, the player is blocked.
* Parallel triggers use the event’s own Interpreter.
* We could add a “cinematic” type to make things more transparent for the Maker.

## Event Pages

* We’re keeping the concept of event pages as they’re essential for performance and organization reasons. However, we’re dropping the strict code logic, as it’s too limiting. The main goal is to avoid having too many nodes on a single screen and to encourage users to stay organized.
* ⚠️ Need to address how page prioritization works, especially if multiple triggers can happen at once. Which one should execute first?

## Event Control Flow

* The block and page processing logic needs to be transparent for users.
  * The interface should clearly reflect the processing order of blocks, as well as the possible paths at any given time. The ReactFlow library can help here with animations and custom connector styles between nodes—direction, dashes, arrows, colors, or icons.
  * Highlight available command paths when hovering over a command with the mouse.
* Create a “Go to” event command to navigate the timeline or move between pages. This would replace RPG Maker XP’s label system, which is unclear and too implicit.

## Event Categorization

* Add presets for categorizing events. For example, choosing the “Flying Creature” category to define an event as “Above Everything” and “Passes Through Everything.”
* Event type and event category are essentially the same idea.
* To start, offer fixed presets based on use cases (MVP).
* Later, allow users to create their own and provide advanced configuration options (Nice to Have).

## Event Commands

* Create a command for managing an event’s appearance. This command could be used at any point on the event’s timeline, such as during initialization.
* If a default appearance exists, and no changes are made, the default appearance remains applied to the event.
