## Contents

- [1. Overview](#1-overview)
- [2. Product Vision](#2-product-vision)
- [3. Target Users and Context](#3-target-users-and-context)
- [4. Main Features](#4-main-features)
- [5. User Stories](#5-user-stories)
- [6. Scope Boundaries](#6-scope-boundaries)
- [7. Conclusion](#7-conclusion)
- [8. References](#8-references)

---

## 1. Overview

### 1.1 Purpose
This document defines the vision and scope of this project. Also the features, users and expected deliverable part of the Rogue-lite Deck Building Game which developed with five members team in Unity. This document also contains content quantities and open gameplay decisions which still require team review. Most importantly, accepting criteria and intended parts of the project will be defined here.


### 1.2 Product Summary
Story of the game based on a character who controls Soul, Body and Mind which are the same aspect of his presence. Each of those aspects has their own Health bars, playable cards and also deck types to control combat. The main theme of the game is working together against the enemies because of this any of the aspects' health reaches zero.

Combat uses semi-real time mechanics to involve players in the game. The aim of this mechanic is providing better player experience. Also the mechanics like tarot cards and deck types are added to improve depth of the game and diversity of cards.


---

## 2. Product Vision

### 2.1 Vision Statement
The vision of the project is to present enjoyable and strategically satisfactional game to the players. To achieve this three interdependent aspects of the main character works together with multiple decks and various cards. Shared resources, combining different game styles and different paths increases depth of gameplay and supports this production goal.


### 2.2 Problem and Opportunity
The challenge of this design is balancing the main lose condition of the game which is one of the three aspects’ health reaches zero. Players always protect every single health bar of his characters and share the coming damage types. This problem is also the opportunity of the game. Sharing the damages characters get, distributing them equally and attacking the enemy at the same time is the main provider of the strategical game design.


### 2.3 Value Proposition
For players, pre-run preparations are an important part of the game. using intended tarots and designing character builds based on enemy types provides variety across runs. The demo makes state management, clear interface progression and card designs observable. Its narrative focuses on self-exploring and wholeness.


---

## 3. Target Users and Context

### 3.1 Primary Users
The primary users are players who are interested in Rogue-like or Rogue-lite deck building games. Also the strategy lovers may like the game. Run-based game loop and various enemy types, sin themed paths and variety of cards may interest players who need new experiences in every run.

The game expects some from the player. Like, identify card ownerships, combining multiple combat styles, distributing the damage, active gameplay during combats, preparing deck and organizing it, controlling the shared resources properly and strategic thinking to defeat enemies and playing games to improve.



### 3.2 Secondary Participants and Stakeholders
Players who joined in playtests use the same game interface and gameplay mechanics and provide feedback on difficulty, balancing, character contribution and gameplay experience. The supervisor and jury review the improved version of the gametest’s. Finally team members are maintaining the content and implementing the test scenarios during the development process.


### 3.3 Usage Environment
The planned environment of the game is only computers not consoles. The proposed baseline is an offline single player which means one player at a time. It must support playtests and pre-determined demonstrations on the decided reference computer. Reference computer must fulfill the expected requirements like: target operating system, input system, minimum hardware requirements and unity version… Those decisions will be fixed before the delivery version.

Combat data must be readable within one coherent play area. Slot areas, owned cards, health bars and enemies must be visible. Also the tarots and other mechanics should be easily accessible.


---

## 4. Main Features

### 4.1 Run Preparation and Tarot Equipment
Before starting a run player can select his initial cards of his deck and also tarot cards which were unlocked before. Each character can equip most of three tarots. Some reinforcements can be bought from the pre-game section and help players in next runs.


### 4.2 Three Aspects and Mutual Protection
Soul, Body and Mind are the three characters of the game. Each of them have their own separated health bars and card ownerships. Protection here means one aspect supports another. Zero health in any of the health bars leads to loss. To prevent this the player must distribute the damage equally while also attacking the enemy. The playable demo must show the useful combination and contribution from each aspect.


### 4.3 Shared Slots and Semi-Automatic Combat
The three aspects share their combat slots just like their health bars. There are three combat slots in total: Attack, defense and utility. Placement checks category, playability, ownership and authorization. Turns advance automatically unless the game pause request is not sent by the player. Pause request creates a planning interval for the player.


### 4.4 Utility Card’s Life Cycle
Attack and defense slot cards do not have turn limitation and work in idle with every turn but utility slot and cards only work when played and until the designed turn. utility cards which are consumed by slots first go to discard pile and then draw pile. Only after that they can be playable.


### 4.5 Tarot Unlocking and Persistent Progression
Every tarot card has a special unlock condition. Unlocking and equipping are separate. Effect and influence of the tarot cards are more likely passive improvements. Task-based unlock conditions will be pre-determined by the developers but demo version will have unlocked versions to create test chances.


### 4.6 Path Rooms and Boss Encounters
In the intended full version of the game during the progression, each run player faces a random selected path. After defeating, the defeated one will be removed. Each of the paths branch choices will be selected within that path and lead the player into enemy encounters, non-combat interactions and mini-bosses. At the end of each path bosses are waiting for the final fight of that run. Every boss has their own combat styles and their own mechanics. Defeating the final boss ends that run and clears that path.


---

## 5. User Stories

### US01 Prepare a Run
Role: Player<br>
Goal: Prepare the unlocked cards and tarots.<br>
Benefit: Enter a run with various combinations of effects.<br>
Priority: Must-have

AC1: Before starting the run, the player can inspect locked and unlocked cards, select his own cards and tarots.<br>
AC2: Locked or unusable cards are rejected. Also tarots that are equipped by another character or unusable will be rejected.<br>
AC3: Starting the run carries the accepted arrangements into gameplay.

### US02 Protect Soul Body and Mind
Role: Player<br>
Goal: Monitor the health bars and protect them to survive.<br>
Benefit: Work with each other instead of focusing on just one aspect.<br>
Priority: Must-have<br>

AC1: In combat each of the health bars should be visible and the player must distribute the damage to each of the aspects. <br>
AC2: Reaching zero of one of the health bars ends the run immediately with exceptions. <br>
AC3: If defeat of the enemy and player zero health condition occur at same time, run is recorded as loss.


### US03 Manage Slots and Turn Timing
Role: Player<br>
Goal: Place and remove cards and request pause if needed.<br>
Benefit: Play and adapt the active setup while understanding upgrade possibilities.<br>
Priority: Must-have<br>

AC1: Valid cards can occupy the empty slots. Invalid ownership, category or occupancy problems should be checked and rejected without duplicating or losing the card.<br>
AC2: A pause request can prevent the next turn from starting after waiting until the current turn ends. Valid cards are playable in pause. With resume next turn and automatic progression continues.


### US04 Use and Recycle Utility Cards
Role: Player<br>
Goal: Activate the utility cards and after that regain them through designed recycle.<br>
Benefit: Effect of time support and plan reusability.<br>
Priority: Must-have<br>

AC1: Only utility cards enter the discard pile, draw pile cycle; attack and defense cards are outside of that cycle.<br>
AC2: Extinction or manual removal ends the active effects of that card and sends it to the discard pile.<br>
AC3: An authorized recycling action moves each card to the draw pile.


### US05 Navigate Through Paths
Role: Player<br>
Goal: Choose one of the available rooms and reach the assigned path’s final boss.<br>
Benefit: Make progression choices within a compatible run<br>
Priority: Must-have<br>

AC1: The system selects a random path from the pool that has not yet been defeated.<br>
AC2: Choosing a path on the map determines only the next room.<br>
AC3: Different paths on the map can be used to reach the same boss, and a room that has already been completed will not grant the same reward again.


### US06 Understand and Complete a Run
Role: Player<br>
Goal: Understanding the process of the run and developing an appropriate strategy.<br>
Benefit: ease of progression by planning further experiments within the rules of the game.<br>
Priority: Must-have<br>

AC1: If the boss is defeated before any of its three health bars reach zero, it counts as a victory. The progress made against the boss is saved.<br>
AC2: Returns to the beginning after an unsuccessful run.<br>
AC3: Eventually, the screen shows victory or defeat.


### US07 Learn the Controls and Resume Progress
Role: Player<br>
Goal: Understanding the basic controls and resuming the game from a saved progress point.<br>
Benefit: Continuing the game without repeated loss of progress.<br>
Priority: Must-have<br>

AC1: The player is provided with a guide that explains card information, slot types, the three life rule and the distinction between a pause and the waiting period between rounds.<br>
AC2: The player can return to the game from the point where they left off. 


### Use Case Diagram
<img width="814" height="1093" alt="US2 drawio" src="https://github.com/user-attachments/assets/fc98f5c9-9309-411f-8914-5f17bfb17133" />



---

## 6. Scope Boundaries

### 6.1 Development Scope and Game Environment
Within the defined scope, our application will be developed using Unity. The game is designed to be played offline and as a single-player experience. The demo presents a basic outline of the core features in the game.


### 6.2 Card System and Game Mechanics
Initially, the game will feature multiple enemies and loot rooms. Cards will be designed across three categories: defensive, offensive, and functional. Each of these cards will possess distinct attributes linked to the soul, body, and mind, and they will affect different areas. The mechanics of selecting Tarot cards will add a new dimension to the game. For the first demo, we plan to include a total of approximately 20 cards, spanning the offensive, defensive, and functional categories across the soul, body, and mind dimensions.



### 6.3 Interface Design and Demo Implementation
In the interface design, player experience will be the top priority. Players will have easy access to essential information, such as health bars, the placement of card slots, and the arrangement of cards in their hand. The design will maintain visual consistency and a unified sense of meaning.

When a player takes damage, the change will be reflected in the corresponding health bar. It will be possible to distinguish between active and passive cards, and players will be able to clearly see the direct consequences of their choices.

Our demo will showcase the core combat system, card usage, the dynamics between soul, body, and mind, the enemy system, and the tarot card selection mechanic, showing  how all these systems function in harmony. The demo will be delivered in a playable state.



---

## 7. Conclusion
The Project’s aim is creating a card-based strategy game with background storytelling. Story is not the main element but main inspiration for the game mechanics. Three health bars and interdependence directly connected to the main themes of the game. While doing this we aim to give the players better experience with both gameplay and story elements.

Through the research while doing the Literature and Technology Review Document helped us to determine the scope of the project, the scope of the demo and presentation and also the game mechanics that we can use in the development process.
After researching the defined scope of the project is a set of cards, core combat mechanics like attacking and defending, at least one path to end. Based on the game tests and player feedback, improvements are expected to be implemented.
In conclusion, the project will provide a strategic card game based on an original idea, a design to give the player an immersive experience, and refined core mechanics. The project will be developed under the scope rules, after that a mini-demo will be prepared to get feedback and based on results changes will be implemented.

---

## 8. References

[1] P. Sweetser and P. Wyeth, “GameFlow: A model for evaluating player enjoyment in games,” *Computers in Entertainment*, vol. 3, no. 3, p. 3, Jul. 2005, doi: 10.1145/1077246.1077253.

[2] E. Adams and J. Dormans, *Game Mechanics: Advanced Game Design*. New Riders, 2012.

[3] T. Fullerton, *Game Design Workshop: A Playcentric Approach to Creating Innovative Games*, 3rd ed. Boca Raton, FL, USA: CRC Press, 2014.

[4] J. Hocking, *Unity in Action: Multiplatform Game Development in C#*, 3rd ed. Shelter Island, NY, USA: Manning Publications, 2022.

[5] J. Nielsen, “10 Usability Heuristics for User Interface Design,” Nielsen Norman Group. [Online]. Available: https://www.nngroup.com/articles/ten-usability-heuristics/. [Accessed: Nov. 28, 2026].



