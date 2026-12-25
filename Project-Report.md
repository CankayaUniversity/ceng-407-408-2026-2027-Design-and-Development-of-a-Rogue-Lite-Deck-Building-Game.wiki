## Table of Contents

- [Abstract](#abstract)
- [1. Introduction & Problem Statement](#1-introduction--problem-statement)
  - [1.1. Background and Motivation](#11-background-and-motivation)
  - [1.2. Project Overview](#12-project-overview)
  - [1.3. Core Gameplay Approach](#13-core-gameplay-approach)
  - [1.4. Project Objectives](#14-project-objectives)
  - [1.5. Problem Definition](#15-problem-definition)
  - [1.6. Key Design Challenges](#16-key-design-challenges)
    - [1.6.1. Balancing Automation and Player Control](#161-balancing-automation-and-player-control)
    - [1.6.2. Managing Character Interdependence](#162-managing-character-interdependence)
    - [1.6.3. Managing Card Interactions and Resources](#163-managing-card-interactions-and-resources)
    - [1.6.4. Maintaining Gameplay Clarity](#164-maintaining-gameplay-clarity)
    - [1.6.5. Supporting Replayability and Fair Difficulty](#165-supporting-replayability-and-fair-difficulty)
  - [1.7. Proposed Solution](#17-proposed-solution)
  - [1.8. Evaluation and Expected Outcome](#18-evaluation-and-expected-outcome)
  - [1.9. Organization of the Report](#19-organization-of-the-report)
- [2. Project Work Plan](#2-project-work-plan)
- [3. Literature & Technology Review](#3-literature--technology-review)
  - [3.1. Abstract](#31-abstract)
  - [3.2. Introduction](#32-introduction)
    - [3.2.1. Overview of the Literature Review](#321-overview-of-the-literature-review)
    - [3.2.2. Purpose of the Literature Review](#322-purpose-of-the-literature-review)
    - [3.2.3. Scope of the Literature Review](#323-scope-of-the-literature-review)
    - [3.2.4. Organization of the Literature Review](#324-organization-of-the-literature-review)
  - [3.3. Theoretical Foundations of Game Design](#33-theoretical-foundations-of-game-design)
    - [3.3.1. Game Design Principles](#331-game-design-principles)
      - [3.3.1.1. Definition of Game Design](#3311-definition-of-game-design)
      - [3.3.1.2. Core Elements of Game Design](#3312-core-elements-of-game-design)
      - [3.3.1.3. Meaningful Play and Meaningful Decision Making](#3313-meaningful-play-and-meaningful-decision-making)
    - [3.3.2. Game Mechanics, Dynamics and Aesthetics (MDA Framework)](#332-game-mechanics-dynamics-and-aesthetics-mda-framework)
    - [3.3.3. Player Experience and Engagement](#333-player-experience-and-engagement)
    - [3.3.4. Game Balance and Difficulty Design](#334-game-balance-and-difficulty-design)
    - [3.3.5. Combat Readability and Player Feedback](#335-combat-readability-and-player-feedback)
  - [3.4. Roguelike and Roguelite Game Design](#34-roguelike-and-roguelite-game-design)
    - [3.4.1. Historical Development of Roguelike and Roguelite Games](#341-historical-development-of-roguelike-and-roguelite-games)
    - [3.4.2. Roguelike vs. Roguelite](#342-roguelike-vs-roguelite)
    - [3.4.3. Procedural Content Generation](#343-procedural-content-generation)
    - [3.4.4. Run-Based Progression Systems](#344-run-based-progression-systems)
    - [3.4.5. Permadeath and Failure Mechanics](#345-permadeath-and-failure-mechanics)
    - [3.4.6. Replayability and Player Motivation](#346-replayability-and-player-motivation)
    - [3.4.7. Risk-Reward Systems](#347-risk-reward-systems)
  - [3.5. Deck-Building and Card-Based Combat Systems](#35-deck-building-and-card-based-combat-systems)
    - [3.5.1. Overview of Deck-Building and Card-Based Combat Systems](#351-overview-of-deck-building-and-card-based-combat-systems)
    - [3.5.2. Fundamentals of Deck-Building Games](#352-fundamentals-of-deck-building-games)
    - [3.5.3. Card Synergies and Strategic Decision-Making](#353-card-synergies-and-strategic-decision-making)
    - [3.5.4. Resource Management and Card Economy](#354-resource-management-and-card-economy)
    - [3.5.5. Card Upgrading, Duplication and Progression](#355-card-upgrading-duplication-and-progression)
    - [3.5.6. Card-Based Combat and Slot Automation](#356-card-based-combat-and-slot-automation)
    - [3.5.7. Balancing Card-Based Games](#357-balancing-card-based-games)
  - [3.6. Multi-Character and Cooperative Mechanics](#36-multi-character-and-cooperative-mechanics)
    - [3.6.1. Single-Player Character Control and Role Specialization](#361-single-player-character-control-and-role-specialization)
    - [3.6.2. Shared Resources and Combat Slots](#362-shared-resources-and-combat-slots)
    - [3.6.3. Character Interdependence and Synergy](#363-character-interdependence-and-synergy)
    - [3.6.4. Multi-Character Health and Failure Conditions](#364-multi-character-health-and-failure-conditions)
  - [3.7. Narrative Design and Symbolism in Games](#37-narrative-design-and-symbolism-in-games)
    - [3.7.1. Narrative Design and Gameplay Integration](#371-narrative-design-and-gameplay-integration)
    - [3.7.2. Symbolic Character Design through Mind, Body and Soul](#372-symbolic-character-design-through-mind-body-and-soul)
    - [3.7.3. Tarot Symbolism in Interactive Media](#373-tarot-symbolism-in-interactive-media)
  - [3.8. Artificial Intelligence in Game Development](#38-artificial-intelligence-in-game-development)
    - [3.8.1. Game AI Fundamentals](#381-game-ai-fundamentals)
    - [3.8.2. Enemy Behavior Modelling](#382-enemy-behavior-modelling)
    - [3.8.3. Finite State Machines and Behavior Trees](#383-finite-state-machines-and-behavior-trees)
    - [3.8.4. Rule-Based Decision Systems](#384-rule-based-decision-systems)
    - [3.8.5. Adaptive Difficulty and AI Balancing](#385-adaptive-difficulty-and-ai-balancing)
    - [3.8.6. AI Techniques Relevant to the Proposed Game](#386-ai-techniques-relevant-to-the-proposed-game)
  - [3.9. Game Development Technologies and Tools](#39-game-development-technologies-and-tools)
    - [3.9.1. Game Engine Selection](#391-game-engine-selection)
    - [3.9.2. Data Driven Game Design](#392-data-driven-game-design)
    - [3.9.3. Game State Management and Save Systems](#393-game-state-management-and-save-systems)
    - [3.9.4. Testing and Performance Optimization](#394-testing-and-performance-optimization)
  - [3.10. Review of Existing Games and Related Work](#310-review-of-existing-games-and-related-work)
    - [3.10.1. Slay the Spire](#3101-slay-the-spire)
    - [3.10.2. Balatro](#3102-balatro)
    - [3.10.3. Lootbound](#3103-lootbound)
    - [3.10.4. Comparative Analysis of Existing Game Mechanics](#3104-comparative-analysis-of-existing-game-mechanics)
  - [3.11. Synthesis and Relevance to the Proposed Project](#311-synthesis-and-relevance-to-the-proposed-project)
    - [3.11.1. Literature Findings and Project Requirements](#3111-literature-findings-and-project-requirements)
    - [3.11.2. Design Rationale and Research Opportunities](#3112-design-rationale-and-research-opportunities)
    - [3.11.3. Implications for Implementation](#3113-implications-for-implementation)
  - [3.12. Identified Gaps](#312-identified-gaps)
  - [3.13. Conclusion](#313-conclusion)
- [4. Product Vision & Scope](#4-product-vision--scope)
  - [4.1. Overview](#41-overview)
    - [4.1.1. Purpose](#411-purpose)
    - [4.1.2. Product Summary](#412-product-summary)
  - [4.2. Product Vision](#42-product-vision)
    - [4.2.1. Vision Statement](#421-vision-statement)
    - [4.2.2. Problem and Opportunity](#422-problem-and-opportunity)
    - [4.2.3. Value Proposition](#423-value-proposition)
  - [4.3. Target Users and Context](#43-target-users-and-context)
    - [4.3.1. Primary Users](#431-primary-users)
    - [4.3.2. Secondary Participants and Stakeholders](#432-secondary-participants-and-stakeholders)
    - [4.3.3. Usage Environment](#433-usage-environment)
  - [4.4. Main Features](#44-main-features)
    - [4.4.1. Run Preparation and Tarot Equipment](#441-run-preparation-and-tarot-equipment)
    - [4.4.2. Three Aspects and Mutual Protection](#442-three-aspects-and-mutual-protection)
    - [4.4.3. Shared Slots and Semi-Automatic Combat](#443-shared-slots-and-semi-automatic-combat)
    - [4.4.4. Utility Card’s Life Cycle](#444-utility-cards-life-cycle)
    - [4.4.5. Tarot Unlocking and Persistent Progression](#445-tarot-unlocking-and-persistent-progression)
    - [4.4.6. Path Rooms and Boss Encounters](#446-path-rooms-and-boss-encounters)
  - [4.5. User Stories](#45-user-stories)
  - [4.6. Scope Boundaries](#46-scope-boundaries)
    - [4.6.1. Development Scope and Game Environment](#461-development-scope-and-game-environment)
    - [4.6.2. Card System and Game Mechanics](#462-card-system-and-game-mechanics)
    - [4.6.3. Interface Design and Demo Implementation](#463-interface-design-and-demo-implementation)
    - [4.6.4. Scope Summary](#464-scope-summary)
  - [4.7. Use Case Model](#47-use-case-model)
  - [4.8. Conclusion](#48-conclusion)
- [5. System Architecture & Design Decisions](#5-system-architecture--design-decisions)
  - [5.1. Overview](#51-overview)
  - [5.2. High-Level Architecture](#52-high-level-architecture)
    - [5.2.1. Architecture Diagram](#521-architecture-diagram)
    - [5.2.2. Layers and Dependencies](#522-layers-and-dependencies)
  - [5.3. Module Design](#53-module-design)
    - [5.3.1. Rules Layer](#531-rules-layer)
    - [5.3.2. Content Layer](#532-content-layer)
    - [5.3.3. Presentation and Application Layers](#533-presentation-and-application-layers)
  - [5.4. Key Flows](#54-key-flows)
    - [5.4.1. Card Move Request](#541-card-move-request)
    - [5.4.2. Turn Resolution](#542-turn-resolution)
    - [5.4.3. Scene Flow](#543-scene-flow)
  - [5.5. Deployment and Runtime Environment](#55-deployment-and-runtime-environment)
  - [5.6. Design Decisions](#56-design-decisions)
  - [5.7. Risks and Open Points](#57-risks-and-open-points)
  - [5.8. Conclusion](#58-conclusion)
- [6. Conclusion & Discussion](#6-conclusion--discussion)
- [7. References](#7-references)
- [Appendix A: Mandatory Project Report Supplement Form](#appendix-a-mandatory-project-report-supplement-form)
  - [1. Basic Science, Mathematics, and Computer Engineering Foundations (PÇ2)](#1-basic-science-mathematics-and-computer-engineering-foundations-pç2)
  - [2. Independent & Lifelong Learning — Newly Learned Tools and Techniques (PÇ4, PÇ11)](#2-independent--lifelong-learning--newly-learned-tools-and-techniques-pç4-pç11)
  - [3. Changes to Proposed Techniques, Resources, and Tools (PÇ4)](#3-changes-to-proposed-techniques-resources-and-tools-pç4)
  - [4. Limitations of Techniques, Resources, and Tools (PÇ4)](#4-limitations-of-techniques-resources-and-tools-pç4)
  - [5. Addressing Future Requirements (PÇ3)](#5-addressing-future-requirements-pç3)
  - [6. Realistic Constraints and Conditions (PÇ3)](#6-realistic-constraints-and-conditions-pç3)
  - [7. Individual Team Member Contributions (PÇ8)](#7-individual-team-member-contributions-pç8)

## Abstract

This report presents the design of a 2D, single-player roguelite deck-building game developed with Unity. The player controls three parts of one person, Soul, Body and Mind, inside a dream. Each part has its own health bar and its own cards, and the run ends when any one of the three health bars reaches zero.

The main design problem is to reduce repetitive attack commands without taking meaningful decisions away from the player. The proposed solution is a slot-based combat system. Attack and defense cards placed in shared slots work automatically every turn, while the player manages functional cards, protects the three characters and can request a pause between turns.

The report covers the problem statement, the work plan, the literature and technology review, the product vision and scope, and the system architecture. The architecture separates the game rules from the Unity-dependent parts, so the rules can be tested without opening a scene. The first deliverable is a playable mini demo, which will be used for testing and balancing in the next stage of the project.

## 1. Introduction & Problem Statement

### 1.1. Background and Motivation

Video games are the product of software development, interactive design and storytelling, combined to provide an engaging experience for players. There are many game genres that deal with making strategic choices under different challenges, card combinations and progression across multiple sessions of play (e.g, roguelite and deck-building games).

Players can develop different strategies by choosing and improving cards with deck-building systems [1]. Procedural content generation can create variation between runs by generating different game content [2]. However, melding these systems is a design challenge. Players need meaningful control of their actions whilst juggling multiple cards, resources and changing conditions of combat [3]. While repetitive manual actions may be eliminated, too much automation can reduce player involvement.

The goal of this project is to explore a combat system that still allows for strategic gameplay while reducing repetitive attack commands. The goal of the project is to find a balance of automation, player control and tactical decision making by combining automated attacks with active card management.

### 1.2. Project Overview

This project is a 2D roguelite deck-building game that is created with the Unity game engine. The game is set in a dream-like environment and focuses on three interconnected aspects of a single character: Soul, Body, and Mind.

Each aspect has its own health bar, abilities and card-related mechanics. Their roles are different but they must cooperate to survive. If any aspect's health reaches zero, the current run is over. This condition encourages players to think of survival of the whole group rather than only the strength of offense.

The game explores negative traits and harmful habits through its routes and boss encounters. Each run includes challenges and choices related to these themes. During the initial stage of progression, players choose routes they have not yet completed and adapt their strategies to the mechanics of their chosen route.

In addition, Tarot cards will also be added to the gameplay, with passive and specialized effects. The symbolic meanings of the cards advance the narrative themes of the game, especially the relationship between various aspects of the self and the process of self-acceptance. The project aims to weave these narrative elements into gameplay mechanics, so that the player’s choices reflect both the strategic challenges and the central theme of interdependence between characters.

### 1.3. Core Gameplay Approach

The proposed combat system combines the automated attacks with strategic management of the cards and combat slots. Attack cards go into attack slots, and they do their stuff automatically when combat turns pass. Players do not keep activating attacks; instead, they focus on how to position their cards, manage functional effects, and defend their characters.

Attack, defense and functional cards share combat slots. This introduces capacity limitations and means players must choose which abilities to keep active. Functional cards can change the combat conditions, assist other cards, or adjust the power of attacks and defenses.

The system also distinguishes between card categories. Functional cards use a draw-and-discard cycle, while attack and defense cards operate outside this cycle. Primary attack and defense cards can be upgraded, and copies preserve the properties of their source cards at the time of duplication.

Combat turns progress automatically, but players can request a pause. This ends the active turn, and then enters a waiting state. The player can change the combat setup before proceeding. The design is intended to make combat less repetitive by keeping the decisions concerning timing, card combinations, resource management, and character survival.

### 1.4. Project Objectives

This project is primarily about designing, implementing and testing a playable roguelite deck-building game with automated combat and meaningful strategic control. The project will implement a combat system where players can influence the outcome of the battle by using functional cards, making defensive choices and managing shared combat slots.

The secondary goal is to build a multi-character system where Soul, Body and Mind can each contribute to gameplay in different ways, but still need to rely on each other to survive. The project also seeks to develop a progression structure that facilitates repeated attempts, strategic experimentation and different combinations of cards. The progression through the game will be tied to the story through Tarot effects and based encounters. Technically, the project will be focused on implementing reliable game-state management, card interactions, combat transitions and progression handling in Unity.

The first milestone in development is a playable demo, featuring the core combat system, a representative path based on traits, and the final boss of that path. The effectiveness of the implemented systems will be tested and iteratively improved.

### 1.5. Problem Definition

The biggest challenge in designing card-based combat is figuring out how to make sure that player control is meaningful, but not overly repetitive. In many card-based combat systems, the players must choose and play individual actions. This gives a player direct control, but repeating basic tasks can make other strategic decisions less meaningful. Fully automated systems have a different problem regarding player agency in combat. They can make it so the player cannot influence combat after the initial setup. The proposed project addresses this design problem by combining automated attack execution with active management of functional and defensive cards.

A second challenge concerns the coordination of three interconnected character aspects. The health values of Soul, Body and Mind are all individual to each other and the loss of any one of them will cause the entire run to fail. Therefore, a strategy of solely dealing maximum damage may not be enough for success. The player must balance offensive power, defensive readiness, shared combat resources, and the survival of all three.

So the real challenge of this project is to develop a combat system that allows for automation, strategic card management, and character interdependence while maintaining player engagement and not introducing unnecessary mechanical complexity.

### 1.6. Key Design Challenges

#### 1.6.1. Balancing Automation and Player Control

The combat should avoid repetitive input, while still providing meaningful choices for the player. Automated attacks should not override player actions. Functional cards, defensive abilities, and changes to combat slots should give you opportunities to affect the outcome of a battle.

#### 1.6.2. Managing Character Interdependence

Each of the three aspects of the character has its own health bar, but the same failure condition. This is a balancing act between character power and group survival. The system needs to allow different characters to play strategically without rendering one element more important than the others all the time.

#### 1.6.3. Managing Card Interactions and Resources

Shared combat slots impose limits on the number of abilities that can remain active. Upgrades, duplication and functional effects on cards add more interactions that can lead to powerful combos. In these systems, some strategies might be too powerful or will make other strategies useless. So you have to balance them out.

#### 1.6.4. Maintaining Gameplay Clarity

Combat can be hard to follow due to automated turns and multiple active card effects. Players need to know what active abilities are, what threats are coming, how much health the character has and what state the combat is in. The delayed pause mechanism should also be communicated clearly so players know when the game will pause and when their changes will take effect.

#### 1.6.5. Supporting Replayability and Fair Difficulty

The game should have enough variety from run to run and provide challenges that are fair and understandable. A variety of trait-based paths should encourage strategic adaptation without creating situations where a player has no reasonable opportunity to succeed. Progression and failure conditions should be the same in combat encounters as they are in other gameplay events.

### 1.7. Proposed Solution

The project proposes a slot-based combat system to alleviate these problems, separating automated attack execution from active strategic management. Players will assign attack cards to combat slots, while functional and defensive cards will allow for opportunities to modify combat conditions, improve character survival, and create combinations between different abilities. With the shared slot system, resource allocation decisions will be introduced. Activating additional abilities will be a consideration of the benefits versus the limited capacity available in combat.

The three-character structure will also promote further strategic cooperation. You are not just attacking people and that’s it; each has its own health bar so you have to manage incoming damage and protection.

The game will also have sin-themed encounters with different behavioral requirements. For example, Pride is intended to discourage over-reliance on a single aspect of the character, while Lust increases the importance of Mind’s active contribution. The roguelite progression system will provide variation through different paths, encounters and card-based choices. Ongoing development between runs will be enabled by persistent unlocks like Tarot-based progression.

During the implementation of the combat states, card behavior, character interactions and progression data, Unity will be used. Unresolved numerical values and detailed interaction rules will be refined during prototyping rather than as finalized mechanics.

### 1.8. Evaluation and Expected Outcome

The proposed system will be tested functionally, through gameplay observation and iterative balancing. Functional testing will cover correctness of combat interactions, card placement, automatic turn progression, pause and resume behaviour, and failure conditions.

We will be spotlighting the three-character health system. The game should end correctly when any character's health reaches 0. This includes when damage occurs outside of combat.

Gameplay testing will check that players understand how to use the combat interface, know what active card effects are, and can make meaningful decisions, since the attacks are automated. Tests of balancing will check the effectiveness of various card combinations, defensive strategies and shared slot setups. These tests will reveal dominant strategies, useless skills and encounters that don’t give the players enough time to react.

We hope to see a working Unity demo that demonstrates the core combat mechanics, character interdependence, card progression and a representative trait-based route with an end boss.

The project does not assume that the proposed mechanics automatically increase player engagement. Instead they will be tested and subject to player feedback to see how they work and what could be better. Ultimately, the project is to demonstrate the marriage of automated combat and active card management in a coherent roguelite deck-building system.

### 1.9. Organization of the Report

The rest of this report is organized as follows. Section 2 presents the project work plan. Section 3 reviews the literature and the technologies related to the project. Section 4 defines the product vision, the target users, the main features, the user stories and the scope. Section 5 explains the system architecture and the main design decisions. Section 6 concludes the report and discusses the next steps, and Section 7 lists the references.

## 2. Project Work Plan

The project work plan covers the 14 weeks of the fall semester, from 28 September 2026 to 3 January 2027. The work is divided into 26 work packages. Figure 1 shows the planned weeks of each package in three groups: documentation and design, development, and testing and delivery.

<img width="2200" height="1672" alt="Figure_1_gantt" src="https://github.com/user-attachments/assets/674a6f1e-0552-4ce3-aabd-905f1c0d2e0f" />

*Figure 1. Gantt chart of the project work plan.*

The first six weeks focus on the problem definition, the literature review, the game design and the product scope. Development starts with the Unity project and the data model, continues with the combat core, and then moves to the card system, enemies, tarot cards and path content. Testing starts in week 9 and runs in parallel with development, so that problems are found while the related systems are still being built. The last two weeks are reserved for the report, the demo package and the presentation.

Four checkpoints are used to follow the plan. They are listed in Table 1.

| Checkpoint | Dates | Target |
| --- | --- | --- |
| Week 6 | 2–8 November | Documents and scope are clarified |
| Week 8 | 16–22 November | First integration of separate health bars, slots and automatic turns |
| Week 11 | 7–13 December | First integration of the card cycle, two enemies and tarot cards |
| Week 14 | 28 December – 3 January | End-of-semester demo, tests and report |

*Table 1. Checkpoints of the work plan.*

## 3. Literature & Technology Review

### 3.1. Abstract

The main purpose of this project is to create a strategy card game where players fight enemies using their own actions, and there are many different routes. It is a single-player roguelite game. The game has paths representing different negative personality traits and tarot cards which let the player move between the paths. The project provides a good quality gaming experience, combining an original story with good mechanics.

### 3.2. Introduction

#### 3.2.1. Overview of the Literature Review

A literature review is a systematic examination of previous research, theories, and approaches within a specific academic field. This process facilitates the development of a theoretical structure, the identification of gaps in existing research, and the enrichment and evaluation of future research and development endeavors. This section outlines the objectives, scope, and structure of a literature review.

#### 3.2.2. Purpose of the Literature Review

The purpose of this literature review, conducted for our project, is to examine existing academic studies and relevant research concerning the design and development of digital games. It covers research focused on the techniques employed, game dynamics, and the player experience. The objective is to evaluate these studies both collectively and individually.

#### 3.2.3. Scope of the Literature Review

This part of the study examines how digital games are designed and developed. It explores the fundamental principles of game design—specifically those aimed at sustaining the interest and curiosity of players—while also addressing the operational mechanics of games within this genre. Furthermore, the study investigates elements essential to the narrative structure, such as the use of cards, the development of characters along a timeline, and the various components employed in the game’s storytelling. The analysis draws upon contemporary games as points of reference, incorporating both academic research and practical, hands-on approaches to the subject matter.

#### 3.2.4. Organization of the Literature Review

The literature review synthesizes various topics for examination. Beginning with the foundational principles of game design, it proceeds to analyze how games are approached across a wide range of different fields; it compares, distills, and presents current, academically significant studies to highlight the similarities and differences among them.

### 3.3. Theoretical Foundations of Game Design

In this section of the literature review, the fundamental requirements of game design will be examined, and the approaches used in strategy-based and card-based games will be explored and discussed. The primary focus in this section is on how the work is conducted, how the rules of the game are designed, how strategic decisions are formulated and emerge, and the impact of audiovisual data on the continuity of the game. Furthermore, elements that could contribute to the creation of attack, defense, and utility cards—within the project’s three main categories of mind, body, and spirit—will also be examined.

#### 3.3.1. Game Design Principles

##### 3.3.1.1. Definition of Game Design

In game design, development is refined by progressing alongside the player’s experiences. Game design encompasses a wide range of elements, including mechanics, decision-making processes and their implementation within the game, the definition of objectives, and development that aligns with the project’s scope [4]. A successful game cannot be created solely by defining actions; beyond actions, one must also carefully select mechanics, animations, and goals. High quality in sound, characters and animation further elevates the overall quality of the game design. The relationships between these actions, the narratives, and the overall coherence of these experiences are of great importance. In strategy-based games like ours, a consistent experience is crucial—not only because it allows players to easily follow the flow of the game, but also because it helps foster a sense of competition.

##### 3.3.1.2. Core Elements of Game Design

The components of game design consist of goals, rules, resources, conflict, player actions, feedback, and outcomes. The quality of these features has a significant impact on how players develop their strategies. One way to determine the quality of the game is to examine it as a whole. Maintaining this overall cohesion is one of the most essential qualities a game should possess, as consistency and quality are vital. If a game has technical competency, that game is also truthful and consistent. This, along with many other factors, plays a role in the fundamental building blocks of a game. A game is influenced and shaped by numerous elements.

##### 3.3.1.3. Meaningful Play and Meaningful Decision Making

For a meaningful gaming experience, actions and their consequences must be understandable; furthermore, they need to be integrated into the overall design of the game. Like any other type of game, card games require a sense of meaningful gameplay. Creating a meaningful gameplay landscape is not just about making decisions based on cards alone or focusing on any single component; it depends on a variety of vectors-such that advantages, disadvantages, player experiences, and outcomes. Furthermore, even if individual cards are powerful, they only gain true meaning when used in combination-integrating with game design, mechanics, timing and strategy to form a cohesive whole. This is how one achieves a meaningful and consistent impact.

#### 3.3.2. Game Mechanics, Dynamics and Aesthetics (MDA Framework)

MDA is a game design framework developed in 2004, with the acronym standing for "Mechanics, Dynamics, and Aesthetics." It was introduced by Zubek, Hunicke, and LeBlanc. To explain each component in turn: "mechanics" refers to the fundamental rules of a game and the actions that players can perform during gameplay. Dynamics and mechanics emerge from the interaction between the established rules of a game and the observations, experiences, and strategies of the players, ultimately shaping player behavior. Aesthetics, on the other hand, draw upon a more emotional experience. In this context, the emotions players feel during gameplay—such as excitement, fear, satisfaction, tension, or ambition—govern many of the qualitative aspects of the experience [5].

To consider these three components separately is as much of a mistake as thinking of the parts of the human body in isolation. The MDA model prioritizes user experience and establishes the necessary rules; [5], [6]. However, these rules are merely like a skeleton. For them to truly take shape—to be "fleshed out"—the role of player behavior and the impact of player experiences become critically important. Engaging with the interplay of soul, body, and mind requires dynamics, mechanics, and aesthetics. Furthermore, these themes can be used to add depth to the cards and to ensure a cohesive integration of mechanics, dynamics, and aesthetics. Games are built upon pleasures or vulnerabilities. Since people derive more enjoyment from things that are less than perfect, a well-designed algorithm—along with a comprehensive MDA (Mechanics, Dynamics, Aesthetics) framework—makes success inevitable. While these are not the only factors, they carry significant weight.

#### 3.3.3. Player Experience and Engagement

It is the precise term for the transformation of every impact a player encounters during gameplay into an overall experience. This encompasses a wide range of effects—most notably the "player experience"—and includes various emotions such as enjoyment, motivation, or fear, as well as the actions that stem from these feelings, such as taking responsibility for the consequences of one's decisions or experiencing a sense of success or failure. These elements are supported within the game by both internal and external factors. External factors consist of aspects that developers can influence or alter, whereas internal factors focus on emotions—which can vary significantly, even within the same individual player. Concepts such as flow theory, the GameFlow model, and player agency offer different perspectives on the player experience, each advocating for its own distinct approach [7]. Player agency allows a player to understand and accept the consequences of their own decisions, fostering a deeping connection to the game. If a game’s mechanics are either lacking or so overly complex-yet unintelligible-that a player cannot grasp the significance of the choices they make, then those mechanics and dynamics are fundamentally inadequate. No game designers design this. A game designed for the player can compherened and experience-a space where they can adjust their decisions and, at times, even anticipate the outcomes of their choices. Beyond these, one of the most valuable factors is replayability. It is important to carefully design the game so that variations in the number of cards, shifts in their meanings, and changes in their sequences result in different outcomes.

#### 3.3.4. Game Balance and Difficulty Design

In games, the intention is not to explain everything to the player or to fully satisfy their curiosity right away. Instead, the goal is to keep the player’s curiosity alive as they progress gradually. Game mechanics are refined through in-game testing, and maintaining game balance is of great importance.

#### 3.3.5. Combat Readability and Player Feedback

The player should be able to perceive a coherent narrative by synthesizing the core elements within the game. Visuals, sound, effects, and cards help the player gain a better understanding of the story. It is also important for the player to be able to provide feedback, as this serves as evidence that the game is comprehensive.

### 3.4. Roguelike and Roguelite Game Design

#### 3.4.1. Historical Development of Roguelike and Roguelite Games

The term "roguelike" comes from the 1980 game Rogue. It has randomly generated dungeons, turn-based movement and permadeath, which means the game is lost when the character dies. The most widely used definition of the genre, the Berlin Interpretation, lists random environment generation, permadeath, turn-based gameplay, movement on a grid,non-modal play, where every action is available in the same mode, complexity, resource management, hack’n’slash, and exploration [8].

The classic roguelikes are the free, text-based games that followed Rogue. The Berlin Interpretation names five of them as the canon of the genre: Rogue, NetHack, Angband, ADOM and Crawl [1]. NetHack (1987), the successor of Hack (1982), is a good example of the genre’s “complexity” factor, where items and monsters interact in many ways [8]. ADOM (1994) has a main story about stopping the forces of Chaos and many quests [9].

After 2008, a wave of independent games made the genre popular again [10]. Some of these games have also won major awards: Hades (2020) won “Best Independent Game” and “Best Action Game” at The Game Awards 2020, an annual ceremony for the video game industry [11].

#### 3.4.2. Roguelike vs. Roguelite

Roguelite games take only some features of roguelikes, mainly randomness and permadeath, and use them in other kinds of games such as platformers, action games or card games [10]. The genre grew with independent games after 2008, such as Spelunky (2008), FTL (2012) and Rogue Legacy (2013) [10]. Today, the most common way to tell a roguelite from a roguelike is meta-progression: in a roguelite, something stays after a run ends, such as unlocked items or permanent upgrades [12]. Hades (2020) goes even further: each death also moves the story forward [13]. Our game is a roguelite: it does not follow most of the Berlin factors (for example, there is no grid and the player controls three characters), and some progress, such as unlocked Tarot cards and defeated bosses, stays between runs.

#### 3.4.3. Procedural Content Generation

Procedural content generation (PCG) is “the algorithmic creation of game content with limited or indirect user input” [2]. PCG can be used to create many kinds of content, such as levels and maps, items, or the type and placement of enemies, as in Diablo [2]. This way, each new game can feel different from the previous one. PCG is used for several reasons: it reduces production cost and time, increases replayability and makes it possible to create content that adapts to the player [2]. We will use PCG in several places in our game: A thematic path is randomly chosen from the thematic paths that have not been defeated yet, a branching map is generated for each path, and the reward options change from run to run.

#### 3.4.4. Run-Based Progression Systems

In run-based games, progression happens on two layers: in-run progression and meta-progression. In-run progression is the growth the player gains during a single run, such as new cards or upgrades, and it is lost when the run ends. Meta-progression is the progress that stays after a run ends, such as unlocked cards or permanent upgrades, and carries over to the next runs [12].

Meta-progression gives the player a reason to start a new run even after losing. It can take different forms: permanent upgrades that make the next run easier, as in Rogue Legacy; new options added to the pool, such as new cards in Slay the Spire; and story progress, as in Hades [13].

In our game, in-run progression comes from the cards and upgrades the player gains during a run. Meta-progression comes from Tarot cards unlocked through quests and Body cards unlocked for later runs. Defeating the boss at the end of a path also removes that path from the pool and moves the story forward.

#### 3.4.5. Permadeath and Failure Mechanics

Permanent death (permadeath) is a defining feature of the roguelike genre. In a roguelike, when a player dies, they are sent back to the beginning of the game, and since save files are deleted the moment they are loaded, a lost game cannot be recovered [8]. Because the environment is randomly generated every time, starting over does not mean repeating the same content [8].

Jesper Juul calls this the paradox of failure: people generally avoid failure, yet they willingly play games in which they fail again and again [14]. He describes games as “the art of failure”, because they let players fail, try again and learn from it [14]. Failure also makes players rethink their strategy, and players like a game more when they see themselves, not the game, as responsible for their failure [15].

Jesper Juul also describes four types of punishment for failure: losing health, losing a life or retry, game over, and setback, which means replaying part of the game or losing abilities [15]. Permadeath combines game over with a large setback, as everything gained during a run is lost. Roguelite games soften this setback through meta-progression, since some unlocks stay for the next runs (see Section 3.4.4).

In our game, failure is built around three separate health bars, one each for the Soul, the Body and the Mind. If any one of these bars reaches zero, the run is lost. There is no revival, and the player cannot continue with the other two characters. The separate bars represent the fragmented state of the main character, while the shared loss condition reminds the player that the Soul, the Body and the Mind are parts of a single person, and losing any of them is not acceptable. When a run is lost, the player returns to the preparation phase. However, bosses that were already defeated stay defeated.

#### 3.4.6. Replayability and Player Motivation

In the roguelike genre, the most significant aspect is replayability. According to Gillian Smith, while replayability is the primary reason for employing procedural generation, it is not the only one [16]. Random generation is necessary to ensure that each game session differs from the others; however, to refine this randomness and provide the player with a sense of progression, it is essential to incorporate additions that carry over between sessions.

According to self-determination theory, competence, autonomy, and relatedness determine the appeal of video games [17]. In the "roguelike" genre, defeats compel players to re-evaluate their strategies [15]. Raph Koster defines entertainment as "the process of learning patterns" [18]. Since our game is a single-player experience, relatedness plays a more secondary role.

#### 3.4.7. Risk-Reward Systems

A risk-reward system asks the player to choose between a safe option and a riskier with a greater reward. Salen and Zimmerman call this meaningful play: a decision is meaningful when the player can see the connection between their action and its outcome, and when that outcome affects the rest of the game [3].

In roguelike and roguelite games, risk-reward choices are often built into the map and the encounters. In the game Slay the Spire, players may choose to battle dangerous elite enemies for better rewards [19]. In our game, the branching map structure is designed to display room types and known risks in advance, enabling players to make informed decisions. We believe this will allow players to develop better strategies and act accordingly, based on their current situation.

### 3.5. Deck-Building and Card-Based Combat Systems

#### 3.5.1. Overview of Deck-Building and Card-Based Combat Systems

In deck-building and card-based combat games, players choose which cards to add to their decks and how to utilize those cards in combination with one another. For instance, a player must decide which cards to upgrade—provided they have sufficient resources (or in-game currency)—while ensuring that these upgrades align with the rest of the card combinations in their deck.

According to research by Adams and Dormans [1], games with distinct dynamics and objectives only become truly meaningful when played in conjunction with one another. In the game we have designed, the player constructs a deck that supports the elements of Spirit, Body, and Mind; these three components function in tandem. During combat, the player must determine when to deploy specific functional cards and how to defend their team.

#### 3.5.2. Fundamentals of Deck-Building Games

In deck-building games, players gradually come to understand the game's objective while simultaneously developing their own strategies over time. They can add new cards to their decks, remove cards they no longer need, or upgrade the cards they wish to keep. For instance, in games like Dominion and Slay the Spire, a choice made during the early stages of the game can influence which cards a player draws or which actions they can perform in later turns [20], [19].

Our game features three main types of cards: attack, defense, and what we term "functional" cards. Attack cards are triggered automatically during combat, whereas the player decides when to use functional cards. The intention here is to grant the player a degree of control during battle. Additionally, Tarot cards provide various bonuses that support the player's progress.

#### 3.5.3. Card Synergies and Strategic Decision-Making

Card synergy refers to a situation where a set of cards performs better when played together than they would individually. Therefore, players should experiment with various combinations to discover the most logical and powerful card pairings. Salen and Zimmerman (2003) note that the way game rules interact with one another can create a complex and meaningful gaming experience [3]. Functional cards can strengthen defenses, alter combat conditions, or boost the power of automatic attacks. We are currently in the process of designing two specific cards: "Evil Eye" and "Hex."

#### 3.5.4. Resource Management and Card Economy

Resource management refers to the process of deciding how to utilize available resources when they are limited. According to Adams and Dormans (2012), resources in a card-based game can encompass health status, combat abilities, the cards currently held, and the actions a player can perform [1]. In our game, Soul, Body, and Mind share a common set of categories: "Attack," "Defense," and "Utility." The player decides which abilities to employ.

Each character has their own health indicator, and the game ends if any character’s health is depleted. For instance, when the health of the "Body" character decreases, the player must review the cards remaining in their hand; they need to strike a balance between ensuring the team continues to deal damage and protecting the "Body" character.

#### 3.5.5. Card Upgrading, Duplication and Progression

In our game, players can build their decks in a variety of ways as they progress. They can upgrade Attack and Defense cards or create copies of them. A copy retains the attributes of the original card at the moment it was created; for instance, if a player increases a card's damage value and then creates a copy, the new copy will also deal higher damage. Conversely, copies created before an upgrade will retain the original, lower damage values.

Players can modify an attack card’s damage, attack speed, damage type, or elemental properties. We are also considering a "Legendary" effect that would allow players to use copies without occupying combat slots. Throughout the development process, we will test how upgrades and copies interact with one another. These tests will provide players with compelling reasons to choose between a more powerful card and an additional copy, while also helping us establish clear boundaries.

#### 3.5.6. Card-Based Combat and Slot Automation

In typical card-based combat, players generally take turns playing cards from their hands. The proposed game is a slot-based mechanism in which equipped attack cards automatically take actions. Players primarily play operational and defensive cards to control combat, improve attacking power, and protect their characters.

Combat proceeds automatically, and attack speed determines how many attacks are performed each round. If the player requests a break, the current turn is finished and the game goes into a preparation phase. The method is designed to reduce redundancy, while still giving the player plenty of agency. Hunicke et al. (2004) claim that it is important to evaluate gameplay systems in terms of the link between game mechanics and player experience [5].

#### 3.5.7. Balancing Card-Based Games

Game balancing means to keep a large variety of strategies to be a viable choice, while making sure the game is not too easy or too difficult. In card systems, one must consider the power of individual cards, the relationships between them, the available resources, and the effects on progression. Automated testing and optimization can be effective in reaching equilibrium in card-based autobattlers (Budijono et al., 2022) [21].

The proposed game is balanced by the effectiveness of functional cards, the number of attacks, the ability to defend, the limitations of shared slots and the durability of the characters. We will use playtesting and iterative changes to find overpowered combinations, bad cards and unbalanced battles. The aim is to preserve strategic diversity, while keeping the automated combat fun, understandable and challenging.

### 3.6. Multi-Character and Cooperative Mechanics

#### 3.6.1. Single-Player Character Control and Role Specialization

Single player card games mostly depend on a deck or one controllable character. Slay the Spire provides a good example of a single-player deck-building game with specialized sets of cards [5]. In our game, the identity crisis of the main character leads to a split of his personality. Soul, Mind and Body are those pieces of his personality. The player controls every single one of those characters. Each character has various decks, cards and tarot cards.

Every character has their own role in combat. Mechanics like tanking damage for the team or giving most of the damage are also there in our game but not like in other games. Three characters share those duties based on what they build on that run. Which means Role Specialization is not restricted to a character, instead adapting to the enemy and achieving victory through changing strategy is supported in our game.

Each of the characters is controlled by a single player of the game which supports collaborative design. Research on collaborative games provides a useful initial point for examining cooperation as a design problem [19]. That research works on interactions among players but in this game cooperation among characters controlled by just a player. The application of design requires playtests.

#### 3.6.2. Shared Resources and Combat Slots

Most of the resources are shared among the three characters: Health bars, mana system to play cards, transferred gold during run… Each of them are shared because of the main theme of the game.

The main mechanic of the game is adjusting the health bars of each character and trying to prevent down to zero any of them. The death of a character leads to the lose condition of the game. Even though they act like one health bar when it comes to lose condition it is not the same during gameplay. Each of the characters have their own personal health bar. Sharing damage, helping other characters with low health and splitting deadly damage is a contrived main mechanic of the defensive side of the game. There are also the attacking side and the utility side of the game which every single of them controlled by slots.

Slots are destined to be filled by cards. There are three kinds of slots: Attack, Defense and Utility. Same as the card types. Each type of card must be inserted into the designated slot for itself. Attack and Defense slots are works in idle state. Every turn automatically plays cards. Attack and defense slots do not consume cards which means if a card played to those slots works until lost or the player disables it. Unlikely Utility slot consumes card after destined turns and sends it to discard pile. If a player wants to play the same utility card again, they must wait until the turn of the cards to draw pile. Only utility cards go through that circulation.

#### 3.6.3. Character Interdependence and Synergy

The MDA framework distinguishes the implemented rules of a game, the acts that come together during gameplay, and the experiences designed for the player [22]. Using Mind, Body and Soul together with harmony is designed gameplay to complete runs. Building just one strong character is a possibility but not recommended because losing just one of the health bars triggers the lose state of the game.

Character interdependence occurs when the actions or status of one character affect the choices of other characters. Synergy happens when abilities work well together and give benefits when used together. Such relationships may be described as protection, allocation of resources or interplay of offensive and supportive actions.

The design of such relationships requires attention to the usefulness for the individual as well as the collective performance. Every character should have something to offer. The player should be able to know what happens when they combine their abilities. The proposed project explores these relationships via card-based interactions and flexible roles. Playtesting will address if the different combinations offer useful strategic choices, as well as if the effects of those combinations are communicated clearly.

#### 3.6.4. Multi-Character Health and Failure Conditions

As mentioned at the 3.6.2 part of the document, the multi-character game style is connected through decks and health bars. They share those resources because of the game theme. If any of the characters health goes down to zero, the game's main lose condition is triggered and mostly ends that run. That condition changes if and only if a special card designed to prevent death is played or equipped.

Health bars are separated to give play space to the player. The player's main concern during combat is to equally distribute the damage to the separated health bars and keep fighting until the enemy or the boss is defeated. To do such an act using utility cards is necessary. Some of the utility cards manipulate the taken damage types, some of them boost shields and armors.

Failure conditions are always the same, losing all of one of the health bars. To deny failure utility cards must be combined with defensive cards. They also work with attack cards and the player aims to give most possible damage while distributing the damage.

### 3.7. Narrative Design and Symbolism in Games

#### 3.7.1. Narrative Design and Gameplay Integration

The story of the game is focused on the main character’s identity crisis. In his inner world he thinks his Body, Soul and Mind are separated from each other and this situation disturbs him. To overcome this state he tries to fight back with his regrets and negative personality traits by defeating them in his dream. Every night while he sleeps shattered pieces of his identity try to be one once again. The separation is the reason the player controls the three characters while fighting.

The loss condition is also connected with that idea. Using every character actively and keeping them alive is a must because defeating the enemies is not the theme, The main theme is defeating them with teamwork and overcoming the separation. Shared resources and distributing the damage are the mechanics that support this theme. In game design, a strongly established relationship between player actions, game rules, and narrative elements ensures a meaningful gaming experience [3]. Bosses and enemies are supported by the main theme and give better play experience. Defeating them with the team work and adaptation is the core part of the main characters’ journey of attaining inner peace. These paths also add strategic depth to the game and give the player better gameplay experience [23]. The depth incorporated into the game plays a significant role in the design of these paths.

#### 3.7.2. Symbolic Character Design through Mind, Body and Soul

Mind, Body and Soul each of the characters in our game represents the three parts of a person which separated because of an identity crisis. The central theme of the game is defeating bosses which are designed based on negative personality traits, and through that journey to become one once again. There are subtexts like working in harmony to achieve victory, adapt to the enemy to maximize win possibility etc. Each of the characters have their own health bars, decks, tarots and specialized cards that change with which deck they are in and which character they belong to. This design supports working together and becoming one once again themes.

#### 3.7.3. Tarot Symbolism in Interactive Media

Tarot cards are cultural elements that are used in various games in the industry. Real life meaning of the tarots and images gives mechanics to our game design. Tarot cards give a useful connection to the theme and mechanics also give play space to the player. Balatro is the reference game for using tarot efficiently. In Balatro tarot cards are used to manipulate the deck [24]. The player prepares his deck out of fight and also in the fight with tarot cards. It gives the player better control over the deck.

In our game tarot cards are not directly used to deck organization. We mostly used tarot cards as permanent selectable upgrades to give the player a sense of development. As the game and enemies scale the player has to keep up with them. To achieve that the players can use tarot cards. Each of the tarot cards has their own unlock condition. While the game goes the player unlocks tarots and get most likely passive upgrades like damage and defense increases or utility upgrades like getting more slots while equipped with needed tarots. This design supports the connection between Soul, Mind and Body which also support the main theme of the game.

### 3.8. Artificial Intelligence in Game Development

#### 3.8.1. Game AI Fundamentals

AI is used in games in many ways. Yannakakis and Togelius group these uses into three areas: AI that plays games, AI that generates content, and AI that models players [25]. Here we focus on the first area, and mostly on how enemies behave. Content generation was already discussed in Section 3.4.3.

The goals of game AI also tend to differ from those of AI research. Researchers want artificial intelligence to play a game as well as possible; however, AIs that play the game too well can actually hinder this. Yannakakis and Toleius say that playing a game for fun and playing to win are different things. [2]. Millington describes game AI as a combination of movement, decision making and strategy, though not every game needs all three [26].

Since there is no movement in our game, the only thing the AI does is make decisions. According to our current plan, the AI performs an action that reveals its next move, allowing the player to understand incoming threats.

#### 3.8.2. Enemy Behavior Modelling

Enemy behavior modelling is a model that determines what an enemy might do in a given situation. In card games, enemies typically have a few moves, such as attacking, defending or using special effects. In Slay the Spire, every enemy reveals the move they intend to make on the following turn, so the player can plan its own move [19].

#### 3.8.3. Finite State Machines and Behavior Trees

A finite state machine (FSM) is one of the most common ways to control AI behavior in video games. Game AI has predefined behaviors for the situations that might happen, and it selects its next move based on these. FSMs are simple and easy to debug; however, they become difficult to manage as the number of states and transitions increases. [26]. Behavior trees became popular in the game industry after Halo 2 as a way to handle this problem [27]. They arrange behaviors in a tree, which makes them easier to reuse and extend.

We do not think behavior trees are needed, because our enemies will choose one move per turn from a short list. Behavior trees are more useful when characters move around and react to many things in real time.

#### 3.8.4. Rule-Based Decision Systems

A rule-based system makes decisions with simple “if this, then do that” rules, for example “if the player’s health is low, attack”. Designers write these rules, so the behavior is easy to predict, test and balance [26]. This situation leads to the same response being given every time the same event occurs; this is generally prevented through the use of randomness. We also plan to create our enemy AI in this way, making it random.

#### 3.8.5. Adaptive Difficulty and AI Balancing

Adaptive difficulty, or dynamic difficulty adjustment (DDA), is a system that alters the game's difficulty based on the level of challenge the player is experiencing. The aim is to keep the game from being too easy or too hard [28]. In the game Left 4 Dead, there is an "AI Director" system that adjusts the pace of the game based on how intense the experience is for the player [2].

Jesper Juul found that players like a game more when they see themselves as responsible for their failure [15]. A game that secretly makes itself easier or harder weakens this feeling. So we plan to balance the game through testing. If runs end often, that means the game is not balanced.

#### 3.8.6. AI Techniques Relevant to the Proposed Game

Enemy moves are chosen with rules and weighted randomness (Section 3.8.4) and shown to the player as intents (Section 3.8.2), while boss phases, enemy preparation and the turn flow can be handled with finite state machines (Section 3.8.3). Enemies that are readable and fair matter more than enemies that are smart. Machine learning methods are widely used in game AI research [25], but we do not need them because our enemies choose from a small set of moves.

### 3.9. Game Development Technologies and Tools

#### 3.9.1. Game Engine Selection

Game engines provide the tools required to develop digital games, rendering, scripting, animation, and user interface management [29]. Unity is suitable for projects that require multiple interconnected gameplay systems. In our game, Unity will be used to implement card mechanics, health indicators for mind, body and soul, the combat system and user interface interactions. The engine’s component based architecture allows for the efficient organization and management of these systems [30].

#### 3.9.2. Data Driven Game Design

Data-Driven game design involves managing gameplay related information separately from the code that governs game mechanics.

Implementing a holistic change within a system is highly challenging. In projects developed by a team, each member has different responsibilities makes such comprehensive change even more arduous. Rather than altering the entire system, data driven game design allows for adjustments to be made only in the relevant areas, rather than requiring a change to the entire system. Using it is an additional gain in terms of time.

#### 3.9.3. Game State Management and Save Systems

Game state management ensures that in-game transitions occur correctly and keeps track of the game’s current state. The system will administrate aspects such as setup, map, reward, battle and the conclusion of the game. It will also track separate health bars for mind, body and soul; losing any one of these results in the player’s defeat. Additionally, temporary progress such as items or status gained during a single run will be distinguished from permanent progress, such as defeated bosses and unlocked content.

#### 3.9.4. Testing and Performance Optimization

The tests will focus on card interactions, automated attacks, enemy decision making, health management and transitions between different stages of the game. Playtesting will help identify mechanics that behave unexpectedly. Testing will help ensure that the game progresses smoothly as it becomes more complex, and it will assist in identifying technical issues.

### 3.10. Review of Existing Games and Related Work

#### 3.10.1. Slay the Spire

Slay the Spire is a roguelite deck-building game which is the same as our design. In Slay the Spire player controls a pre-game picked character and every character has its own deck. Each of those characters have distinct card sets. Different cards give space to play different play styles [33].

The main progression is defeating initial enemies and opening the game map. The game map has various rooms such as Loot room, enemy room, treasure room, merchant room and mini boss rooms. Each room has its own use. The merchant sells items and cards and treasure rooms give items. Likewise every enemy room or mini-boss room gives rewards when defeated such as new cards to add into the deck, potions and gold. The player goes through those rooms until the main boss of that map. If the player defeats the boss that map is cleared and a new map and new main boss appears.

Combat is turn-based. Enemy's next attack or utility shown to player and player design his play style from that information. To take actions the player uses cards. There are types of cards like Attack, defense and utility each of them have their own use. Mana is the main resource of the player to attack or defend. controlling it through fight is the main mechanic.

#### 3.10.2. Balatro

Balatro is a Rogue-Lite Deck building game. Balatro uses classic poker logic. The player has a normal 52 card deck and randomly draws cards to play hands. Every poker hand exists in the game and has its own multipliers. The value of the cards adds to that calculation and the final score appears. The main loop of the game is facing the blinds(bosses) and defeating them by getting a higher score than their value. When a blind defeated shop appears and the player can buy jokers, tarot cards, spectral cards or planet cards [34].

Jokers are core game mechanics of the game. Jokers provide bonuses to played hands., gives extra points etc. almost every mechanic in game based on jokers. Jokers can be bought from shops. Directly from shops or from packages. The player uses Spectral cards to manipulate jokers. They can duplicate, delete or create jokers. Spectrals are also the only way to get legendary jokers initially [34].

Tarot cards are one of the most important parts of the game. The player can organize his deck with tarot cards, can give buffs to deck cards, can delete cards, can create cards and also change cards. A deck consisting only of the kings is possible in Balatro [34].

Antes are stages which have blinds. Every ante has three blinds. When boss blind is defeated ante increases. Eighth ante is the last ante of the game. If the player defeats the eighth ante that run is considered as a win. After winning, the player can keep playing in endless mode with his current build. There is no real ending in the game after eighth ante [34].

#### 3.10.3. Lootbound

Lootbound is a Rogue-like turn-based inventory management game. The player goes through a similar map as Slay the Spire but after every enemy room instead of cards the player gets items. Every item has its own grid-like shape and the player tries to fit it inside his inventory [35].

The main character of the game can get companions while going through the map. Those companions help the player in combat. Companions are non-controllable. Only uses skills if their condition of play is triggered.

The main loop of the game is also similar to Slay the Spire clear map, at the end of it face the boss. If you win against the boss, go to a new map. Get better items to scale until the last boss.

#### 3.10.4. Comparative Analysis of Existing Game Mechanics

The games discussed above are reference games of our game. Balatro and Slay the Spire are the same genre games as our game. Lootbound’s genre is a little bit off but some of the mechanics are similar.

Slay the Spire is a good reference for the path based runs, use of different types of cards and characters and also organizing the deck for stronger builds etc [33]. Our project implements similar principles like using multiple characters in fights organizing deck to stronger combat stats and background storytelling elements.

Balatro provides a reference for build development through interactions between cards and modifiers [34]. Its relevance to the project concerns the design of complementary effects and opportunities to improve a strategy during a run. The proposed project applies this principle to interactions between character-specific decks and abilities.

Lootbound is a reference for party development and decision making under bounded capacity [35]. Its inventory system is a good example of how placement restrictions can affect a build. It also has a companion system enabling a comparison between the contributions of direct control and automated behavior to a party-based experience.

Collectively, these examples illustrate design considerations in terms of progression, resource allocation, character coordination, and clear interaction of effects. They inform the development of the proposed project and the suitability of the chosen mechanics will be assessed through prototyping and playtesting.

Table 2 compares the reference games with the proposed game.

|  | Slay the Spire | Balatro | Lootbound | Proposed game |
| --- | --- | --- | --- | --- |
| What the player builds | Card deck | Card deck and jokers | Grid inventory | Decks of three characters, shared slots and tarot cards |
| Who the player controls | One character | No character | One character, companions act on their own | Three characters |
| Combat input | Cards are played by hand each turn | Poker hands are played | Turn-based, with items | Slotted cards act automatically, functional cards are played by the player |
| Run structure | Map with rooms and a boss | Antes with three blinds | Map with rooms and a boss | One path with branching rooms and a boss |
| What the project takes from it | Path-based runs and card types | Interaction between cards and modifiers | Limited capacity and automatic helpers | – |

*Table 2. Comparison of the reference games and the proposed game.*

### 3.11. Synthesis and Relevance to the Proposed Project

#### 3.11.1. Literature Findings and Project Requirements

The literature review covers the theoretical and practical foundations of our project. Drawing inspiration from games such as Balatro [34] and Slay the Spire [33], we aim to create a system that keeps the player in a state of constant decision making, encourages them to take risks and fosters a desire for repeated play.

The features in our project that encourage the player to think strategically and set it apart from most card games are as follows: the interdependence of the soul, body, and mind attributes, each featuring its own health bar and unique set of cards; the persistence of attack, defense, and utility cards within their respective active slots; and features such as tarot cards that can be equipped prior to a run.

#### 3.11.2. Design Rationale and Research Opportunities

We have combined certain features from Slay the Spire [33] and Balatro [34] to develop a hybrid system. This system incorporates multiple health bars that function interdependently, alongside cards placed into slots that remain active during gameplay.

The division of our character into soul, body, and mind reflects their identity crisis and internal conflicts. This fragmentation and the way damage is distributed across these aspects creates a compelling dynamic for the player throughout the gameplay experience.

#### 3.11.3. Implications for Implementation

To manage the complexity arising from cards with diverse functions and distinct characteristics, as well as enemy statistics, we employ a data driven approach in Unity.

We utilize agile and lean methodology [36] to maintain game balance and variety. By tracking which cards are selected most frequently and which health bars are depleted the fastest, we continuously update and rebalance the game throughout the development process [37].

### 3.12. Identified Gaps

Three gaps can be seen in the sources and games reviewed in this section.

First, the reviewed deck-building games ask the player to play cards by hand in every turn. Research on card-based auto-battlers focuses on balancing automated combat [21]. A system that automates the basic attacks but keeps functional cards, defense and timing under player control is not covered by the reference games.

Second, the reference games evaluate failure over a single player state. In the proposed game three characters have separate health bars but share one loss condition. This makes damage distribution a strategic decision and creates a balancing problem that these references do not answer directly.

Third, automation makes combat harder to follow. The player must be able to see the connection between a decision and its result for the decision to be meaningful [3]. For this reason, readability of the turn flow, the active effects and the incoming threats is treated as a requirement of the project, not as a visual detail.

### 3.13. Conclusion

This review examined game design principles, roguelite structure, deck-building systems, multi-character mechanics, narrative symbolism, game AI and development tools. The MDA framework [5] and the idea of meaningful play [3] give the project a way to evaluate its mechanics through the experience they create. The studies on failure and difficulty [14], [15] support the use of a strict loss condition together with progress that stays between runs.

The review also guides the technical choices. Enemies that choose from a small set of actions do not need behavior trees or machine learning, and a data-driven structure in Unity makes it possible to change cards and enemies without changing the code. The next section turns these findings into the vision, features and scope of the product.

## 4. Product Vision & Scope

### 4.1. Overview

#### 4.1.1. Purpose

This document defines the vision and scope of this project. Also the features, users and expected deliverable part of the Rogue-lite Deck Building Game which developed with a five-member team in Unity. This document also contains content quantities and open gameplay decisions which still require team review. Most importantly, accepting criteria and intended parts of the project will be defined here.

#### 4.1.2. Product Summary

The story of the game is based on a character who controls Soul, Body and Mind which are the same aspect of his presence. Each of those aspects has their own health bars, playable cards and also deck types to control combat. The main theme of the game is working together against the enemies because of this any of the aspects' health reaches zero.

Combat uses semi-real time mechanics to involve players in the game. The aim of this mechanic is providing better player experience [7]. Also the mechanics like tarot cards and deck types are added to improve depth of the game and diversity of cards.

### 4.2. Product Vision

#### 4.2.1. Vision Statement

The vision of the project is to present enjoyable and strategically engaging game to the players [30]. To achieve this three interdependent aspects of the main character works together with multiple decks and various cards. Shared resources, combining different game styles and different paths increases depth of gameplay and supports this production goal [1].

#### 4.2.2. Problem and Opportunity

The challenge of this design is balancing the main loss condition of the game which is one of the three aspects’ health reaches zero. Players always protect every single health bar of his characters and share the coming damage types. This problem is also the opportunity of the game. Sharing the damages characters get, distributing them equally and attacking the enemy at the same time is the main provider of the strategical game design.

#### 4.2.3. Value Proposition

For players, pre-run preparations are an important part of the game. Using intended tarots and designing character builds based on enemy types provides variety across runs. The demo makes state management, clear interface progression and card designs observable. Its narrative focuses on self-exploring and wholeness.

### 4.3. Target Users and Context

#### 4.3.1. Primary Users

The primary users are players who are interested in Rogue-like or Rogue-lite deck building games. Also players who enjoy strategy games may like the game. Run-based game loop and various enemy types, themes based on negative personality traits, paths and variety of cards may interest players who need new experiences in every run.

The game expects some from the player. Like, identify card ownerships, combining multiple combat styles, distributing the damage, active gameplay during combats, preparing deck and organizing it, controlling the shared resources properly and strategic thinking to defeat enemies and playing games to improve.

#### 4.3.2. Secondary Participants and Stakeholders

Players who joined in playtests use the same game interface and gameplay mechanics and provide feedback on difficulty, balancing, character contribution and gameplay experience [4]. The supervisor and jury review the improved version of the gametest’s. Finally team members are maintaining the content and implementing the test scenarios during the development process.

#### 4.3.3. Usage Environment

The planned environment of the game is only computers not consoles. The proposed baseline is an offline single player which means one player at a time. It must support playtests and pre-determined demonstrations on the decided reference computer. Reference computers must fulfill the expected requirements like: target operating system, input system, minimum hardware requirements and unity version… Those decisions will be fixed before the delivery version.

Combat data must be readable within one coherent play area. Slot areas, owned cards, health bars and enemies must be visible. Also the tarots and other mechanics should be easily accessible.

### 4.4. Main Features

#### 4.4.1. Run Preparation and Tarot Equipment

Before starting a run, the player can select his initial cards of his deck and also tarot cards which were unlocked before. Each character can equip up to three tarot cards. Some reinforcements can be bought from the pre-game section and help players in next runs.

#### 4.4.2. Three Aspects and Mutual Protection

Soul, Body and Mind are the three characters of the game. Each of them has their own separated health bars and card ownerships. Protection here means one aspect supports another. Zero health in any of the health bars leads to loss. To prevent this the player must distribute the damage equally while also attacking the enemy. The playable demo must show the useful combination and contribution from each aspect.

#### 4.4.3. Shared Slots and Semi-Automatic Combat

The three aspects share their combat slots. There are three combat slots in total: Attack, defense and utility. Placement checks category, playability, ownership and authorization. Turns advance automatically unless the game pause request is not sent by the player. Pause request creates a planning interval for the player.

#### 4.4.4. Utility Card’s Life Cycle

Attack and defense slot cards do not have turn limitation and work in idle with every turn but utility slots and cards only work when played and until the designed turn. utility cards which are consumed by slots first go to discard pile and then draw pile. Only after that can be playable.

#### 4.4.5. Tarot Unlocking and Persistent Progression

Every tarot card has a special unlock condition. Unlocking and equipping are separate. Effect and influence of the tarot cards are more likely passive improvements. Task-based unlock conditions will be pre-determined by the developers but demo versions will have unlocked versions to create test chances.

#### 4.4.6. Path Rooms and Boss Encounters

In the intended full version of the game during the progression, each run player faces a randomly selected path. After defeating, the defeated one will be removed. Each of the paths branch choices will be selected within that path and lead the player into enemy encounters, non-combat interactions and mini-bosses. At the end of each path bosses are waiting for the final fight of that run. Every boss has their own combat styles and their own mechanics. Defeating the final boss ends that run and clears that path.

### 4.5. User Stories

**US01 Prepare a Run**

**Role:** Player

**Goal:** Prepare the unlocked cards and tarots.

**Benefit:** Enter a run with various combinations of effects.

**Priority:** Must-have

**AC1:** Before starting the run, the player can inspect locked and unlocked cards, select his own cards and tarots.

**AC2:** Locked or unusable cards are rejected. Also tarots that are equipped by another character or unusable will be rejected.

**AC3:** Starting the run carries the accepted arrangements into gameplay.

**US02 Protect Soul, Body and Mind**

**Role:** Player

**Goal:** Monitor the health bars and protect them to survive.

**Benefit:** Work with each other instead of focusing on just one aspect.

**Priority:** Must-have

**AC1:** In combat each of the health bars should be visible and the player must distribute the damage to each of the aspects.

**AC2:** Reaching zero of one of the health bars ends the run immediately with exceptions.

**AC3:** If defeat of the enemy and player zero health condition occur at same time, run is recorded as loss.

**US03 Manage Slots and Turn Timing**

**Role:** Player

**Goal:** Place and remove cards and request pause if needed.

**Benefit:** Play and adapt the active setup while understanding upgrade possibilities.

**Priority:** Must-have

**AC1:** Valid cards can occupy the empty slots. Invalid ownership, category or occupancy problems should be checked and rejected without duplicating or losing the card.

**AC2:** A pause request can prevent the next turn from starting after waiting until the current turn ends. Valid cards are playable in pause. With resume next turn and automatic progression continues.

**US04 Use and Recycle Utility Cards**

**Role:** Player

**Goal:** Activate the utility cards and after that regain them through designed recycling.

**Benefit:** Effect of time support and plan reusability.

**Priority:** Must-have

**AC1:** Only utility cards enter the discard pile, draw pile cycle; attack and defense cards are outside of that cycle.

**AC2:** Expiration or manual removal ends the active effects of that card and sends it to the discard pile.

**AC3:** An authorized recycling action moves each card to the draw pile.

**US05 Navigate Through Paths**

**Role:** Player

**Goal:** Choose one of the available rooms and reach the assigned path’s final boss.

Benefit: Make progression choices within a compatible run

**Priority:** Must-have

**AC1:** The system selects a random path from the pool that has not yet been defeated.

**AC2:** Choosing a path on the map determines only the next room.

**AC3:** Different paths on the map can be used to reach the same boss, and a room that has already been completed will not grant the same reward again.

**US06 Understand and Complete a Run**

**Role:** Player

**Goal:** Understanding the process of the run and developing an appropriate strategy.

Benefit: ease of progression by planning further experiments within the rules of the game.

**Priority:** Must-have

**AC1:** If the boss is defeated before any of its three health bars reach zero, it counts as a victory. The progress made against the boss is saved.

**AC2:** Returns to the beginning after an unsuccessful run.

**AC3:** Eventually, the screen shows victory or defeat.

**US07 Learn the Controls and Resume Progress**

**Role:** Player

**Goal:** Understanding the basic controls and resuming the game from a saved progress point.

**Benefit:** Continuing the game without repeated loss of progress.

**Priority:** Must-have

**AC1:** The player is provided with a guide that explains card information, slot types, the three life rule and the distinction between a pause and the waiting period between rounds.

**AC2:** The player can return to the game from the point where they left off.

### 4.6. Scope Boundaries

#### 4.6.1. Development Scope and Game Environment

Within the defined scope, our application will be developed using Unity [30]. The game is designed to be played offline and as a single-player experience. The demo presents a basic outline of the core features in the game.

#### 4.6.2. Card System and Game Mechanics

Initially, the game will feature multiple enemies and loot rooms. Cards will be designed across three categories: defensive, offensive, and functional. Each of these cards will possess distinct attributes linked to the soul, body, and mind, and they will affect different areas. The mechanics of selecting Tarot cards will add a new dimension to the game. For the first demo, we plan to include a total of approximately 20 cards, spanning the offensive, defensive, and functional categories across the soul, body, and mind dimensions.

#### 4.6.3. Interface Design and Demo Implementation

In the interface design, player experience will be the top priority. Players will have easy access to essential information, such as health bars, the placement of card slots, and the arrangement of cards in their hand. The design will maintain visual consistency and a unified sense of meaning [38].

When a player takes damage, the change will be reflected in the corresponding health bar. It will be possible to distinguish between active and passive cards, and players will be able to clearly see the direct consequences of their choices [38].

Our demo will showcase the core combat system, card usage, the dynamics between soul, body, and mind, the enemy system, and the tarot card selection mechanic, showing how all these systems function in harmony. The demo will be delivered in a playable state.

#### 4.6.4. Scope Summary

Table 3 summarizes the boundaries described above.

| In scope | Out of scope | Future work |
| --- | --- | --- |
| An offline, single-player computer game made with Unity. Combat uses shared slots, automatic turns and a pause option. Soul, Body and Mind have separate health bars and share one loss condition. The first demo includes about 20 attack, defense and functional cards, tarot selection with tarots already unlocked for testing, and a short guide that explains the basic rules. | Online or multiplayer modes, console versions, and the story stages after the seventh boss. Machine learning based enemies and automatic difficulty adjustment are also excluded. | The remaining paths and their bosses, task-based tarot unlocking, saving progress to a file, more cards and enemies, and wider playtests and balancing. |

*Table 3. Scope summary.*

### 4.7. Use Case Model

Figure 2 shows the use case model of the game. The only actor is the player. The use cases are grouped into four parts: pre-run preparation, the combat phase, the outcome of the run, and system functions such as reading the guide and saving the game. Include relations show steps that always happen, for example assigning a random path when a route is selected. Extend relations show steps that depend on a condition, for example equipping a tarot only if it has been unlocked.

<img width="2382" height="3219" alt="Figure_2_use_case" src="https://github.com/user-attachments/assets/04b9ee49-f8db-4814-b73d-8cb38d38f09e" />

*Figure 2. Use case model of the game.*

### 4.8. Conclusion

The Project’s aim is creating a card-based strategy game with background storytelling. Story is not the main element but main inspiration for the game mechanics. Three health bars and interdependence directly connected to the main themes of the game. While doing this we aim to give the players better experience with both gameplay and story elements.

Through the research while doing the Literature and Technology Review Document helped us to determine the scope of the project, the scope of the demo and presentation and also the game mechanics that we can use in the development process.

After researching the defined scope of the project is a set of cards, core combat mechanics like attacking and defending, at least one path to end. Based on the game tests and player feedback, improvements are expected to be implemented [4].

In conclusion, the project will provide a strategic card game based on an original idea, a design to give the player an immersive experience, and refined core mechanics. The project will be developed under the scope rules, after that a mini-demo will be prepared to get feedback and based on results changes will be implemented.

## 5. System Architecture & Design Decisions

### 5.1. Overview

Our game consists of many different structures. Since poorly organised components, such as game rules and the user interface, increase complexity, we preferred a layered architecture to make the system more organised, simplify the development process, and prevent unnecessary complexity.

### 5.2. High-Level Architecture

#### 5.2.1. Architecture Diagram

Figure 3 shows the layers of the system and the connections between them.

<img width="1440" height="1356" alt="Figure_3_architecture" src="https://github.com/user-attachments/assets/98e5dae3-2577-4d23-a6fe-6bddc218f9a0" />

*Figure 3. High-level architecture of the game.*

#### 5.2.2. Layers and Dependencies

There are four layers in this project; rules, content, presentation, application. First, all game rules in the rules layer. The part consisting of Unity ScriptableObject assets is the Content layer. The part consisting of elements that the player sees and interacts with is the presentation layer. Card visuals, slots, health bars, and screens all belong here. The application layer is where processes such as initiating the game, loading scenes, and connecting various other layers take place. All layers depend on the rules layer, but they cannot reference Unity. The purpose of this is to keep the rules independent, allowing them to be tested without needing to open a scene.

### 5.3. Module Design

#### 5.3.1. Rules Layer

The rules layer is divided into small modules, each with a single, specific responsibility. Characters (Soul, Body, Mind), are responsible for their health status, and enemies. Cards define card types and the specific instances of cards used during a game session Decks consist of the cards currently in hand, the draw pile, and the discard pile. Slots are designated spaces where cards are placed, serving offensive, defensive, and functional purposes. The combat system governs turn-based operational mechanics and player actions. Effects govern the actions performed by a card or the moves made by an enemy. Session and Map: the game session, progression between sessions, and the rooms on the map.

There are a few fundamental rules. The state of combat can only be modified by the combat system itself. Every action is validated beforehand; if an action is invalid, no changes occur, this prevents cards from being accidentally lost or duplicated. The game avoids "singleton" structures or static states; all randomness is derived from a single "seed" source, ensuring that tests remain reproducible.

#### 5.3.2. Content Layer

The Content layer stores game data as a “ScriptableObject” object. Each table object consists of a series of field entries. Each entry defines the effect of a function, the conditions under which it is triggered, and its magnitude. When new cards, enemies, or damage types are added we do not need to write any code. The rules layer reads data via interfaces. Consequently simple, mock data can be used in place of the actual assets when testing the rules.

#### 5.3.3. Presentation and Application Layers

While using uGUI for cards, slots, and the HUD, we utilize sprites in the presentation layer for characters, enemies, and backgrounds. When a player drops a card into a slot, the presentation layer merely sends a request to the combat system; it does not make any decisions itself, it simply displays the outcome. A turn counter tracks real-time progress within a session by notifying the combat system that a turn has ended. The application layer is responsible for launching the game, creating object instances, rendering them on screen, managing scene loading processes, and providing an interface for saving the game.

### 5.4. Key Flows

#### 5.4.1. Card Move Request

The process of moving a card takes place in 4 steps:

1. The player drags a card and places it into a slot.
2. The interface sends a "card placement" command to the combat system.
3. The command is immediately validated. If it is invalid (for example, if the slot is already occupied or the card cannot be used by the relevant character), it is rejected, and no changes occur.
4. If it is valid, it is added to a queue and executed at the end of the turn. If the game is paused between turns, the command is executed immediately.

#### 5.4.2. Turn Resolution

When a turn ends, the combat system resolves the turn in the following order:

1. Pending commands are re-checked and executed.
2. The actions for all cards in the slots are calculated based on the current state and executed simultaneously. If an enemy’s countdown reaches zero, that enemy performs its action. The countdown values for all other enemies are reduced by one.
3. The outcome is checked. A defeat condition is evaluated before a victory condition; therefore, if a character and the final enemy are both incapacitated during the same turn, the result is considered a defeat.
4. The remaining durations of active, functional cards are reduced. Cards whose duration has expired are moved to the discard pile.
5. If the player has requested a pause, the game enters a waiting state between turns. Otherwise, the next turn begins.

Figure 4 shows the same order as an activity diagram, including the pause request.

<img width="1947" height="1640" alt="Figure_4_combat_turn" src="https://github.com/user-attachments/assets/2e455089-51df-424e-a458-1cc5331e9e3b" />

*Figure 4. Activity diagram of the combat turn.*

#### 5.4.3. Scene Flow

The game always features a ready-to-use initial scene, upon which other scenes are loaded. Rooms—other than the combat room—are displayed as individual panels within the map scene. Game session data is stored in a simple C# object, allowing it to be passed between scenes without being tied to any specific one. Since the mini-demo consists of only a single battle, only the battle scene is required for the time being.

Figure 5 shows the planned game loop of the full version, from the preparation to the end of a run.

<img width="2503" height="2525" alt="Figure_5_game_loop" src="https://github.com/user-attachments/assets/49539fbd-493a-4057-9202-ae3d5c744bc8" />

*Figure 5. Activity diagram of the game loop.*

### 5.5. Deployment and Runtime Environment

The game is a desktop application built with Unity 6 (version 6000.3.28f1). It runs offline on a single computer and needs no server, user account or network connection. For this reason the project has no external API, and the interfaces between the layers are C# interfaces and events inside the application.

All cards, enemies and other game data are stored as ScriptableObject assets and are packaged with the build. The player uses the mouse to drag cards into the slots. In the mini demo, progress is kept in memory through a save interface. Saving to a file can be added later behind the same interface without changing the game rules.

The target operating system and the reference computer will be fixed before the delivery version. The source code is kept in a GitHub repository. Changes are made on separate branches and are merged through pull requests. EditMode tests run inside the Unity editor and are not part of the delivered build.

### 5.6. Design Decisions

The project is designed to be extensible. As the development process proceeds we may include additional elements such as new cards, enemies, or different themes in the game. To incorporate these additions into an existing and functioning environment without having to make major changes, we use a data-driven design approach.

Our modular architecture allows team members to work on different components independently. This structure eases bug detection and increases the extensibility of the system. By using an offline and single-player architecture, we eliminate the need for network communication, server management, and coordination between players, thus significantly decreasing the technical complexity of the project.

### 5.7. Risks and Open Points

Primary challenges include balancing health bars for soul, body, and mind, adjusting health indicators of enemies, and ensuring all these components work together to provide a balanced power dynamic. For the purpose of reducing these risks, regular playtesting will be carried out, and in line with the findings, necessary adjustments will be implemented.

Another risk involves integration problems that may arise between features developed independently by different team members. To prevent these issues, consistent communication within the team will be maintained, and regular testing of the game will be executed.

Power imbalances that may arise from card attack and defence values, enemy difficulty levels, the passive effects of tarot cards, or combinations of cards played together can be addressed according to the test results. The modular architecture of the game is designed to make these changes easier to implement throughout the development process if such problems arise.

### 5.8. Conclusion

The architecture keeps the game rules in one layer that does not depend on Unity. Content, presentation and application code are built around this layer. This separation makes the rules testable, allows team members to work on different parts at the same time, and makes it possible to add cards and enemies as data.

The design also fits the limited scope of the first demo. A single battle needs only a part of the structure, while the run, map and progress modules can be added later without changing the combat rules.

## 6. Conclusion & Discussion

This report presented the design of a roguelite deck-building game in which the player coordinates Soul, Body and Mind, three parts of one person. The project started from a specific problem: attack commands in card combat can become repetitive, but full automation can remove the player from the game. The proposed answer is to automate attack and defense cards in shared slots and to leave functional cards, protection and timing to the player.

The literature review supported this direction and also showed where care is needed. Automated combat must stay readable, and a shared loss condition over three health bars is difficult to balance. The product vision and scope turned these findings into user stories with acceptance criteria. The architecture separated the game rules from Unity so that they can be tested on their own.

At the time of writing, the development is at an early stage. The rules layer contains the first building blocks, such as health, characters, card instances, the turn system and enemy definitions, and these parts are covered by automated tests. The complete battle has not been evaluated with players yet. The report therefore does not claim that the proposed mechanics increase player engagement. This question will be answered by playtests.

The main risks are the balance between the three characters, strong card combinations and the integration of parts developed by different team members. The modular structure and the data-driven content reduce these risks, but they do not remove them.

In the next stage, the mini demo will be completed and tested, and the results will be used to adjust card values, enemy behavior and the interface. After that, the path structure, the remaining content, tarot unlocking and permanent saving can be added step by step.

## 7. References

[1] E. Adams and J. Dormans, Game Mechanics: Advanced Game Design. New Riders, 2012.

[2] N. Shaker, J. Togelius, and M. J. Nelson, Procedural Content Generation in Games. Springer, 2016. [Online]. Available: <https://pcgbook.com/>

[3] K. Salen and E. Zimmerman, Rules of Play: Game Design Fundamentals. Cambridge, MA, USA: MIT Press, 2003.

[4] T. Fullerton, Game Design Workshop: A Playcentric Approach to Creating Innovative Games, 3rd ed. Boca Raton, FL, USA: CRC Press, 2014.

[5] R. Hunicke, M. LeBlanc, and R. Zubek, “MDA: A formal approach to game design and game research,” in Proc. AAAI Workshop Challenges Game AI, 2004.[Online]. Available: <https://www.cs.northwestern.edu/~hunicke/MDA.pdf>

[6] A. P. Lopes and B. S. da Silva, “Redefining the MDA Framework—The Pursuit of a Game Design Ontology,” Information, vol. 12, no. 10, Art. no. 395, 2021.

[7] P. Sweetser and P. Wyeth, “GameFlow: A model for evaluating player enjoyment in games,” Computers in Entertainment, vol. 3, no. 3, p. 3, Jul. 2005, doi: 10.1145/1077246.1077253.

[8] International Roguelike Development Conference, Berlin, 2008. Jeff Lait Sep. 16, 2008 [Online]. Available: <https://www.roguebasin.com/index.php/Berlin_Interpretation>

[9] T. Biskup, Ancient Domains of Mystery [Video game], 1994. [Online]. Available: <https://www.adom.de/>

[10] L. Doucet, “On Procedural Death Labyrinths,” Game Developer, Dec. 3, 2013. [Online]. Available: <https://www.gamedeveloper.com/business/on-procedural-death-labyrinths>

[11] Game Informer, “All the Winners at The Game Awards 2020,” Dec. 10, 2020. [Online]. Available: <https://gameinformer.com/the-game-awards-2020/2020/12/10/all-the-winners-at-the-game-awards-2020>

[12] “Shifting Genres: Limits of Video Game Genre Taxonomy in Roguelikes,” in Proc. 20th Int. Conf. Foundations of Digital Games (FDG ‘25), ACM, May 9, 2025, Art. 35, pp. 1–10. [Online]. Available: <https://doi.org/10.1145/3723498.3723721>

[13] J. Arthimalla, “Rescripting of the Genre Through Greek Mythology in Hades,” Games and Culture, vol. 19, no. 4, 2024. [Online]. Available: <https://doi.org/10.1177/15554120231170140>

[14] J. Juul, The Art of Failure: An Essay on the Pain of Playing Video Games. MIT Press, 2013. [Online]. Available: <https://jesperjuul.net/artoffailure/about.html>

[15] J. Juul, “Fear of Failing? The Many Meanings of Difficulty in Video Games,” in The Video Game Theory Reader 2, M. J. P. Wolf and B. Perron, Eds. Routledge, 2009, pp. 237–252. [Online]. Available: <https://jesperjuul.net/text/fearoffailing/>

[16] G. Smith, “Understanding Procedural Content Generation: A Design-Centric Analysis of the Role of PCG in Games,” in Proc. CHI ‘14, ACM, 2014. [Online]. Available: <https://www.cas.mcmaster.ca/~carette/CAS761/Understanding%20PCG-A%20Design%20Centric%20Analysis.pdf>

[17] R. M. Ryan, C. S. Rigby, and A. Przybylski, “The Motivational Pull of Video Games: A Self-Determination Theory Approach,” Motivation and Emotion, vol. 30, no. 4, pp. 347–363, Dec. 2006. [Online]. Available: <https://doi.org/10.1007/s11031-006-9051-8>

[18] R. Koster, A Theory of Fun for Game Design, 2nd ed. O’Reilly Media, 2013.

[19] Mega Crit, “Slay the Spire,” Press Kit. Accessed: Oct. 30, 2026. [Online]. Available: <https://www.megacrit.com/press-kits/slay-the-spire/>

[20] Rio Grande Games, “Dominion 1st Edition.” [Online]. Available:<https://www.riograndegames.com/games/dominion1stedition/>. [Accessed: Oct. 30, 2026].

[21] N. Budijono, P. Goldman, J. Maloney, J. B. Mueller, P. Walker, J. Ladwig, and R. G. Freedman, “Ludus: An optimization framework to balance auto battler cards,” Proceedings of the AAAI Conference on Artificial Intelligence, vol. 36, no. 11, pp. 12727–12734, 2022, doi:10.1609/aaai.v36i11.21550.

[22] J. P. Zagal, J. Rick, and I. Hsi, “Collaborative games: Lessons learned from board games,” Simulation & Gaming, vol. 37, no. 1, pp. 24–40, Mar. 2006, doi: 10.1177/1046878105282279.

[23] C. Fernández-Vara, Introduction to Game Analysis, 3rd ed. New York, NY, USA: Routledge, 2024.

[24] Balatro, “Frequently asked questions.” [Online]. Available: <https://www.playbalatro.com/>

[25] G. N. Yannakakis and J. Togelius, Artificial Intelligence and Games, 2nd ed. Springer, 2025. [Online]. Available: <https://gameaibook.org/>

[26] I. Millington, AI for Games, 3rd ed. CRC Press, 2019.

[27] D. Isla, “Handling Complexity in the Halo 2 AI,” presented at the Game Developers Conference (GDC), San Francisco, CA, USA, 2005.

[28] R. Hunicke, “The Case for Dynamic Difficulty Adjustment in Games,” in Proc. 2005 ACM SIGCHI Int. Conf. Advances in Computer Entertainment Technology (ACE ‘05), Valencia, Spain, 2005, pp. 429–433. [Online]. Available: <https://doi.org/10.1145/1178477.1178573>

[29] J. Gregory, Game Engine Architecture, 3rd ed. Boca Raton, FL, USA: CRC Press, 2018.

[30] J. Hocking, Unity in Action: Multiplatform game development in C#, 3rd ed. Shelter Island, NY, USA: Manning Publications, 2022.

[31] R. Nystrom, Game Programming Patterns. Genever Benning, 2014. [Online]. Available: <https://gameprogrammingpatterns.com/>

[32] C. P. Schultz and R. Bryant, Game Testing: All in One, 3rd ed. Dulles, VA, USA: Mercury Learning and Information, 2016.

[33] Mega Crit, “Slay the Spire,” Steam. Accessed: Oct. 30, 2026. [Online]. Available: <https://store.steampowered.com/app/646570/Slay_the_Spire/>

[34] LocalThunk, “Balatro,” Steam, publisher: PlayStack. Accessed: Oct. 30, 2026. [Online]. Available: <https://store.steampowered.com/app/2379780/Balatro/>

[35] ArtDock, “Lootbound,” Steam, publisher: Dreland Enterprises. Accessed: Oct. 30, 2026. [Online]. Available: <https://store.steampowered.com/app/3091140/Lootbound/>

[36] C. Keith, Agile Game Development with Scrum. Upper Saddle River, NJ, USA: Addison Wesley Professional, 2010.

[37] M. Seif El-Nasr, A. Drachen and A.Canossa, Game Analytics: Maximizing the Value of Player Data. London, UK: Springer, 2013.

[38] J. Nielsen, “10 Usability Heuristics for User Interface Design,” Nielsen Norman Group. [Online]. Available: <https://www.nngroup.com/articles/ten-usability-heuristics/> [Accessed: Nov. 28, 2026].