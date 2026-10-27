# Functional requirements 
|ID|Requirement|
|-|-|
|RQ01|The system shall display a main menu with options to start a game, configure settings, and view player statistics or additional information.|
|RQ02|The system shall allow the player to change the interface language between English and Spanish.|
|RQ03|The system shall allow the player to change the game's window size or resolution.|
|RQ04|The system shall allow the player to enable, disable, or adjust the game's sound.|
|RQ05|The system shall allow the player to start a new game from the main menu.|
|RQ06|The system shall allow the bird to jump when the player presses the Spacebar, W, or Up Arrow key.|
|RQ07|The system shall detect collisions between the bird and obstacles and transition the game to the game-over state.|
|RQ08|The system shall save player statistics, such as scores and other relevant gameplay data, in a local database.|
|RQ09|The system shall retrieve and display previously saved player statistics.|
|RQ10|The system shall allow two or three players to play simultaneously in the same game session, with each player controlling an individual bird.|
|RQ11|The system shall assign a separate set of key bindings to each player, allowing all players to control their birds independently.|
|RQ12|The system shall detect collisions for each player's bird independently.|
|RQ13|When a bird collides with an obstacle, the system shall end that player's active run and display a game-over indication associated with that player, without interrupting the remaining players' gameplay.|
|RQ14|The system shall track each player's score and relevant gameplay statistics separately.|
|RQ15|The system shall display the results of the multiplayer session, including each player's score and final status.|

# Non - Functional requirements 
|ID|Requirement|
|-|-|
|RQ01|The system shall be developed in Java and managed using Maven.|
|RQ02|The system shall follow SOLID principles to promote maintainable, modular, and extensible code.|
|RQ03|The system shall store player statistics locally, without requiring an internet connection or cloud services.|
|RQ04|The system shall provide a responsive gameplay experience, processing player input without noticeable delays.|
|RQ05|The system shall provide a consistent interface in both English and Spanish.|
