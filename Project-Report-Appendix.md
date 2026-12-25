# Appendix A – Mandatory Project Report Supplement Form

> *Instructions: Every project team must complete this form and attach it as Appendix A to both the CENG 407 and CENG 408 project reports.*

---

## 1. Basic Science, Mathematics, and Computer Engineering Foundations (PÇ2)

> Explain which topics you learned in your basic science, mathematics, and computer engineering courses you used in carrying out the project, and for what purpose (course, topic, purpose).

We used the following topics from our mathematics and computer engineering courses:

### CENG 111, CENG 114 Computer Programming I–II and CENG 241 Object Oriented Programming.

**Topics:** classes, encapsulation, interfaces, inheritance, collections and exceptions.

**Purpose:** every game rule (health, cards, slots, turns, effects) is a small C# class. Interfaces let us test the rules with simple test objects instead of real game assets.

### CENG 218 Data Structures and CENG 383 Algorithms.

**Topics:** lists, queues and shuffling.

**Purpose:** the hand, the draw pile and the discard pile are lists with their own rules. Player commands wait in a queue until the next turn starts. The draw pile is shuffled with the Fisher–Yates algorithm.

### CENG 124 Discrete Structures and CENG 491 Formal Languages and Automata.

**Topics:** finite-state machines, sets and graphs.

**Purpose:** the turn cycle is a state machine with four states (running, pause requested, waiting between turns, stopped), and a wrong transition is an error. Graphs will be used for the room map in CENG 408.

### CENG 235 Introduction to Probability and Statistics.

**Topics:** pseudo-random numbers and uniform selection.

**Purpose:** all randomness comes from one seeded generator, so a battle or a test can be repeated with the same result.

### MATH 205 Basic Linear Algebra.

**Topics:** vectors and coordinate transformations.

**Purpose:** the mouse position on the screen is converted to the coordinates of the game interface when a card is dragged, and all drawings use one common scale (32 pixels per unit).

### CENG 396 Software Engineering.

**Topics:** requirements, user stories, acceptance criteria, UML, testing and version control.

**Purpose:** we wrote the project documents, designed the class structure before coding, and developed with issues, branches, code reviews and unit tests.

---

## 2. Independent & Lifelong Learning — Newly Learned Tools and Techniques (PÇ4, PÇ11)

> Explain the techniques, resources, and tools that were not previously learned in any course but learned and used for the project.

**Unity 6 and its C# scripting API:** scenes, prefabs, components and the life cycle of game objects.

**Unity interface tools:** uGUI layouts, TextMeshPro, the new Input System and drag and drop events, used for cards, slots and battle controls.

**Data-driven design with ScriptableObjects:** cards, enemies and damage types are stored as data files, so new content does not need new code.

**Unity Test Framework (NUnit):** automated EditMode tests. On 25 December 2026 the project had 404 tests and all of them passed.

**Assembly definitions:** the game rules are in a separate assembly that cannot use Unity types. The compiler protects this border.

**Team workflow on GitHub:** issues, feature branches, pull requests, code review and solving merge conflicts.

**2D pixel art pipeline:** drawing sprite sheets, slicing them in Unity and choosing the correct import settings.

**AI assistants:** we learned to use them under written team rules. An assistant suggests small, explained steps. A team member reads, adds and commits every change and must be able to explain it.

---

## 3. Changes to Proposed Techniques, Resources, and Tools (PÇ4)

> Explain whether there have been any changes to the techniques, resources, and tools specified in the project proposal document; if so, explain these changes along with the reasons for them.

**The selected tools did not change.** Unity 6 (6000.3.28f1) with C#, uGUI, TextMeshPro, the Input System, the Universal Render Pipeline, the Unity Test Framework, Git and GitHub, draw.io, Google Drive and AI assistants are used as written in the Project Proposal Form. No third-party library was added.

**One tool was added.** The form did not name a drawing program. We chose pixel art as the visual style and used Aseprite for the battle icons, because it is made for pixel art and sprite sheets.

**The order of actions in a turn changed.** In the proposal, all cards act at the same time from the same state. Now functional cards act first, then attack cards act one after another from left to right, and then the living enemies act. Reason: a second card can hit the next enemy when the first card defeats its target, functional cards can strengthen the attack cards of the same turn, and the result is easier to follow. The rule that defeat is checked before victory did not change.

**One open value was decided for now.** The turn length was open in the proposal. We tried it in a test scene and use 4 seconds as a temporary value. Damage types, defense values and enemy behaviour are still open, as stated in the proposal.

---

## 4. Limitations of Techniques, Resources, and Tools (PÇ4)

> What kinds of limitations did the techniques, resources, and tools you used in the project have? Please explain whether you took these limitations into account while developing the project.

We considered these limitations right from the start: It is hard to merge prefab and Unity scene files. Each main scene and each art sheet is assigned to a single owner. New interface parts are built as separate prefabs. Only one branch modifies the battle screen at a time. Image files cannot be merged. Drawings are divided into separate sheets, and every sheet is edited by only one person. It is hard to perform unit tests on Unity-dependent code. Therefore, game rules are written in plain C# and are tested without a scene. Since the interface has to be checked manually, we created small test scenes for it. Our team uses both macOS and Windows. File names, line endings, and the Unity version are determined according to common rules. AI assistants may deliver wrong or unsuitable answers. Assistants do not have write access to the code repository or the Unity Editor. Their suggestions are only accepted after reading, testing, and review. Automated tests do not show whether a game is fun or balanced. Consequently, turn length and card values are provisional and will be adjusted according to playtest results.

---

## 5. Addressing Future Requirements (PÇ3)

> Explain what you did to address requirements that may arise in the future for your project. (For example: What did you do to facilitate software maintenance for the project? How did you design the system you developed to handle future demand if usage increases significantly? Did you plan for extra capacity in the hardware design to accommodate additional demands?)

**Maintenance:** The project has separate layers for rules, content, and presentation. Rules are independent of the interface; thus, one side can change without disrupting the other. Each class has one job. Unit tests quickly show whether a change broke an existing rule or not, and every change goes through a pull request process.

**New content:** Cards, enemies, and damage types are kept in data files. Data tests check for conditions such as unique IDs and missing damage types. A new effect type is added as a new small class, and existing classes stay untouched.

**Changing rules:** Values such as slot counts, hand limits, and turn length are determined externally and are not defined as fixed inside the rule classes. Every rule that could be changed after playtests is kept in one place inside the code.

**Increase in usage:** The game is offline and runs on the user's personal computer. Since an increase in the number of players does not create server load, additional server capacity is not needed.

**Second term:** The map, the paths, saving, and the Tarot cards are already included in the class design; thus, they can be added on top of the existing battle system within the scope of CENG 408.

**Hardware:** There is no need for additional hardware capacity since the project has no hardware design.

---

## 6. Realistic Constraints and Conditions (PÇ3)

> Taking into account the six types of constraints listed below, explain what realistic constraints were identified in the Project Proposal Form, what additional constraints arose during the project process, and what steps you took to overcome these constraints. • a. Economic Constraints and Cost: Specify constraints regarding unit cost, total cost, life-cycle cost, payback period (amortization period), and similar aspects (e.g., using open-source tools due to cost constraints, or hardware budget limitations). • b. Environmental Issues and Sustainability: Describe requirements related to zero carbon emissions, energy efficiency, waste management and recycling, and the UN Sustainable Development Goals (e.g., low-energy hardware, recyclable casings, meeting one or more of the 17 UN goals). • c. Manufacturability: Applicable if hardware is manufactured or procured; list constraints related to mass production, production time, and procurement (e.g., domestic market availability, procurement lead times). • d. Health and Safety: Specify constraints ensuring the product does not harm the user, is easy to use, CE-certified, or compliant with ISO and similar health/safety standards (e.g., user-friendliness of a software interface). • e. Ethical and Legal Dimensions: List restrictions regarding compliance with national/international standards (TS, ISO, IEC, IEEE, etc.), intellectual property and copyrights, and engineering ethics (e.g., KVKK compliance, avoiding patent infringement, no pirated software, not building harmful products for profit). • f. Social and Political Dimensions: Specify how the system suits the cultural structure, habits, and socioeconomic status of users, as well as regulatory restrictions (e.g., public accessibility, domestic content rules, or hardware import restrictions).

The Project Proposal Form identified constraints a, d, and

**e. Other constraints have been evaluated during the project. a. Economic constraints and cost:** The main cost is the time spent by five students over a 14-week period. Unity, Git, GitHub, and draw.io are available to our team free of charge. We reduced the scope of CENG 407 to one playable battle. Keeping content as data will reduce the cost associated with future changes.

**b. Environmental issues and sustainability:** Since the product consists only of software, it does not create material waste. It is a small-scale 2D offline game that does not require a server. Energy use has not been measured. In the project proposal, we associated the project with UN Goal 3 (Good Health and Well-being) through the theme of self-acceptance, but we do not claim that it has any health effects on individuals.

**c. Manufacturability:** Not applicable since no hardware is produced or purchased.

**d. Health and safety:** Short and repeated game runs may lead to long play sessions. Players can pause the battle anytime they like after completing the current turn. A reminder to take a break was proposed but has not been implemented yet. In terms of ease of use, the players only need to drag the cards, and the three health bars are always visible while playing.

**e. Ethical and legal dimensions:** Our repository is public; thus, we only add assets and packages whose licences allow this. The game has no user accounts; it runs offline and does not collect personal data. Therefore, there is no data collection activity within the scope of KVKK. AI assistants are used under written team rules.

**f. Social and political dimensions:** This is a single-player game and does not require an internet connection. For this reason, it can be played without a subscription or an online service. The story addresses the theme of inner conflict and does not target any individual, community, culture, belief, or political view. Constraints that appeared during the project: Multiple tasks depend on each other, and the project term is short. So we split the work into small issues that can be completed in parallel, and we specified the dependencies in each issue. Also, we left the map, boss, and the Tarot cards for CENG 408.

---

## 7. Individual Team Member Contributions (PÇ8)

> Explain how each member of the project team contributed to the project (specify each member's name, role, completed tasks, and deliverables).

### Haktan Gür

**Role:** project manager and developer.

**Tasks:** planned the work, wrote the issues, made the architecture and design decisions and reviewed the pull requests. Set up the Unity project and its folder and assembly structure. Developed health and characters, the card data model, card creation, the hand and the draw and discard piles, the core of the battle system (command queue, turns, pause), target selection, attack modifiers, the actions of cards and enemies in a turn, the battle screen layout, and card drag and drop. Drew part of the battle icons.

**Deliverables:** these modules with their unit tests, prefabs and test scenes, and an equal share of the project reports.

### Azime Düzgün

**Role:** developer.

**Tasks:** developed the health bar UI system, including the HealthView component, reusable health bar prefab, and dynamic health updates for individual characters. Implemented the card effect resolution system, including EffectContext, EffectResolver, IEffectHandler, ITargetSelector interface, and damage and healing handlers. Developed the commands responsible for placing cards into shared combat slots and removing them. Created and executed unit tests and Unity test scenes to verify the functionality and integration of the implemented modules. Configured UI scaling and prefab settings to ensure consistency across different screen resolutions. Organized and maintained the GitHub Wiki, including the home page, documentation structure, navigation links, and project information. Prepared and revised the project Gantt chart to reflect the development schedule, task distribution, and project milestones. Contributed to project documentation and progress tracking.

**Deliverables:** health bar UI components and prefab, card effect resolution system, card placement and removal commands, unit tests, Unity test scenes, organized GitHub Wiki pages, project Gantt chart, and an equal share of the project reports.

### Mert Emin Yıldız

**Role:** developer.

**Tasks:** developed the turn system, the shared combat slots, enemies and their behaviour, the battle outcome (victory and defeat) and the battle result screen.

**Deliverables:** these modules with their unit tests, a test scene, and an equal share of the project reports.

### Ayşen Baştürk

**Role:** developer and artist.

**Tasks:** developed the enemy and encounter definitions, the turn clock and the battle controls (pause, resume, double speed, step mode).

**Deliverables:** these modules, data tests, a test scene, and an equal share of the project reports.

### Doğa Deniz Türker

**Role:** artist and developer.

**Tasks:** developed the battle result types, the seeded random generator and the duration of functional cards. Designed and drew the main characters (Soul, Body and Mind), enemy characters, health bars, combat slots and battle icons using pixel art in Procreate. Prepared the sprite sheets, configured the sprite import settings and performed sprite slicing in Unity. Created multiple UML use case diagrams to describe player interactions, game mechanics and system functionalities.

**Deliverables:** these modules with their unit tests, character and enemy designs, pixel art assets, sprite sheets, UML use case diagrams, test scenes, and an equal share of the project reports.

### Shared Work

 all project reports were shared equally among the team members, and all members took part in the project meetings.
