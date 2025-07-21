# Research on event management in RPG Maker XP

## Study Objective

This study was necessary to address several issues related to the use and features of the event management system in RPG Maker XP.
Several workshops were conducted with users and the development team.

The main questions this study aimed to address include:

* How can we improve the user experience (UX) of the event management interface?
* What are the current limitations of the event management system and how can they be solved?
* How can the system be made more flexible and accessible for developers?
* This research will inform decisions on how to improve the RPG Maker XP event management system to better meet user needs and enhance overall efficiency.

## Key Takeaways

* Improvements are needed for the **condition box**, to simplify it while making it more flexible.
* The concept of event triggers needs to be expanded to prevent misuse of events for triggering scenarios.
* Parameters that are currently hard-coded or implicit, such as those controlling particles, shadows, visibility, and appearance (among others), could be integrated into a more comprehensive event parameter management system. The main advantage is to reduce user dependency on code.
* Event names are crucial and used in various systems, but there is a need for unique identifiers per map.
* A database is necessary to manage character appearances and references.
* Message customization should be more flexible and clearer, with an editor that allows better handling of different formatting options. Users would no longer edit raw text, but rather a cleaner version:
  * Speaker fields could have dedicated input boxes
  * Color and standard formatting could be managed via WYSIWYG/rich text editor

## Open Questions

### How will the new trigger system be integrated with existing events?

Understanding the integration will ensure a smooth transition and compatibility with current projects.

### What specific UX changes are most requested by users for the condition box?

Direct user feedback will guide the redesign process to meet actual user needs.

### How will unique event identifiers be managed across different maps and projects?

Ensuring a robust identifier management system will prevent conflicts and improve system reliability.

### What additional features should be included in the character database?

Identifying necessary features will ensure the database meets all user requirements.
