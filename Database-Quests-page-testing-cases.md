# Database quests page testing cases

This page lists the test cases to be performed to validate the non-regression of the features related to the Quests page of the Database on Pokémon Studio.

## Features to Test

- [ ] Search for a quest
- [ ] Create a new quest
- [ ] Delete a quest
- [ ] Manage the quest name
- [ ] Manage the quest category
- [ ] Manage the quest description
- [ ] Add an goal
- [ ] Import goals
- [ ] Edit a goal
- [ ] Delete a goal
- [ ] Delete all goals
- [ ] Reorder the goals list
- [ ] Add an earning
- [ ] Import earnings
- [ ] Edit an earnings
- [ ] Delete an earning
- [ ] Delete all earnings

## Main Actions

### Search for a Quest

- GIVEN that I want to search for a quest in the main dropdown list
- WHEN I enter text
- AND I search for a quest by its unique identifier "quest_X"
- OR I search for a quest by its name
- THEN the list displays the content matching my search

### Create a New Quest

- GIVEN that I want to create a new quest
- WHEN I click on the blue "New Quest" button at the top of the page
- AND I provide a name for the quest
- AND I choose the quest category (optional)
- AND I provide a description for the quest (optional)
- AND I confirm the form by clicking "Add Quest"
- THEN the quest is created with the information I provided

### Delete a Quest

- GIVEN that I want to delete a quest
- WHEN I click on the red "Delete this quest" button in the "Delete" section of the page
- AND I confirm by clicking on the red "Delete" button
- THEN the quest is removed from the list

## General Information Section

### Manage the Quest Name

- GIVEN that I want to provide a name for a quest
- WHEN I click on the general information section
- AND I modify the quest name
- AND I click outside the edit modal to confirm the change
- THEN the quest name is successfully updated

### Manage the Quest Category

- GIVEN that I want to manage the category of a quest
- WHEN I click on the general information section
- AND I change the quest category using the dropdown list
- AND I click outside the edit modal to confirm the change
- THEN the quest category is successfully updated

### Manage the Quest Description

- GIVEN that I want to provide a description for a quest
- WHEN I click on the general information section
- AND I modify the quest description
- AND I click outside the edit modal to confirm the change
- THEN the quest description is successfully updated

## goals Section

### Add a goal

- GIVEN that I want to add a new goal to a quest
- WHEN I click on the "Add goal" button in the "goals" section of the page
- AND I select the goal type
- AND I fill in the form fields
- AND I confirm the form by clicking "Add goal"
- THEN the goal is successfully added to the quest

### Edit a goal

- GIVEN that I want to modify a goal of a quest
- WHEN I click on the blue button with the pencil icon
- AND I change the goal type
- AND I fill in the required new information
- AND I click outside the edit modal to confirm the change
- THEN the goal is successfully updated

### Import goals

- GIVEN that I want to import goals from another quest
- WHEN I click on the "Import goals" button in the "goals" section of the page
- AND I select a quest from the "Import goals from" dropdown list
- AND I enable the "Replace goals" toggle (optional)
- AND I confirm the form by clicking "Import"
- THEN the goals are successfully imported as expected

### Delete a goal

- GIVEN that I want to delete a goal from a quest
- WHEN I click on the red button with the trash icon in the "goals" section of the page
- THEN the goal is successfully deleted

### Delete All goals

- GIVEN that I want to delete all goals from a quest
- WHEN I click on the "Delete All" button in the "goals" section of the page
- AND I confirm by clicking on the red "Delete" button
- THEN all goals are successfully deleted

### Reorder the goals List

- GIVEN that I want to reorder the goals list of a quest
- WHEN I click and hold the left mouse button on the move icon "="
- AND I drag the goal to a new position while holding the left mouse button
- AND I release the left mouse button
- THEN the goals are successfully reordered

## Earnings Section

### Add a Earning

- GIVEN that I want to add a new earning to a quest
- WHEN I click on the "Add Earning" button in the "Earnings" section of the page
- AND I select the earning type
- AND I fill in the form fields
- AND I confirm the form by clicking "Add Earning"
- THEN the earning is successfully added to the quest

### Edit a Earning

- GIVEN that I want to modify a earning of a quest
- WHEN I click on the blue button with the pencil icon
- AND I change the earning type
- AND I fill in the required new information
- AND I click outside the edit modal to confirm the change
- THEN the earning is successfully updated

### Import Earnings

- GIVEN that I want to import earnings from another quest
- WHEN I click on the "Import Earnings" button in the "Earnings" section of the page
- AND I select a quest from the "Import earnings from" dropdown list
- AND I enable the "Replace earnings" toggle (optional)
- AND I confirm the form by clicking "Import"
- THEN the earnings are successfully imported as expected

### Delete an Earning

- GIVEN that I want to delete an earning from a quest
- WHEN I click on the red button with the trash icon in the "Earnings" section of the page
- THEN the earning is successfully deleted

### Delete All Earnings

- GIVEN that I want to delete all earnings from a quest
- WHEN I click on the "Delete All" button in the "Earnings" section of the page
- AND I confirm by clicking on the red "Delete" button
- THEN all earnings are successfully deleted
