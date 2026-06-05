# Event Triggers

Event triggers are blocks that start the execution of an event's instruction flow.
A trigger command has a single responsibility: defining the trigger type.
Associated conditions are managed separately, notably because they are optional.

## Trigger Types

Several trigger types are available:

* Key Action
* Contact
* Overlap
* Before Any Transition
* Called
* Runs in Parallel (formerly "Parallel Process" in RPG Maker XP)
* Cutscene (formerly "Autorun" in RPG Maker XP)

## Trigger Priorities

Each trigger has a priority.

### Priority Management

* There can never be gaps in the priority order.
* Priorities are automatically reordered when a priority is removed.
  * Example: if priority #3 is removed, priority #4 automatically becomes priority #3.
* The number of priorities is equal to the number of trigger commands present in the event.
* Priorities are identified only by a number.
* Priorities cannot be named or categorized.
* Priorities are sorted in ascending order.
* Priority #1 is the highest priority.

## Design

* Trigger nodes do not have an input port on the left side, making it clear that they always represent the beginning of an instruction flow.
* Trigger nodes include a component allowing users to define their priority order.

## RPG Maker XP Page Logic

The page system is preserved.

In Pokémon Studio, pages remain primarily useful for:

* Personal organization
* Performance reasons

Local switch logic is also preserved. However, it is no longer necessary to use multiple pages to manage the different phases of the same event.
To reduce the impact of migration and minimize disruption for users, RPG Maker XP pages are converted as-is into Pokémon Studio.
In Pokémon Studio, priorities are explicitly visible instead of relying on RPG Maker XP's implicit behavior.

As a result, pages are converted while preserving their priority order. In practice, this means reversing the current RPG Maker XP logic, where the last page has the highest priority.

### Move Route Edge Cases

Special attention must be given to projects relying on specific Move Route behaviors or edge cases.

## Event Appearance

An event initialization settings system will exist at the event level.
These settings allow creators to configure common event properties without having to add multiple dedicated nodes to every event.

Examples may include:

* Event graphic
* Direction
* Movement settings
* Animation flags
* Initial visibility

This reduces node clutter and keeps event graphs focused on gameplay logic.

## Examples of RPG Maker XP Conversion

### Example 1: Event with Multiple Pages

#### RPG Maker XP

Page 1:

* No condition
* Displays NPC dialogue

Page 2:

* Local Switch A enabled
* Displays different dialogue

Since Page 2 is the last page, it should has the highest priority. But since the page 1 has no condition, it will be ran first.

#### Pokémon Studio

The event is converted into two priorities:

Priority 1:

* No condition
* Displays NPC dialogue

Priority 2:

* Local Switch A enabled
* Displays different dialogue

The resulting behavior remains identical.

### Example 2: Parallel Process Event

#### RPG Maker XP

Page 1:

* Trigger: Parallel Process
* Repeatedly checks a variable

#### Pokémon Studio

Priority 1:

* Trigger: Runs in Parallel
* Contains the same instruction flow

The resulting behavior remains identical.

### Example 3: Autorun Event

#### RPG Maker XP

Page 1:

* Trigger: Autorun
* Plays a cutscene
* Activates a local switch at the end

Page 2:

* Trigger: Action Button
* NPC interaction

#### Pokémon Studio

Priority 1:

* Trigger: Cutscene
* Plays the cutscene
* Activates the local switch

Priority 2:

* Trigger: Key Action
* NPC interaction

The resulting behavior remains identical while making priorities explicit.
