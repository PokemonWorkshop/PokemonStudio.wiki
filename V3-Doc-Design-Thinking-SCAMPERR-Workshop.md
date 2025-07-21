# Design Thinking workshop with users - SCAMPERR method - Game Development Process Improvement

## Introduction

This document summarizes the results of an ideation workshop using the SCAMPER method to improve the event management system for game development. The workshop focused on enhancing the current workflow that involves Tiled for map creation, Studio for importing, and RPG Maker XP for event command management.

## Current Process

The existing workflow consists of three main steps:

1. Creating maps using Tiled
2. Importing maps into Studio
3. Managing event commands with RPG Maker XP  
    This process has been identified as functional but with significant room for improvement, particularly in reducing the need to switch between multiple applications and enhancing the event management capabilities.

## SCAMPER Analysis Results

### Substitute

- Replace RPG Maker XP with a dedicated event management utility within Studio
- Implement a "block" system for reusable command sequences (e.g., teleportation blocks)
- Create a more intuitive command organization with:
  - Alphabetical ordering
  - Most used commands section
  - Favorites system
  - Searchable index
- Maintain the familiar RPG Maker command button style but with improved organization

### Combine

- Link Tiled objects directly to events in Studio
- Integrate map preview capabilities within the event editor
- Add parameter lists for common operations (e.g., Pokémon generation) with script options
- Create prefabricated event blocks/templates that can be customized
- Implement easy navigation between Studio windows when referencing database objects
- Add move route previsualization
- Generate map captures (empty or in-game) using Studio executables

### Adapt

- Implement a node-based event system inspired by:
  - Unity
  - Unreal Engine
  - Forge Halo Infinite
  - Scratch
  - "Game Builder Garage" on Nintendo Switch
- Use directed node systems with improved UX compared to complex interfaces like Unreal Engine
- Create tree-like structures for complex conditional branches
- Allow template events by combining regular and common events
- Support multiple event tabs to avoid map navigation
- Implement virtualized lists to focus on the relevant context

### Modify

- Expand event activation conditions (e.g., quest completion)
- Add visual feedback for events (trainer eye sequence, range indicators)
- Implement event testing/preview with context
- Add move route previsualization with target cell definition
- Create shop previews with price overwriting
- Add new common event triggers:
  - Map attack usage
  - Map item usage
- Implement signal system for event activation
- Add a "return to map" command for events triggered in menus

### Put to other uses

- Store more than just booleans and numbers via a new variable type ($user_data)
- Recycle parts of the process to create new functionalities
- Consider alternative applications for promising ideas

### Eliminate

- Remove unused combat commands from RPG Maker XP
- Eliminate unnecessary database elements from RPG Maker XP
- Consolidate and simplify redundant commands
- Adapt terminology to be more Pokémon-specific
- Eventually phase out RPG Maker XP entirely

### Reverse & Rearrange

- Decouple event lists from maps to avoid storing events in already large map JSON files
- Consider alternative workflows (though the joke suggestion of "mapping in Studio, events in Tiled" was not seriously considered)
- Make switches and variables quickly accessible outside of events

## Key Improvement Suggestions

1. **Node-Based Event System**: Implement a visual, node-based approach to event creation that is more intuitive than the current linear system.
2. **Reusable Event Blocks**: Create a system of prefabricated, customizable event blocks to speed up development.
3. **Enhanced Testing Tools**: Add preview capabilities for events, move routes, and shops to reduce debugging time.
4. **Expanded Conditions**: Implement more flexible event activation conditions and triggers.
5. **Improved Navigation**: Reduce window switching with better integration between tools and contextual links.
6. **Pokémon-Specific Features**: Adapt the interface and terminology to be more relevant to Pokémon game development.
7. **Visual Feedback**: Add more visual indicators and helpers for event creation and testing.

## Conclusion

The SCAMPER workshop identified numerous opportunities to improve the game development workflow by integrating event management directly into Studio, implementing a node-based system, and adding quality-of-life features that would significantly enhance developer productivity. The ultimate goal is to create a more streamlined, intuitive, and powerful event management system that eliminates the need for RPG Maker XP while maintaining and expanding its useful functionality.
