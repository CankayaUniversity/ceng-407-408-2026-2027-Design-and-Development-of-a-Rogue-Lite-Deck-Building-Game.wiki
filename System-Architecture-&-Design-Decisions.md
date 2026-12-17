## 1. Overview

Our game consists of many different structures. Since poorly organised components, such as game rules and the user interface, increase complexity, we preferred a layered architecture to make the system more organised, simplify the development process, and prevent unnecessary complexity. 

## 2. High-Level Architecture

### 2.1 Architecture Diagram

<img width="720" height="678" alt="System_Architecture_Diagram_AI_taslak" src="https://github.com/user-attachments/assets/ed48e287-d53c-4fd7-a289-2c6f8abdbe71" />

### 2.2 Layers and Dependencies

There are four layers in this project; rules, content, presentation, application. First, all game rules in the rules layer. The part consisting of Unity ScriptableObject assets is the Content layer. The part consisting of elements that the player sees and interacts with is the presentation layer. Card visuals, slots, health bars, and screens all belong here. The application layer is where processes such as initiating the game, loading scenes, and connecting various other layers take place. All layers depend on the rules layer, but they cannot reference Unity. The purpose of this is to keep the rules independent, allowing them to be tested without needing to open a scene.

## 3. Module Design

### 3.1 Rules Layer

The rules layer is divided into small modules, each with a single, specific responsibility. Characters (Spirit, Body, Mind), are responsible for their health status, and enemies. Cards define card types and the specific instances of cards used during a game session Decks consist of the cards currently in hand, the draw pile, and the discard pile. Slots are designated spaces where cards are placed, serving offensive, defensive, and functional purposes. Combat system governs turn-based operational mechanics and player actions. Effects govern the actions performed by a card or the moves made by an enemy. Session and Map: the game session, progression between sessions, and the rooms on the map.

There are a few fundamental rules. The state of combat can only be modified by the combat system itself. Every action is validated beforehand; if an action is invalid, no changes occur, this prevents cards from being accidentally lost or duplicated. The game avoids "singleton" structures or static states; all randomness is derived from a single "seed" source, ensuring that tests remain reproducible.

### 3.2 Content Layer

The Content layer stores game data as a “ScriptableObject” object. Each table object consists of a series of field entries. Each entry defines the effect of a function, the conditions under which it is triggered, and its magnitude. When new cards, enemies, or damage types are added we do not need to write any code. The rules layer reads data via interfaces (for example, `ICardDefinition`). Consequently simple, mock data can be used in place of the actual assets when testing the rules.

### 3.3 Presentation and Application Layers

While using uGUI for cards, slots, and the HUD, we utilize sprites in the presentation layer for characters, enemies, and backgrounds. When a player drops a card into a slot, the presentation layer merely sends a request to the combat system; it does not make any decisions itself, it simply displays the outcome.A turn counter tracks real-time progress within a session by notifying the combat system that a turn has ended. The application layer is responsible for launching the game, creating object instances, rendering them on screen, managing scene loading processes, and providing an interface for saving the game.

## 4. Key Flows

### 4.1 Card Move Request

The process of moving a card takes place in four steps:

1. The player drags a card and places it into a slot.
2. The interface sends a "card placement" command to the combat system.
3. The command is immediately validated. If it is invalid (for example, if the slot is already occupied or the card cannot be used by the relevant character), it is rejected, and no changes occur.
4. If it is valid, it is added to a queue and executed at the end of the turn. If the game is paused between turns, the command is executed immediately.

### 4.2 Turn Resolution

When a turn ends, the combat system resolves the turn in the following order:

1. Pending commands are re-checked and executed.
2. The actions for all cards in the slots are calculated based on the current state and executed simultaneously. If an enemy's countdown reaches zero, that enemy performs its action. The countdown values for all other enemies are reduced by one.
3. The outcome is checked. A defeat condition is evaluated before a victory condition; therefore, if a character and the final enemy are both incapacitated during the same turn, the result is considered a defeat.
4. The remaining durations of active functional cards are reduced. Cards whose duration has expired are moved to the discard pile.
5. If the player has requested a pause, the game enters a waiting state between turns. Otherwise, the next turn begins.

### 4.3 Scene Flow

The game always features a ready-to-use initial scene, upon which other scenes are loaded. Rooms other than battle rooms are displayed as individual panels within the map scene. Game session data is stored in a simple C# object, allowing it to be passed between scenes without being tied to any specific one. Since the mini-demo consists of only a single battle, only the battle scene is required for the time being.

## 5. Design Decisions

The project is designed to be extensible. As the development process proceeds, based on our innovative vision and player feedback, we may include additional elements such as new cards, enemies, or different themes in the game. To incorporate these additions into an existing and functioning environment without having to make major changes, we use a data-driven design approach. 

Our modular architecture allows team members to work on different components independently. This structure eases bug detection and increases the extensibility of the system.By using an offline and single player architecture, we eliminate the need for network communication, server management, and coordination between players, thus significantly decreasing the technical complexity of the project.

## 6. Risks and Open Points

Primary challenges include balancing health bars for soul, body, and mind, adjusting health indicators of enemies, and ensuring all these components work together to provide a balanced power dynamic. For the purpose of reducing these risks, regular playtesting will be carried out, and in line with the findings, necessary adjustments will be implemented.

May include integration problems that may arise between features developed independently by different team members. To prevent these issues, consistent communication within the team will be maintained, and regular testing of the game will be executed.

Power imbalances that may arise from card attack and defence values, enemy difficulty levels, the passive effects of tarot cards, or combinations of cards played together can be addressed according to the test results. The modular architecture of the game is designed to make these changes easier to implement throughout the development process if such problems arise.  

    



