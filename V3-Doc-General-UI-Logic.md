# General UI Logic Chosen for the Design

## Visual Scripting with Node Logic

We’ve chosen a visual scripting system based on nodes.
This offers better ergonomics and allows us to align with industry-standard tools.
Unlike systems found in Unreal Engine and Unity, we’ll need to maintain a high level of simplicity so users aren’t overwhelmed by unnecessary complexity.

## Free Layout on a Board

Nodes will be freely arranged on a workspace, similar to tools like Miro or FigJam.

Visually overlapping two nodes will not be allowed for clarity reasons. **ReactFlow already manages this.**

## Grid-Based Node Placement with Snap

To make organization easier, nodes will snap to a grid.
The grid size is still to be defined but will definitely be a multiple of 4 px.

## Node Placement and Movement

Nodes can be placed on the workspace by drag & drop from a command list called the “Command Library.”

Once on the workspace, nodes can be rearranged to organize the order of command processing within the event.

## Icons and Categories

Each command will be identified by a unique icon, as will its category.
Commands will be categorized using a tag/label system to make searching easier when creating an event.

A badge-type component will combine color and icon to differentiate these categories, so there’s not just one distinguishing element, which also improves accessibility.

## Orphaned Nodes and Comments

Adding a command via drag & drop onto an empty area of the workspace (without generating a parent/child link) will create what we call an “orphaned node.”

These orphaned nodes won’t be interpreted by Pokémon SDK, as they exist for drafts or preparation purposes.
They should be clearly identifiable on the workspace, for example, with a broken-link icon.

Whether comments should be considered orphaned nodes is still up for discussion. In any case, we don’t want to simply copy Figma’s comment system, which has some usability issues.
