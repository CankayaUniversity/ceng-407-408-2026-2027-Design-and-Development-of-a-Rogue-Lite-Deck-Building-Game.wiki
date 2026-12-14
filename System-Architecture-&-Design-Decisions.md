## 1. Overview

The Corpanimente architecture is built to manage, organize, and simplify the complexity inherent in the game. Developed within Unity, this system addresses game rules, data, application management, and the user interface across distinct layers, thereby managing complexity and reducing dependencies between components.

This approach ensures that game mechanics remain independent of visual components. Additionally, a data-driven design philosophy allows for the addition of new elements, such as enemies, cards, or features, without requiring major modifications to the underlying system. Consequently, implementing changes within the game is made significantly easier. 

## 2. High-Level Architecture

### 2.1 Architecture Diagram

<img width="720" height="678" alt="System_Architecture_Diagram_AI_taslak" src="https://github.com/user-attachments/assets/ed48e287-d53c-4fd7-a289-2c6f8abdbe71" />

### 2.2 Layers and Dependencies

There are four layers in this project; rules, content, presentation, application. First, all game rules in the rules layer. The part consisting of Unity ScriptableObject assets is the Content layer. The part consisting of elements that the player sees and interacts with is the presentation layer. Card visuals, slots, health bars, and screens all belong here. The application layer is where processes such as initiating the game, loading scenes, and connecting various other layers take place. All layers depend on the rules layer, but they cannot reference Unity. The purpose of this is to keep the rules independent, allowing them to be tested without needing to open a scene.

## 3. Module Design

### 3.1 Rules Layer

The rules layer is divided into small modules, each with a single, specific responsibility:

- **Characters:** the three characters (Soul, Body, Mind), their health status, and enemies.
- **Cards:** card definitions and the specific card instances used during a game session.
- **Decks:** the cards currently in hand, the draw pile, and the discard pile.
- **Slots:** designated spaces where cards are placed, serving offensive, defensive, or functional purposes.
- **Combat:** the combat system, turn-taking mechanics, and player actions.
- **Effects:** the operations performed by a card or an enemy action (such as dealing damage or healing).
- **Session and Map:** the game session, progression between sessions, and the rooms on the map.

There are a few fundamental rules. The state of combat can only be modified by the combat system itself. Every action is validated beforehand; if an action is invalid, no changes occur, this prevents cards from being accidentally lost or duplicated. The game avoids "singleton" structures or static states; all randomness is derived from a single "seed" source, ensuring that tests remain reproducible.

### 3.2 Content Layer

The Content layer stores game data as a “ScriptableObject” object. Each table object consists of a series of field entries. Each entry defines the effect of a function, the conditions under which it is triggered, and its magnitude. When new cards, enemies, or damage types are added we do not need to write any code. The rules layer reads data via interfaces (for example, `ICardDefinition`). Consequently simple, mock data can be used in place of the actual assets when testing the rules.

### 3.3 Presentation and Application Layers

We use uGUI for cards, slots, and the HUD, while employing sprites for characters, enemies, and backgrounds in the presentation layer. Cards are moved via a drag-and-drop mechanism. When a player drops a card into a slot, the presentation layer merely sends a request to the combat system; it does not make any decisions itself, it simply displays the outcome. A turn counter within this layer tracks real-time progress and notifies the combat system when a turn has ended.

The application layer initializes the game, instantiates objects, and renders them to the screen. It also handles scene loading and provides the interface for saving the game.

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

Our game consists of many distinct structures. Since elements such as game rules and the user interface could potentially increase complexity if left unorganized, we have opted for a layered architecture to streamline the system, simplify the development process, and prevent unnecessary complexity.

The project is designed to be extensible; as we continue development, we may introduce new elements, such as additional cards, enemies, or other content, based on our own creative vision and player expectations. To incorporate these additions without requiring major overhauls to the existing, functional system, we are employing a data-driven design approach. 
Our modular architecture allows team members to work on separate components independently. This structure simplifies bug detection and makes the system easier to extend.
By utilizing an offline, single player architecture, we eliminate the need for network communication, server management, and coordination between players, thereby significantly reducing the technical complexity of the project.

## 6. Risks and Open Points

The different game mechanics within Corpanimente may introduce certain risks. Key challenges include balancing the distinct health bars for soul, body, and mind, calibrating enemy health indicators, and ensuring that all these elements work together to maintain a balanced power dynamic. To reduce these risks, regular playtesting will be conducted, with findings used to inform subsequent adjustments.

Another important risk involves potential integration issues between features developed independently by different team members. To prevent this, the team will rely on consistent communication and regular testing.

Any power imbalances, which could arise from card attack and defense values, enemy difficulty levels, the passive effects of tarot cards, or combinations of cards played together, can be addressed based on test result. The game’s modular architecture is designed to simplify these changes throughout the development process.     



