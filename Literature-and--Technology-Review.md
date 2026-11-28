## Contents

- [Abstract](#abstract)
- [1. Introduction](#1-introduction)
- [2. Theoretical Foundations of Game Design](#2-theoretical-foundations-of-game-design)
- [3. Roguelike and Roguelite Game Design](#3-roguelike-and-roguelite-game-design)
- [4. Deck-Building and Card-Based Combat Systems](#4-deck-building-and-card-based-combat-systems)
- [5. Multi-Character and Cooperative Mechanics](#5-multi-character-and-cooperative-mechanics)
- [6. Narrative Design and Symbolism in Games](#6-narrative-design-and-symbolism-in-games)
- [7. Artificial Intelligence in Game Development](#7-artificial-intelligence-in-game-development)
- [8. Game Development Technologies and Tools](#8-game-development-technologies-and-tools)
- [9. Review of Existing Games and Related Work](#9-review-of-existing-games-and-related-work)
- [10. Synthesis and Relevance to the Proposed Project](#10-synthesis-and-relevance-to-the-proposed-project)
- [11. References](#11-references)

---

## Abstract
The Primary objective of this project is to develop a card-based strategy game featuring various gameplay paths and themes, in which the player attempts to defeat enemies through their own moves. The game is designed as a single-player roguelite. It features paths representing various negative personality traits, along with tarot cards that facilitate progression between these paths.Overall, the project aims to deliver a high-quality gaming experience by combining an original narrative with well-designed mechanics.


## 1. Introduction

### 1.1 Overview of the Literature Review
A literature review is a systematic review of prior research, theories, and approaches in some academic field. This allows for the formation of a theoretical framework, the determination of research gaps, and evaluation of methodologies that could improve future research and development. This section discusses aims, scope and structure of the literature review.

### 1.2 Purpose of the Literature Review
The purpose of this literature review, conducted for our project, is to examine existing academic studies and relevant research concerning the design and development of digital games. It covers research focused on the techniques employed, game dynamics, and the player experience. The objective is to evaluate these studies both collectively and individually.

### 1.3 Scope of the Literature Review
This part of the study examines how digital games are designed and developed. It explores the fundamental principles of game design—specifically those aimed at sustaining the interest and curiosity of players—while also addressing the operational mechanics of games within this genre. Furthermore, the study investigates elements essential to the narrative structure, such as the use of cards, the development of characters along a timeline, and the various components employed in the game’s storytelling. The analysis draws upon contemporary games as points of reference, incorporating both academic research and practical, hands-on approaches to the subject matter.

### 1.4 Organization of the Literature Review
The literature review synthesizes various topics for examination. Beginning with the foundational principles of game design, it proceeds to analyze how games are approached across a wide range of different fields; it compares, distills, and presents current, academically significant studies to highlight the similarities and differences among them.


## 2. Theoretical Foundations of Game Design
In this section of the literature review, the fundamental requirements of game design will be examined, and the approaches used in strategy-based and card-based games will be explored and discussed. The primary focus in this section is on how the work is conducted, how the rules of the game are designed, how strategic decisions are formulated and emerge, and the impact of audiovisual data on the continuity of the game. Furthermore, elements that could contribute to the creation of attack, defense, and utility cards—within the project’s three main categories of mind, body, and spirit—will also be examined.
### 2.1. Game Design Principles

#### 2.1.1. Definition of Game Design
In game design, the process of conceptualizing and developing the gameplay experience—in which players make strategic decisions within a framework of specific rules—is of great importance. This process involves designing various elements such as decision-making frameworks, rules, objectives, game mechanics, and competitive dynamics [1]. Furthermore, components like audio, animation, and character development are also created during this stage. A successful game cannot be fully created merely by defining actions. The relationships between these actions, the narratives, and the overall coherence of these experiences are of great importance. In strategy-based games like ours, a consistent experience is crucial—not only because it allows players to easily follow the flow of the game, but also because it helps foster a sense of competition.

#### 2.1.2. Core Elements of Game Design
The components of game design consist of goals, rules, resources, conflict, player actions, feedback, and outcomes.The quality of these features has a significant impact on how players develop their strategies.One way to determine the quality of the game is to examine it as a whole. Maintaining this overall cohesion is one of the most essential qualities a game should possess, as consistency and quality are vital when it comes to successfully completing the narrative. If a game achieves overall integrity, it is, by extension, consistent. Consequently, the individual components of a game exert a profound influence on the game as a whole.


#### 2.1.3. Meaningful Play and Meaningful Decision Making
For a meaningful gaming experience, actions and their consequences must be understandable; furthermore, they need to be integrated into the overall design of the game. In card games, simply providing the player with a large number of options is not enough to ensure meaningful decision-making. These options must branch out in various directions, depending on factors such as potential advantages, outcomes, and drawbacks. A good example of this is the categorization of cards into offensive, defensive, and functional types—where their priority and relative strength shift depending on the specific situation. While individual cards may be powerful on their own, they only create a meaningful and cohesive effect when used together.


### 2.2. Game Mechanics, Dynamics and Aesthetics (MDA Framework)
MDA is a game design framework developed in 2004, with the acronym standing for "Mechanics, Dynamics, and Aesthetics." It was introduced by Zubek, Hunicke, and LeBlanc. To explain each component in turn: "mechanics" refers to the fundamental rules of a game and the actions that players can perform during gameplay. Dynamics and mechanics emerge from the interaction between the established rules of a game and the observations, experiences, and strategies of the players, ultimately shaping player behavior. Aesthetics, on the other hand, draw upon a more emotional experience. In this context, the emotions players feel during gameplay—such as excitement, fear, satisfaction, tension, or ambition—govern many of the qualitative aspects of the experience [2].
To consider these three components separately is as much of a mistake as thinking of the parts of the human body in isolation. The MDA model prioritizes user experience and establishes the necessary rules; [2], [3]. However, these rules are merely like a skeleton. For them to truly take shape—to be "fleshed out"—the role of player behavior and the impact of player experiences become critically important. Engaging with the interplay of soul, body, and mind requires dynamics, mechanics, and aesthetics. Furthermore, these themes can be used to add depth to the cards and to ensure a cohesive integration of mechanics, dynamics, and aesthetics.Games are built upon pleasures or vulnerabilities. Since people derive more enjoyment from things that are less than perfect, a well-designed algorithm—along with a comprehensive MDA (Mechanics, Dynamics, Aesthetics) framework—makes success inevitable. While these are not the only factors, they carry significant weight.


### 2.3. Player Experience and Engagement
It is the precise term for the transformation of every impact a player encounters during gameplay into an overall experience. This encompasses a wide range of effects—most notably the "player experience"—and includes various emotions such as enjoyment, motivation, or fear, as well as the actions that stem from these feelings, such as taking responsibility for the consequences of one's decisions or experiencing a sense of success or failure. These elements are supported within the game by both internal and external factors. External factors consist of aspects that developers can influence or alter, whereas internal factors focus on emotions—which can vary significantly, even within the same individual player. Concepts such as flow theory, the GameFlow model, and player agency offer different perspectives on the player experience, each advocating for its own distinct approach [4]. Player agency allows a player to understand and accept the consequences of their own decisions, fostering a deeping connection to the game. If a game’s mechanics are either lacking or so overly complex-yet unintelligible-that a player cannot grasp the significance of the choices they make, then those mechanics and dynamics are fundamentally inadequate. No game designers design this. A game designed for the player can compherened and experience-a space where they can adjust their decisions and, at times, even anticipate the outcomes of their choices. Beyond these, one of the most valuable factors is replayability. It is important to carefully design the game so that variations in the number of cards, shifts in their meanings, and changes in their sequences result in different outcomes.



### 2.4. Game Balance and Difficulty Design
In games, the intention is not to explain everything to the player or to fully satisfy their curiosity right way. Instead, the goal is to keep the player’s curiosity alive as they progress gradually. Game mechanics are refined through in-game testing, and maintaining game balance is of great importance.


### 2.5. Combat Readability and Player Feedback
The player should be able to perceive a coherent narrative by synthesizing the core elements within the game. Visuals, sound, effects, and cards help the player gain a better understanding of the story. It also important for the player to be able to provide feedback, as this serves as evidence that the game is comprehensive.


## 3. Roguelike and Roguelite Game Design

### 3.1. Historical Development of Roguelike and Roguelite Games
The term "roguelike" comes from the 1980 game Rogue. It has randomly generated dungeons, turn-based movement and permadeath, which means the game is lost when the character dies. The most widely used definition of the genre, the Berlin Interpretation, lists random environment generation, permadeath, turn-based gameplay, movement on a grid,non-modal play, where every action is available in the same mode, complexity, resource management, hack’n’slash, and exploration [5].
The classic roguelikes are the free, text-based games that followed Rogue. The Berlin Interpretation names five of them as the canon of the genre: Rogue, NetHack, Angband, ADOM and Crawl [6]. NetHack (1987), the successor of Hack (1982), is a good example of the genre’s “complexity” factor, where items and monsters interact in many ways [5]. ADOM (1994) has a main story about stopping the forces of Chaos and many quests [7].
After 2008, a wave of independent games made the genre popular again [8]. Some of these games have also won major awards: Hades (2020) won “Best Independent Game”  and “Best Action Game” at The Game Awards 2020, an annual ceremony for the video game industry [9].


### 3.2. Roguelike vs. Roguelite
Roguelite games take only some features of roguelikes, mainly randomness and permadeath, and use them in other kinds of games such as platformers, action games or card games [8]. The genre grew with independent games after 2008, such as Spelunky (2008), FTL (2012) and Rogue Legacy (2013) [8]. Today, the most common way to tell a roguelite from a roguelike is meta-progression: in a roguelite, something stays after a run ends, such as unlocked items or permanent upgrades [10]. Hades (2020) goes even further: each death also moves the story forward [11]. Our game is a roguelite: it does not follow most of the Berlin factors (for example, there is no grid and the player controls three characters), and some progress, such as unlocked Tarot cards and defeated bosses, stays between runs.


### 3.3. Procedural Content Generation
Procedural content generation (PCG) is “the algorithmic creation of game content with limited or indirect user input” [12]. PCG can be used to create many kinds of content, such as levels and maps, items, or the type and placement of enemies, as in Diablo [12]. This way, each new game can feel different from the previous one. PCG is used for several reasons: it reduces production cost and time, increases replayability and makes it possible to create content that adapts to the player [12]. We will use PCG in several places in our game: A thematic path is randomly chosen from the thematic paths that have not been defeated yet, a branching map is generated for each path, and the reward options change from run to run.


### 3.4. Run-Based Progression Systems
In run-based games, progression happens on two layers: in-run progression and meta-progression. In-run progression is the growth the player gains during a single run, such as new cards or upgrades, and it is lost when the run ends. Meta-progression is the progress that stays after a run ends, such as unlocked cards or permanent upgrades, and carries over to the next runs [10]. 
Meta-progression gives the player a reason to start a new run even after losing. It can take different forms: permanent upgrades that make the next run easier, as in Rogue Legacy; new options added to the pool, such as new cards in Slay the Spire; and story progress, as in Hades [11]. 
In our game, in-run progression comes from the cards and upgrades the player gains during a run. Meta-progression comes from Tarot cards unlocked through quests and Body cards unlocked for later runs. Defeating the boss at the end of a path also removes that path from the pool and moves the story forward.


### 3.5. Permadeath and Failure Mechanics
Permanent death (permadeath) is a defining feature of the roguelike genre. In a roguelike, when a player dies, they are sent back to the beginning of the game, and since save files are deleted the moment they are loaded, a lost game cannot be recovered [5]. Because the environment is randomly generated every time, starting over does not mean repeating the same content [5].
Jesper Juul calls this the paradox of failure: people generally avoid failure, yet they willingly play games in which they fail again and again [13]. He describes games as “the art of failure”, because they let players fail, try again and learn from it [13]. Failure also makes players rethink their strategy, and players like a game more when they see themselves, not the game, as responsible for their failure [14].
Jesper Juul also describes four types of punishment for failure: losing health, losing a life or retry, game over, and setback, which means replaying part of the game or losing abilities [14]. Permadeath combines game over with a large setback, as everything gained during a run is lost. Roguelite games soften this setback through meta-progression, since some unlocks stay for the next runs (see Section 3.4).
In our game, failure is built around three separate health bars, one each for the Soul, the Body and the Mind. If any one of these bars reaches zero, the run is lost. There is no revival, and the player cannot continue with the other two characters. The separate bars represent the fragmented state of the main character, while the shared loss condition reminds the player that the Soul, the Body and the Mind are parts of a single person, and losing any of them is not acceptable. When a run is lost, the player returns to the preparation phase. However, bosses that were already defeated stay defeated.


### 3.6. Replayability and Player Motivation
Roguelike games are built around short runs that are played again and again, so replayability is one of their most important features. Smith notes that replayability is the most common reason given for using procedural generation, but that it is too broad to explain its role on its own [15]. Random content makes each run different, but the player also needs a reason to care about each new attempt.
According to self-determination theory, the appeal of video games largely comes from how well they meet three basic needs: competence, autonomy and relatedness [16]. In roguelikes, competence grows as players learn from their failed runs, because defeat makes them rethink their strategy [14]. Raph Koster even describes fun itself as the process of learning patterns [17]. Autonomy comes from the choices players make during preparation, on the map and when picking rewards. Relatedness plays a smaller role here, since our game is single-player. 
In our game, each run is assigned a random path, which changes the gameplay. Since the Mind starts each run with an empty deck, its build is different in every run. The story also moves forward with each playthrough, which gives the player a long-term goal beyond a single run.


### 3.7. Risk-Reward Systems
A risk-reward system asks the player to choose between a safe option and a riskier one that may give a greater reward. Salen and Zimmerman call this meaningful play: a decision is meaningful when the player can see the connection between their action and its outcome, and when that outcome affects the rest of the game [18]. So a risk is only interesting if the player can see it before deciding.
In roguelike and roguelite games, risk-reward choices are often built into the map and the encounters. In Slay the Spire, for example, players can choose to fight elite enemies, which are more dangerous than normal enemies but give better rewards [19]. Since health carries over between fights and death ends the run, each of these choices affects the rest of the run. 
In our game, the branching map is planned to show room types and known risks in advance, so the player can make informed decisions. The three separate health bars add another layer: spending a character’s health may help the team, but it also brings the whole run closer to defeat. Therefore, with every risky choice, the player must also decide which part of the main character can afford that risk.


## 4. Deck-Building and Card-Based Combat Systems

### 4.1. Overview of Deck-Building and Card-Based Combat Systems
In deck-building and card-based combat games, players choose which cards to add to their decks and how to utilize those cards in combination with one another. For instance, a player must decide which cards to upgrade—provided they have sufficient resources (or in-game currency)—while ensuring that these upgrades align with the rest of the card combinations in their deck. 
According to research by Adams and Dormans [6], games with distinct dynamics and objectives only become truly meaningful when played in conjunction with one another. In the game we have designed, the player constructs a deck that supports the elements of Spirit, Body, and Mind; these three components function in tandem. During combat, the player must determine when to deploy specific functional cards and how to defend their team.

### 4.2. Fundamentals of Deck-Building Games
In deck-building games, players gradually come to understand the game's objective while simultaneously developing their own strategies over time. They can add new cards to their decks, remove cards they no longer need, or upgrade the cards they wish to keep. For instance, in games like *Dominion* and *Slay the Spire*, a choice made during the early stages of the game can influence which cards a player draws or which actions they can perform in later turns [20], [19].
Our game features three main types of cards: attack, defense, and what we term "functional" cards. Attack cards are triggered automatically during combat, whereas the player decides when to use functional cards. The intention here is to grant the player a degree of control during battle. Additionally, Tarot cards provide various bonuses that support the player's progress

### 4.3. Card Synergies and Strategic Decision-Making
Card synergy refers to a situation where a set of cards performs better when played together than they would individually. Therefore, players should experiment with various combinations to discover the most logical and powerful card pairings. Salen and Zimmerman (2003) note that the way game rules interact with one another can create a complex and meaningful gaming experience [18]. Functional cards can strengthen defenses, alter combat conditions, or boost the power of automatic attacks. We are currently in the process of designing two specific cards: "Evil Eye" and "Hex."

### 4.4. Resource Management and Card Economy
Resource management refers to the process of deciding how to utilize available resources when they are limited. According to Adams and Dormans (2012), resources in a card-based game can encompass health status, combat abilities, the cards currently held, and the actions a player can perform [6]. In our game, Spirit, Body, and Mind share a common set of categories: "Attack," "Defense," and "Utility." The player decides which abilities to employ.
Each character has their own health indicator, and the game ends if any character’s health is depleted. For instance, when the health of the "Body" character decreases, the player must review the cards remaining in their hand; they need to strike a balance between ensuring the team continues to deal damage and protecting the "Body" character.

### 4.5. Card Upgrading, Duplication and Progression
In our game, players can build their decks in a variety of ways as they progress. They can upgrade Attack and Defense cards or create copies of them. A copy retains the attributes of the original card at the moment it was created; for instance, if a player increases a card's damage value and then creates a copy, the new copy will also deal higher damage. Conversely, copies created before an upgrade will retain the original, lower damage values.
Players can modify an attack card’s damage, attack speed, damage type, or elemental properties. We are also considering a "Legendary" effect that would allow players to use copies without occupying combat slots. Throughout the development process, we will test how upgrades and copies interact with one another. These tests will provide players with compelling reasons to choose between a more powerful card and an additional copy, while also helping us establish clear boundaries.

### 4.6. Card-Based Combat and Slot Automation
In typical card-based combat, players generally take turns striking with their hands. The proposed game is a slot-based mechanism in which equipped attack cards automatically take actions. Players primarily play operational and defensive cards to control combat, improve attacking power, and protect their characters.
Combat proceeds automatically and the speed of attacks determines how many attacks are performed each round. If the player requests a break, the current turn is finished and the game goes into a preparation phase. The method is designed to reduce redundancy, while still giving the player plenty of agency. Hunicke et al. (2004) claim that it is important to evaluate gameplay systems in terms of the link between game mechanics and player experience [2].

### 4.7. Balancing Card-Based Games
Game balancing means to keep a large variety of strategies to be a viable choice, while making sure the game is not too easy or too difficult. In card systems, the strength of single cards, relationships between cards, resource availability and progression effects have to be taken into account. Automated testing and optimization can be effective in reaching equilibrium in card-based autobattlers (Budijono et al., 2022) [21].
The proposed game is balanced by the effectiveness of function cards, the number of attacks, the ability to defend, the limitations of shared slots and the durability of the characters. We will use playtesting and iterative changes to find overpowered combinations, bad cards and unbalanced battles. The aim is to preserve strategic diversity, while keeping the automated combat fun, understandable and challenging.

## 5. Multi-Character and Cooperative Mechanics

### 5.1. Single-Player Character Control and Role Specialization
Single player card games mostly depend on a deck or one controllable character. Slay the Spire provides a good example of a single-player deck-building game with specialized sets of cards [2]. In our game, the identity crisis of the main character leads to a split of his personality. Soul, Mind and Body are those pieces of his personality. The player controls every single one of those characters. Each character has various decks, cards and tarot cards.
Every character has their own role in combat. Mechanics like tanking damage for the team or giving most of the damage are also there in our game but not like in other games. Three characters share those duties based on what they build on that run. Which means Role Specialization is not restricted to a character, instead adapting to the enemy and achieving victory through changing strategy is supported in our game.	
Each of the characters is controlled by a single player of the game which supports collaborative design. Research on collaborative games provides a useful initial point for examining cooperation as a design problem [19]. That research works on interactions among players but in this game cooperation among characters controlled by just a player. The application of design requires playtests.


### 5.2. Shared Resources and Combat Slots
Most of the resources are shared among the three characters: Health bars, mana system to play cards, transferred gold during run… Each of them are shared because of the main theme of the game.
The main mechanic of the game is adjusting the health bars of each character and trying to prevent down to zero any of them. The death of a character leads to the lose condition of the game. Even though they act like one health bar when it comes to lose condition it is not the same during gameplay. Each of the characters have their own personal health bar. Sharing damage, helping other characters with low health and splitting deadly damage is a contrived main mechanic of the defensive side of the game. There are also the attacking side and the utility side of the game which every single of them controlled by slots.
Slots are destined to be filled by cards. There are three kinds of slots: Attack, Defense and Utility. Same as the card types. Each type of card must be inserted into the designated slot for itself. Attack and Defense slots are works in idle state. Every turn automatically plays cards. Attack and defense slots do not consume cards which means if a card played to those slots works until lost or the player disables it. Unlikely Utility slot consumes card after destined turns and sends it to discard pile. If a player wants to play the same utility card again, they must wait until the turn of the cards to draw pile. Only utility cards go through that circulation.


### 5.3. Character Interdependence and Synergy
The MDA framework distinguishes the implemented rules of a game, the acts that come together during gameplay, and the experiences designed for the player [22]. Using Mind, Body and Soul together with harmony is designed gameplay to complete runs. Building just one strong character is a possibility but not recommended because losing just one of the health bars triggers the lose state of the game.
Character interdependence occurs when the actions or status of one character affect the choices of other characters. Synergy happens when abilities work well together and give benefits when used together. Such relationships may be described as protection , allocation of resources or interplay of offensive and supportive actions .
The design of such relationships requires attention to the usefulness for the individual as well as the collective performance. Every character should have something to offer . The player should be able to know what happens when they combine their abilities . The proposed project explores these relationships via card-based interactions and flexible roles. Play testing will address if the different combinations offer useful strategic choices, as well as if the effects of those combinations are communicated clearly.


### 5.4. Multi-Character Health and Failure Conditions
As mentioned at the 5.2 part of the document. Multi-character game style connected through decks and health bars. They share those resources because of the game theme. If any of the characters health goes down to zero, the game's main lose condition is triggered and mostly ends that run. That condition changes if and only if a special card designed to prevent death is played or equipped.
Health bars are separated to give play space to the player. The player's main concern during combat is to equally distribute the damage to the separated health bars and keep fighting until the enemy or the boss is defeated. To do such an act using utility cards is necessary. Some of the utility cards manipulate the taken damage types, some of them boost shields and armors.
Failure conditions are always the same, losing all of one of the health bars. To deny failure utility cards must be combined with defensive cards. They also work with attack cards and the player aims to give most possible damage while distributing the damage.


## 6. Narrative Design and Symbolism in Games

### 6.1. Narrative Design and Gameplay Integration
The story of the game is focused on the main character’s identity crisis. In his inner world he thinks his Body, Soul and Mind are separated from each other and this situation disturbs him. To overcome this state he tries to fight back with his regrets and negative personality traits by defeating them in his dream. Every night while he sleeps shattered pieces of his identity try to be one once again. The separation is the reason the player controls the three characters while fighting.
The lose condition is also connected with that idea. Using every character actively and keeping them alive is a must because defeating the enemies is not the theme, The main theme is defeating them with teamwork and overcoming the separation. Shared resources and distributing the damage are the mechanics that support this theme. In game design, a strongly established relationship between player actions, game rules, and narrative elements ensures a meaningful gaming experience.[18]
Bosses and enemies are supported by the main theme and give better play experience. Defeating them with the team work and adaptation is the core part of the main characters’ journey of attaining inner peace. These paths also add strategic depth to the game and give the player better gameplay experience.[23] The depth incorporated into the game plays a significant role in the design of these paths.


### 6.2. Symbolic Character Design through Mind, Body and Soul
Mind, Body and Soul each of the characters in our game represents the three parts of a person which separated because of an identity crisis. The central theme of the game is defeating bosses which are designed based on negative personality traits, and through that journey to become one once again. There are subtexts like working in harmony to achieve victory, adapt to the enemy to maximize win possibility etc. Each of the characters have their own health bars, decks, tarots and specialized cards that change with which deck they are in and which character they belong to. This design supports working together and becoming one once again themes.


### 6.3. Tarot Symbolism in Interactive Media
Tarot cards are cultural elements that are used in various games in the industry. Real life meaning of the tarots and images gives mechanics to our game design. Tarot cards give a useful connection to the theme and mechanics also give play space to the player.Balatro is the reference game for using tarot efficiently. In Balatro tarot cards are used to manipulate the deck.[24] The player prepares his deck out of fight and also in the fight with tarot cards. It gives the player better control over the deck.
In our game tarot cards are not directly used to deck organization. We mostly used tarot cards as permanent selectable upgrades to give the player a sense of development. As the game and enemies scale the player has to keep up with them. To achieve that the players can use tarot cards.  Each of the tarot cards has their own unlock condition. While the game goes the player unlocks tarots and get most likely passive upgrades like damage and defense increases or utility upgrades like getting more slots while equipped with needed tarots. This design supports the connection between Soul, Mind and Body which also support the main theme of the game.


## 7. Artificial Intelligence in Game Development

### 7.1. Game AI Fundamentals
AI is used in games in many ways. Yannakakis and Togelius group these uses into three areas: AI that plays games, AI that generates content, and AI that models players [25]. Here we focus on the first area, and mostly on how enemies behave. Content generation was already discussed in Section 3.3.
The goals of game AI also tend to differ from those of AI research. Researchers often want agents that play as well as possible, whereas a game mostly needs opponents that are fun to face. Yannakakis and Togelius describe this as the difference between playing to win and playing for experience [12]. An enemy that always picks the best move is hard to beat, but that alone does not make it enjoyable to play against. Millington describes game AI as a combination of movement, decision making and strategy, though not every game needs all three [26].
For our game, enemy AI comes down almost entirely to decision making, since enemies do not move around a world and there is no strategy layer. What matters is which move an enemy chooses on its turn and how clearly the player can see that choice. Under the current plan, every enemy displays its next move as an intent before the player acts, so the player always knows what threat they are planning against.


### 7.2. Enemy Behavior Modelling
Enemy behavior modeling covers what an enemy is able to do and how it chooses between those options. Enemies in card games usually have only a few moves, such as attacking, defending or applying a special effect, so much of the design depends on how much the player is told about them. In Slay the Spire, every enemy shows its intent for the next turn, and the player plans the turn around it [19].


### 7.3. Finite State Machines and Behavior Trees
A finite state machine (FSM) is one of the most common ways to control behavior in games. A character is in exactly one state at any time, such as idle or attacking, and moves to another state when something happens. FSMs are simple and easy to debug, but they get hard to manage when the number of states and transitions grows [26]. Behavior trees became popular in the game industry after Halo 2 as a way to handle this problem [27]. They arrange behaviors in a tree, which makes them easier to reuse and extend.
FSMs suit our game well. A boss’s phases can be treated as states, and an enemy can go from preparing to attacking, or to cancel if the player breaks its preparation. The game flow itself is also a state machine: our game state diagram moves between states such as preparation, map, combat and run end. We do not think behavior trees are needed, because our enemies choose one move per turn from a short list. Behavior trees are more useful when characters move around and react to many things in real time.


### 7.4. Rule-Based Decision Systems
A rule-based system makes decisions with simple “if this, then do that” rules, for example “if the player’s health is low, attack”. Designers write these rules, so the behavior is easy to predict, test and balance [26]. The downside is that an enemy that only follows rules does the same thing every time it is in the same situation. Adding some randomness on top of the rules is one way to avoid this.
We plan to build our enemy AI this way with rules to keep enemies fair and readable and random so that fights change from one encounter to the next. Rules first remove the moves the enemy cannot use right now, based on its phase, cooldowns, available targets and the path counter. The enemy then picks one of the remaining moves with a weighted random choice. Extra rules stop a heavy attack from being chosen again and again, and if there is no valid target, the move is simply wasted. 


### 7.5. Adaptive Difficulty and AI Balancing
Adaptive difficulty, or dynamic difficulty adjustment (DDA), means the game changes its difficulty while the player is playing: it gets easier if the player keeps losing and harder if the player does too well. The aim is to keep the game from being too easy or too hard [28]. A well-known example is the AI Director in Left 4 Dead, which changes the pacing based on how intense the game is for the player [12].
We do not currently plan adaptive difficulty for our game. In a roguelite, the player should feel that a win or a loss was their own result, and Juul found that players like a game more when they see themselves as responsible for their failure [14]. A game that secretly makes itself easier or harder weakens this feeling. Instead, we plan to balance the game through testing, for example by checking how often runs are completed and which health bar ends runs most often. If one bar ends runs much more often than the others, the three characters are not balanced.


### 7.6. AI Techniques Relevant to the Proposed Game
Our game does not need complex AI. Enemy moves are chosen with rules and weighted randomness (Section 7.4) and shown to the player as intents (Section 7.2), while boss phases, enemy preparation and the turn flow can be handled with finite state machines (Section 7.3). For us, enemies that are readable and fair matter more than enemies that are smart. If the randomness uses a seed, the same fight can also be recreated, which helps when restarting after a crash and when fixing bugs. Machine learning methods are widely used in game AI research [25], but we do not need them because our enemies choose from a small set of moves.


## 8. Game Development Technologies and Tools

### 8.1. Game Engine Selection
Game engines provide the tools required to develop digital games, rendering, scripting, animation, and user interface management [29]. Unity is suitable for projects that require multiple interconnected gameplay systems. In our game, Unity will be used to implement card mechanics, health indicators for mind, body and soul, the combat system and user interface interactions. The engine’s component based architecture allows for the efficient organization and management of these systems [30].


### 8.2. Data Driven Game Design
Data driven game design involves managing gameplay related information separately from the code that governs game mechanics. This approach encourages fixing errors in a modular fashion-adressing specific parts rather than dismantling the entire system [31]. Replacing an entire system is difficult; especially when it has been designed a group, the fact that each member has distinct roles and skill sets makes debugging a laborious process. For this reason, employing this method-particularly in card games-is also advantageous in terms of time efficiency.


### 8.3. Game State Management and Save Systems
Game state management involves tracking the current phase and status of the game, including character attributes, combat progression, and player decisions.  A clear structure helps ensure that transitions between different sections and stages occur correctly and that the various game systems function in harmony [29].
In our game, the system will manage setup, map exploration, combat, rewards and the completion of a run. It will also track separate health bars for mind, body and  soul ; losing any one of these results in the player’s defeat. Additionally, temporary progress such as items or status gained during a single run will be distinguished from permanent progress, such as defeated bosses and unlocked content.


### 8.4. Testing and Performance Optimization
The tests will focus on card interactions, automated attacks, enemy decision making, health management and transitions between different stages of the game. Playtesting will help identify mechanics that behave unexpectedly. Performance analysis will also assist in detecting technical issues and ensuring that the game runs smoothly as its systems become more complex [32].


## 9. Review of Existing Games and Related Work

### 9.1. Slay the Spire
Slay the Spire is a Rogue lite deck building game which is the same as our design. In the Slay the Spire player controls a pre-game picked character and every character has its own deck. Each of those characters have distinct card sets. Different cards give space to play different play styles [33].
The main progression is defeating initial enemies and opening the game map. The game map has various rooms such as Loot room, enemy room, treasure room, merchant room and mini boss rooms. Each room has its own use. The merchant sells items and cards and treasure rooms give items. Likewise every enemy room or mini-boss room gives rewards when defeated such as new cards to add into the deck, potions and gold. The player goes through those rooms until the main boss of that map. If the player defeats the boss that map is cleared and a new map and new main boss appears.
Combat is turn-based. Enemy's next attack or utility shown to player and player design his play style from that information. To take actions the player uses cards. There are types of cards like Attack, defense and utility each of them have their own use. Mana is the main resource of the player to attack or defend. controlling it through fight is main mechanic


### 9.2. Balatro
Balatro is a Rogue-Lite Deck building game. Balatro uses classic poker logic. The player has a normal 52 card deck and randomly draws cards to play hands. Every poker hand exists in the game and has its own multipliers. The value of the cards adds to that calculation and the final score appears. The main loop of the game is facing the blinds(bosses) and defeating them by getting a higher score than their value. When a blind defeated shop appears and the player can buy jokers, tarot cards, spectral cards or planet cards [34].
Jokers are core game mechanics of the game. gives upgrades to hands, gives extra points etc. almost every mechanic in game based on jokers. Jokers can be bought from shops. Directly from shops or from packages. The player uses Spectral cards to manipulate jokers. They can duplicate, delete or create jokers. Spectrals are also the only way to get legendary jokers initially [34].
Tarot cards are one of the most important parts of the game. The player can organize his deck with tarot cards, can give buffs to deck cards, can delete cards, can create cards and also change cards. A deck consisting only of the kings is possible in Balatro [34].
Ante’s are stages which has blinds. Every ante has three blinds. When boss blind is defeated ante increases. Eighth ante is the last ante of the game. If the player defeats the eighth ante that run is considered as a win. After winning, the player can keep playing in endless mode with his current build. There is no real ending in the game after eighth ante [34].


### 9.3. Lootbound
Lootbound is a Rogue-like turn-based inventory management game. The player goes through a similar map as Slay the Spire but after every enemy room instead of cards the player gets items. Every item has its own grid-like shape and the player tries to fit it inside his inventory [35].
The main character of the game can get companions while going through the map. Those companions help the player in combat. Companions are non-controllable. Only uses skills if their condition of play is triggered.
The main loop of the game is also similar to Slay the Spire clear map, at the end of it face the boss. If you win against the boss, go to a new map. Get better items to scale until the last boss.


### 9.4. Comparative Analysis of Existing Game Mechanics
Games that stated above are reference games of our game. Balatro and Slay the Spire are the same genre games as our game. Lootbound’s genre is a little bit off but some of the mechanics are similar.
References Card-based combat, character-specific card sets and route-based progression are from Slay the Spire [33]. The proposed project extends these general principles and examines the coordination of multiple characters, and the combination of automated actions with strategic input from the player.
Balatro provides a reference for build development through interactions between cards and modifiers [34]. Its relevance to the project concerns the design of complementary effects and opportunities to improve a strategy during a run. The proposed project applies this principle to interactions between character-specific decks and abilities.
Lootbound is a reference for party development and decision making under bounded capacity [35]. Its inventory system is a good example of how placement restrictions can affect a build. It also has a companion system enabling a comparison between the contributions of direct control and automated behavior to a party-based experience.
Collectively, these examples illustrate design considerations in terms of progression, resource allocation, character coordination, and clear interaction of effects. They inform the development of the proposed project and the suitability of the chosen mechanics will be assessed through prototyping and playtesting.


## 10. Synthesis and Relevance to the Proposed Project

### 10.1. Literature Findings and Project Requirements
A literature review covering game design principles, roguelite mechanics, deck building systems, and multi character dynamics provides the foundational theoretical and practical basis for the proposed project. Insights drawn from traditional roguelite games (such as Slay the Spire [33], Balatro [34]) indicate that replayability, depth and player engagement are largely contingent upon risk reward loops and structures that facilitate meaningful decision making [18]. Additionally, the MDA(mechanics, dynamics, aesthetics) framework highlights that compelling player experiences emerge from the consistent integration of underlying rules and player behaviors [2].
Based on these literature findings, the project requirements have been defined as follows:  The project presents a multi faceted management system built upon three interconnected entities (soul, body, mind ) which establish interdependent health pools and specialized card decks. Unlike most turn-based card games, it employs an automated mechanism where attack and defense cards are processed continuously, necessitating careful planning and the management of functional cards. Additionally, the integration of religious beliefs and superstitions directly influences the game’s structure. 


### 10.2. Design Rationale and Research Opportunities
Transforming traditional genres into a new structure offers unique design choices and research opportunities. While games like Slay the spire focus on a single character, turn based experience and Balatro centers on score multipliers through traditional deck manipulation, our project employs a hybrid system: the simultaneous management of multiple characters combined with slot based auto battling.
The core design rationale is rooted in psychological and structural symbolism. By examining the protagonist through three distinct components the game mechanics reflect an internal identity crisis, where the loss of any single component leads to failure. This design creates a compelling risk reward dynamic regarding resource allocation and damage distribution. Additionally, the use of Tarot cards for persistent passive upgrades, alongside functional cards, provides an alternative to conventional deck  building mechanics. This approach offers a clear opportunity to investigate how player actions within semi automated combat structures influence cognitive load and strategic depth [18].


### 10.3. Implications for Implementation
Insights drawn from existing literature directly shape the project’s structure. To manage the complexity encompassing decks for three distinct characters, a wide array of functional cards and enemy statistics themed around negative personality traits, the implementation adopts a data driven approach within the unity engine. We do not rely solely on theoretical models to maintain game balance and variety; instead, we employ Agile and Lean methodologies [36] to iteratively test card synergies, slot limitations and character resilience. By tracking which cards are selected most frequently and which health bars are depleted the fastest, we continuously update and rebalance the game throughout the development process [37].



## 11. References
[1] T. Fullerton, Game Design WorkShop: A PlayCentric Approach to Creating Innovative Games, 3rd ed. Boca Raton, FL, USA: CRC Press 2014.

[2] R. Hunicke, M. LeBlanc, and R. Zubek, “MDA: A formal approach to game design and game research,” in Proc. AAAI Workshop Challenges Game AI, 2004.[Online]. Available: https://www.cs.northwestern.edu/~hunicke/MDA.pdf

[3] A. P. Lopes and B. S. da Silva, Redefining the MDA Framework-The Pursuit of a Game Design Ontology, "Information, vol. 12, no. 10, Art. no. 395, 2021.

[4] P.Sweetser and P.Wyeth, "GameFlow: A model for evaluating player enjoyment in games, "Computers in Entertainment, vol. 3, no. 3, p. 3, Jul.2005, doi: 101145/1077246.1077253.

[5] International Roguelike Development Conference, Berlin, 2008. Jeff Lait Sep. 16, 2008  [Online]. Available: https://www.roguebasin.com/index.php/Berlin_Interpretation 

[6] E. Adams and J. Dormans, Game Mechanics: Advenced Game Design. New Riders, 2012.

[7] T. Biskup, Ancient Domains of Mystery [Video game], 1994. [Online]. Available: https://www.adom.de/

[8] L. Doucet, “On Procedural Death Labyrinths,” Game Developer, Dec. 3, 2013. [Online]. Available:  https://www.gamedeveloper.com/business/on-procedural-death-labyrinths

[9] Game Informer, “All the Winners at The Game Awards 2020,” Dec. 10, 2020. [Online]. Available: https://gameinformer.com/the-game-awards-2020/2020/12/10/all-the-winners-at-the-game-awards-2020

[10] “Shifting Genres: Limits of Video Game Genre Taxonomy in Roguelikes,” in Proc. 20th Int. Conf. Foundations of Digital Games (FDG ‘25), ACM, May 9, 2025, Art. 35, pp. 1–10. [Online]. Available: https://doi.org/10.1145/3723498.3723721

[11] J. Arthimalla, “Rescripting of the Genre Through Greek Mythology in Hades,” Games and Culture, vol. 19, no. 4, 2024. [Online]. Available: https://doi.org/10.1177/15554120231170140

[12] N. Shaker, J. Togelius, and M. J. Nelson, Procedural Content Generation in Games. Springer, 2016. [Online]. Available: https://pcgbook.com/

[13] J. Juul, The Art of Failure: An Essay on the Pain of Playing Video Games. MIT Press, 2013. [Online]. Available: https://jesperjuul.net/artoffailure/about.html

[14] J. Juul, “Fear of Failing? The Many Meanings of Difficulty in Video Games,” in The Video Game Theory Reader 2, M. J. P. Wolf and B. Perron, Eds. Routledge, 2009, pp. 237–252. [Online]. Available: https://jesperjuul.net/text/fearoffailing/

[15] G. Smith, “Understanding Procedural Content Generation: A Design-Centric Analysis of the Role of PCG in Games,” in Proc. CHI ‘14, ACM, 2014. [Online]. Available: https://www.cas.mcmaster.ca/~carette/CAS761/Understanding%20PCG-A%20Design%20Centric%20Analysis.pdf 

[16] R. M. Ryan, C. S. Rigby, and A. Przybylski, “The Motivational Pull of Video Games: A Self-Determination Theory Approach,” Motivation and Emotion, vol. 30, no. 4, pp. 347–363, Dec. 2006. [Online]. Available: https://doi.org/10.1007/s11031-006-9051-8 

[17] R. Koster, A Theory of Fun for Game Design, 2nd ed. O’Reilly Media, 2013.

[18] K.Salen and E. Zimmerman, Rules of Play:Game Design Fundamentals.Cambridge, MA, USA:MIT Press, 2003.

[19] Mega Crit, “Slay the Spire,” Press Kit. Accessed: Oct. 30, 2026. [Online]. Available: https://www.megacrit.com/press-kits/slay-the-spire/

[20] Rio Grande Games, “Dominion 1st Edition.” [Online]. Available:[https://www.riograndegames.com/games/dominion1stedition/](https://www.riograndegames.com/games/dominion1stedition/?utm_source=chatgpt.com). [Accessed: Oct. 30, 2026].

[21] N. Budijono, P. Goldman, J. Maloney, J. B. Mueller, P. Walker, J. Ladwig, and R. G. Freedman, “Ludus: An optimization framework to balance auto battler cards,” Proceedings of the AAAI Conference on Artificial Intelligence, vol. 36, no. 11, pp. 12727–12734, 2022, doi:[10.1609/aaai.v36i11.21550](https://doi.org/10.1609/aaai.v36i11.21550).

[22] J. P. Zagal, J. Rick, I Hsi, “Collaborative games: Lessons learned from board games,” Simulation and & Gaming, vol. 37, no. 1, pp. 24-40, Mar. 2006, doi: 10.1177/1046878105282279

[23] C.Fernández-Vara, Introduction to Game Analysis, 3rd ed. New york, NY, USA: Routledge, 2024.

[24]Balatro,"Frequently asked questions."[Online].Available:https://www.playbalatro.com/

[25] G. N. Yannakakis and J. Togelius, Artificial Intelligence and Games, 2nd ed. Springer, 2025. [Online]. Available: https://gameaibook.org/

[26] I. Millington, AI for Games, 3rd ed. CRC Press, 2019.

[27] D. Isla, “Handling Complexity in the Halo 2 AI,” presented at the Game Developers Conference (GDC), San Francisco, CA, USA, 2005.

[28] R. Hunicke, “The Case for Dynamic Difficulty Adjustment in Games,” in Proc. 2005 ACM SIGCHI Int. Conf. Advances in Computer Entertainment Technology (ACE ‘05), Valencia, Spain, 2005, pp. 429–433. [Online]. Available: https://doi.org/10.1145/1178477.1178573

[29]  J. Gregory, Game Engine Architecture, 3rd ed. Boca Raton, FL, USA: CRC Press, 2018.

[30] J. Hocking, Unity in Action: Multiplatform game development in C#, 3rd ed. Shelter Island, NY, USA: Manning Publications, 2022.

[31] R. Nystrom, Game Programming Patterns. Genever Benning, 2014. [Online]. Available: https://gameprogrammingpatterns.com/

[32] C. P. Schultz and R. Bryant, Game Testing: All in One, 3rd ed. Dulles, VA, USA: Mercury Learning and Information, 2016.

[33] Mega Crit, “Slay the Spire,” Steam. Accessed: Oct. 30, 2026. [Online]. Available: https://store.steampowered.com/app/646570/Slay_the_Spire/

[34] LocalThunk, “Balatro,” Steam, publisher: PlayStack. Accessed: Oct. 30, 2026. [Online]. Available: https://store.steampowered.com/app/2379780/Balatro/

[35] ArtDock, “Lootbound,” Steam, publisher: Dreland Enterprises. Accessed: Oct. 30, 2026. [Online]. Available: https://store.steampowered.com/app/3091140/Lootbound/

[36] C. Keith, Agile Game Development with Scrum. Upper Saddle River, NJ, USA: Addison Wesley Professional, 2010.

[37] M. Seif El-Nasr, A. Drachen and A.Canossa, Game Analytics: Maximizing the Value of Player Data. London, UK: Springer, 2013.