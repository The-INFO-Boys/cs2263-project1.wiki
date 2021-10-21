Welcome to the cs2263-project1 wiki!

# Charter
## Project
Summary: CS2263-project1 has the task of creating a digital version of the board game Acquire
### The minimum goals for said project will be as follows:

* At least two people can play the game.
* A game must be able to be saved to a file and loaded form a file at runtime.
* The game must correctly process a player's turn.
* The game must correctly handle merges.
* The game must correctly handle stocks and banking.
* Most game logic must be implemented.
* Must have a GUI
* The underlying system must have at a minimum 3 separate instances of design patterns (each of a different type) as discussed within the class

## Team Roles 
* Robert Helmes - Team Leader, UI Build 
* David Lape - Git, Release 
* Fernadno Larios - Development

Each group member will be responsible in ensuring the other groups' member fulfill assigned tasks using certain due dates and through frequent meetings seeing the progress of other members

## Communication Methods

* Meetings will be held on a case to case basis decided by the group members per meeting
* Meetings will be held every Thursday and Saturday
* To ensure equal participation in meetings each member will be required to give their opinions on each subject
* Design decisions that cannot wait until an upcoming meeting will be put in our teams Discord which will then be decided on by every member to ensure a consensus is reached
* Per week that new tasks are required they will be assigned during that weeks meeting, equally dispersed amongst team members based on preferences
* When team member disagree on an issue, each team member will explain their though behind said issue and then voted on by the team, if after multiple attempts the team has not agreed, then the majority will rule

# System Analysis

## Use Cases

1.Play Tile
* Assuming actor has 6 tiles

| Actor  | System  |
|---|---|
| 1. Selects a tile to play  |   |
|   |  2. The system checks for adjacent tiles. If no adjacent tile is present, continue to Step 8, if a tile is adjacent, continue to Step 3.|
|   | 3. If the adjacent tile is not part of a hotel and a hotel is available, found a new hotel, if a hotel is not available return to step 1 with an error. If it is part of a current hotel, continue to Step 6.|
| 4.Choose a hotel to found. |   |
|   | 5. System creates the hotel consisting of adjacent tile and placed tile, give player 1 free share of the new hotel, continue to step 7 |
|   | 6. If tile is adjacent to an already existing hotel, check if merge will occur, if there is no merge add tile to existing hotel.|
|7. End tile placement phase|   |

2.Merge Hotels

|Actor|System|
|---|---|
|   |1.If placed tile is adjacent to two or more hotels, begin merge.|
|   |2.The system checks which hotel is larger, the largest hotel acquires the smaller ones, continue to Step 5. If the hotels are the same size continue to Step 3.   |
|3. Merging Player: Choose which hotel will be acquired.|   |
|   |4.System merges the hotels according to the user's decision.   |
|   |5.System determines primary and secondary shareholders of acquired hotel. If a tie occurs for the primary shareholder, continue to step 6, if not continue to Step 7.   |
|   |6. System adds up the bonus for primary and secondary shareholders and split evenly to the nearest $100 to the two players tied for primary shareholder, continue to Step 9.   |
|   |7. If a tie occurs for the secondary shareholder, the system splits the bonus for the secondary shareholder between tied players and pay the primary the normal amount, continue to Step 9, if not continue to Step 8.   |
|   |8. System pays the primary and secondary shareholders according to bonus on the reference sheet, continue to Step 9.   |
|9. Each Player: Hold, sell, or trade stocks of the acquired hotel.   |   |
|10. If player chose to sell: enter number of stocks to sell   |   |
|   |11. System gives player cash per stock they sold according to the reference sheet. If player, has no more stocks continue to step 14, if not  return to step 9   |
|12. If player chose to trade: enter number of stocks to trade   |   |
|   |13. if stock is available give player 1 stock per 2 stock traded, if stock is unavailable return to step 12 with error. If player, has no more stocks continue to step 14, if not return to step 9   |
|13. If player chose to hold, continue to step 14   |   |
|14. End Merge Phase  |   |

3. Buy Stock

| Actor | System|
|---|---|
|1. Choose to buy stock |   |
|   |2. System checks to see if hotel is present, if not continue to step 9 with error|
|   |3. If there are hotels, the system displays a list of active hotels that have stock to buy.|
|4. Choose an active hotel to buy up to 3 stock in.|   |
|   |5. System checks to see if number of stocks is available to purchase, if not, return to step 4 with error|
|   |6. System checks to see if player has purchased 3 stock this turn already. If so, continue to Step 9 with error.|
|   | 7.System checks to see if player has enough money to purchase chosen stocks. If not, return to Step 4 with error.|
|   | 8. System subtracts stock price per stock from player and give player the stock purchased, return to Step 4.|
|9. End Buy Stock Phase|   |

4. Save

| Actor | System |
|---|---|
|1.Choose to save game|   |
|   | 2. System requests a save file location.|
|3. Provide a location to save the file|   |
|   | 4. System puts all objects into a readable file and saves file in specified location, if not successful return to step 3 with error|
|5. End Save Phase|   |

5. Load

| Actor | System|
|---|---|
|1.Choose to load game|   |
|   |2. System requests a file location to load from.|
|3. Provide a location of file|   |
|   |4. System retrieves all objects from file and updates current game, if not successful return to step 3|
|5. End Save Phase|   |

## Use Case Diagram

![Use Case Diagram](Images/UseCaseDiagram.png "Use Case Diagram")

## Conceptual Design

![Class Diagram](Images/ClassDiagram.png "Use Case Diagram")

# Acceptance Tests

1. Play Tile

**GIVEN**: The player has six tiles  
**WHEN**: The player plays a tile  
**BUT**: It has no adjacent tiles  
**THEN**: The system adds the tile to the board  

**GIVEN**: The player has six tiles  
**WHEN**: The player plays a tile  
**AND**: The tile is adjacent to another tile  
**BUT**: The tile isn't an active hotel  
**AND**: A hotel is available to be founded  
**THEN**: The system prompts the user to create a hotel

**GIVEN**: The player has six tiles  
**WHEN**: The player plays a tile  
**AND**: The tile is adjacent to another tile  
**BUT**: The tile isn't an active hotel  
**AND**: A hotel is not available to be founded  
**THEN**: The system prompts the user that a hotel cannot be created

**GIVEN**: The player has six tiles  
**WHEN**: The player plays a tile  
**AND**: The tile is adjacent to an active hotel  
**THEN**: Add tile to active hotel chain

**GIVEN**: The player has six tiles  
**WHEN**: The player plays a tile  
**AND**: The tile is adjacent to two active hotels  
**THEN**: Merge the active hotels

2.Merge Hotels

**GIVEN**: A merge occurred between two hotels  
**WHEN**: The hotels are the same size  
**THEN**: The player selects which hotel is acquired by the other  

**GIVEN**: A merge occurred between two hotels  
**WHEN**: A primary and secondary shareholder are determined  
**THEN**: Give primary bonus to the primary shareholder and the secondary bonus to the secondary shareholder

**GIVEN**: A merge occurred between two hotels  
**WHEN**: A tie for primary shareholder is determined  
**THEN**: Add the primary and secondary shareholder bonus together and divide it amongst tied players

**GIVEN**: A merge occurred between two hotels  
**WHEN**: A primary shareholder is determined  
**BUT**: A tie for secondary shareholder is determined  
**THEN**: Give the primary shareholder bonus to the primary shareholder and split the secondary shareholder bonus between tied secondary shareholder players

**GIVEN**: A merge occurred between two hotels  
**WHEN**: A player has shares with acquired hotel  
**AND**: The player chooses to sell the stocks  
**THEN**: The player gets money per stock they choose to sell

**GIVEN**: A merge occurred between two hotels  
**WHEN**: A player has shares with acquired hotel  
**AND**: The player chooses to trade the stocks  
**THEN**: The player gets 1 stock per 2 stocks they choose to trade

**GIVEN**: A merge occurred between two hotels  
**WHEN**: A player has shares with acquired hotel  
**AND**: The player chooses to hold the stocks  
**THEN**: The player keeps the stocks they chose to keep

3. Buy Stock

**GIVEN**: The player chooses to buy stock  
**WHEN**: A hotel is not present  
**THEN**: The player cannot buy stocks

**GIVEN**: The player chooses to buy stock  
**WHEN**: Stocks are available to buy  
**AND**: The player decides to buy three stock of a hotel  
**THEN**: They lose the cost per stock of what stock they decided to buy

**GIVEN**: The player chooses to buy stock  
**WHEN**: Stocks are available to buy  
**AND**: The player decides to buy three stock of a hotel  
**BUT**: Only two stocks are available  
**THEN**: They are unable to purchase the stocks

**GIVEN**: The player chooses to buy stock  
**WHEN**: Stocks are available to buy  
**AND**: The player decides to buy three stock of a hotel  
**BUT**: They have already bought two stock this turn  
**THEN**: They are unable to purchase the stock  

**GIVEN**: The player chooses to buy stock  
**WHEN**: Stocks are available to buy  
**AND**: The player decides to buy three stock of a hotel  
**BUT**: The player does not have enough money to buy three stocks  
**THEN**: They are unable to purchase the stock

4. Save

**GIVEN**: The player chooses to save the game  
**WHEN**: A file location is provided  
**THEN**: The system stores the game in a file and stores it at said location

**GIVEN**: The player chooses to save the game  
**WHEN**: A file location is provided
**BUT**: Saving is unsuccessful  
**THEN**: The system returns an error that it could not be saved

5. Load

**GIVEN**: The player chooses to load a game  
**WHEN**: A file location is provided  
**THEN**: The system loads the provided file and updates the game based on said file

**GIVEN**: The player chooses to load a game  
**WHEN**: A file location is provided  
**BUT**: Loading the file was unsuccessful  
**THEN**: The system returns an error that it could not be loaded