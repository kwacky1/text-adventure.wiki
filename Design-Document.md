# Function definitions

## the-wanderers\scripts\game.js:

### function playTurn()

Starts the new turn
- moves the events from the last turn to the events history
- checks all the character attributes see [updateParty()](#function-updateparty)
- if there are no characters left in the party the game ends
- creates a random number and calls [getEvent()](#function=getevent)
- updates the party inventory
- displays the Play Turn button

### function updateParty()

Iterates through each character and checks:
- hunger [checkHunger()](#checkhunger)
  - checks positive and negative traits
  - makes sure values are within bounds
  - if the character is sick or infected
    - 10% chance to decrease morale
    - 10% chance to lose 1 health
  - if the character is infected
    - 10% chance of angry message
    - 10% of random new traits (feeling strange)
  = if morale is less than 0 the character leaves the party
- else, dies of hunger
- updates interactions

### function checkNegTraitEvents(character)

Checks the effects of negative traits for a character

- hungry, every second turn reduce hunger by 0.5
- hypochondriac, 10% chance of using medical item with no benefit
= depressed, 10% chance of -1 morale
  - can't go above good
- clumsy, 10% chance of -1 health

### function checkPosTraitEvents(character)

Checks the effects of positive traits

- resilient, 10% chance of +1 health
- satiated, every second turn hunger goes up 0.5
- scavenger, 10% chance of finding food
- optimistic, 10% chance of +1 morale
  - can't go below bad

call [createCharacterForm()](#createcharacterform)

export [playTurn()](#playturn)

## the-wanderers\scripts\helpers.js:


Declares the food, medical, posTraits, negTraits, and relationships arrays

### function setGameParty(gameParty)

Creates the gameParty context which holds the character information

### function getEvent(chance)

Decides what events happen based on the value provided

A random fallback non-event is chosen

For a single character
- 20% find a friend
- 10% encounter an enemy
- 40% find an item
- 0% second item
- 5% illness
- 5% mini event
- 20% non-event

Two characters
- 15% find a friend
- 15% encounter an enemy
- 45% find an item
- 5% second item
- 5% illness
- 5% mini event
- 10% non-event

Three characters
- 10% find a friend
- 20% encounter an enemy
- 50% find an item
- 10% second item
- 5% illness
- 5% mini event

Four characters
- 0% find a friend
- 20% encounter an enemy
- 55% find an item
- 15% second item
- 5% illness
- 5% mini event

Sends the event to [addEvent()](#addevent)

### function updateRelationships() 

Updates the UI to show the current relationships

### function foundFriend() 

Displays the buttons to accept or decline a new party member

Hides the Play Turn button

Accept
- Morale +1 for all current characts
- Calls [addPlayer()](#addplayer)
- removes the buttons
- shows the Play Turn button

Decline
- removes the buttons
- shows the Play Turn button

### function checkDeathEffects(character)

When a character dies check the relationships of the other characters and set morale accordingly

- family, -3 morale
- friends, -2 morale
- acquaintances, -1 morale
- strangers, no effect
- cold, +1 morale

### function foundEnemy()

Creates an array of enemy types

- Zombie

Chooses a random number of enemies between 1 and the number of characters

Creates an array of enemies with

- random enemy type
- random hit points between 4 and 8 (maybe this could change with different enemy types)
- random morale between 0 and 10
- attack, 1

Creates an array of characters

- name
- health
- morale
- attack, based on weapon
  - fighter, +1
  - clumsy, -1

#### function handleTurn(index)

This function handles the turn based logic

- update the player hp if any health items have been used

##### enemy's turn
  - create enemy attacks button
  - select a random target
  - attack, -1 hp
    - vulnerable, -1 hp
  - 5% chance of infection

If the character dies they are removed from the party
- if infected, they are created as zombie
  - hp, between 4 and 8
  - morale, random between 0 and 10
  - attack, based on the weapon they were holding at the time

If all players are defeated [start the next turn](#playturn), which will end the game

update all the stats, remove the attack button, and start the next combat round

##### player's turn

- if player is sick, show unable to battle button, start next combat round
- shows an attack button for each enemy
- determine critical hits
  - 10% if morale good
  - 20% if morale excellent
- determine critical misses
  - 10% if morale bad
  - 20% if morale terrible

Attack
- fighter, 50% second attack
- critical hit, damage +1
- critical miss, damage = 0
- enemy defeated
  - remove from the combat array
  - defeated by scavenger, finds a random food

if all enemies defeated show play turn button, exit combat loop

### function foundWeapon(who, id)

choose an random weapon, offer the weapon to each character

### function addWeaponChoiceButton(weaponDiv, character, weaponType, id, from = 'found')

determine who has a weapon that needs replacing and whether that weapon was found or is from another character

### function offerWeapon(oldWeapon, newWeapon, id, character, button, weaponDiv, from)

if the weapon is better then your current weapon, display the weapon choice button

### function foundMedical(who)

choose a random medical item, add to inventory, update the medical dropdowns

### function foundFood(who) {

choose a random food item, add to inventory, update the food dropdowns

### function addItemToInventory(itemType)

Add items to the party inventory 

### function updateStatBars(character)

#### function getBackgroundColor(percentage) {

set background to relevant colour

- less than 30%, red
- less than 60%, yellow
- green

### function addEvent(eventText, style = "default") {

move the current event to the event history
display the event

### async function addPlayer()

### function getName(data)

grab the first name from the api response

### function handleSelection(event, items, updateCharacterAttributes)

Handle dropdown events

- Interaction
  - 50%, not interested
  - 25%, happy to chat, +1 relationship
  - 25%, feeling down
- Food/Medical
  - grab the item details
  - update the player
  - remove the item from the inventory

### function clearAndPopulateOptions(selectElement, character, items, itemType, defaultOptionText) {
### function updateButtons(itemType, items, defaultOptionText, updateCharacterAttributes) {

functions to populate the food, medical, and interactions dropdowns

### function updateFoodAttributes(character, foodItem)

increase (decrease) hunger by food item value
- satiated, +0.5
- dessert, morale +1
- hungry, ration or snack, no effect

### function updateMedicalAttributes(character, medicalItem)

increase health by medical item value

- medicine
  - 10% chance of curing infection
  - second 20% chance of curing illness
- first aid kit
  - 20% chance of curing infection
  - second 30% chance of curing illness

### function updateInteractionAttributes(character, interactionItem)

displays the interaction event

### function updateFoodButtons()
### function updateMedicalButtons()
### function updateInteractionButtons()

calls updateButtons() to handle the relevant event

### async function createCharacterForm()

displays the character creation form

### async function startGame()

Creates a new party and starts the game
