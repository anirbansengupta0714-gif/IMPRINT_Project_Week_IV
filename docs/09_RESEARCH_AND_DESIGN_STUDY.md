# 09 — Research and Design Study

## 1. Introduction

For IMPRINT, I wanted to explore how biological adaptation could become the foundation of a third-person puzzle-adventure. Instead of giving the player conventional tools or weapons, I wanted them to discover organisms, collect their biological traits and use those traits to change how they interact with the environment.

My research focuses on biological movement and adaptation, transformation systems in games, environmental puzzle design, player learning, spatial orientation and environmental storytelling.

The purpose of this study is to understand how these ideas can inform the design of IMPRINT and to identify practical questions that I need to consider before building the playable vertical slice, The Drowned Remnants.

I separate three kinds of information throughout this document:
- **Source finding:** Information stated by an academic paper or an official game source.
- **Design observation:** My interpretation of what makes the reference useful.
- **Application to IMPRINT:** A proposed design direction, not a feature claimed to be implemented.

---

## 2. Biological Adaptation and Movement

One of the main ideas behind IMPRINT is the ability to collect biological samples from organisms and use their traits to modify the protagonist's body.

I looked at animal movement and biomechanics as a reference for making transformations feel functional rather than purely cosmetic.

### Research reference

Biewener, Bomphrey, Daley and Ijspeert's paper, *Stability and Manoeuvrability in Animal Movement: Lessons from Biology, Modelling and Robotics* (2022), brings together biological, modelling and robotics perspectives on how movement, stability and manoeuvrability work.

**Source finding:** The paper examines the relationship between animal movement, stability and manoeuvrability, with links to modelling and robotics.

**Design observation:** An organism's physical form should influence how it moves and interacts with its surroundings. A body adapted for gripping, swimming, jumping or carrying weight would not behave in exactly the same way as another body structure.

### Application to IMPRINT

I want each organism to provide a recognisable physical advantage. Possible ability categories to explore include:
- Movement and traversal.
- Gripping or climbing.
- Swimming or moving through water.
- Weight and pressure-based interaction.
- Flexibility or fitting through narrow spaces.
- Other physical characteristics that can create environmental interactions.

These are research directions, not a finalized list of organisms or abilities.

I also need to consider whether combining two traits creates a useful new interaction or simply makes the player unnecessarily powerful.

**Design consideration:** Every acquired Imprint should have a clear purpose and should change at least one meaningful interaction with the world.

**Reference:** Biewener, A. A., Bomphrey, R. J., Daley, M. A. and Ijspeert, A. J. (2022). “Stability and manoeuvrability in animal movement: lessons from biology, modelling and robotics.” *Proceedings of the Royal Society B*, 289(1967), 20212492.  
https://doi.org/10.1098/rspb.2021.2492

---

## 3. Game Reference Studies

I studied three games that offer useful comparisons for different parts of IMPRINT's design. They are references for specific systems, not templates that I intend to copy.

### 3.1 The Eternal Cylinder

**Research area:** Biological mutation, ability combinations and exploration.

The Eternal Cylinder allows players to control creatures called Trebhums. Its official store description explains that Trebhums can consume natural edibles to unlock mutations and new skills. The game advertises more than 50 mutations, including traversal options such as flying and swimming, and notes that most mutations stack.

**What I found useful:**
- Abilities are connected to the physical evolution of a creature.
- Exploration encourages players to discover new mutation opportunities.
- Different mutations can provide new ways to traverse or interact with the world.
- Stacking mutations creates combinations and a changing creature silhouette.

**Application to IMPRINT:**

This is one of the closest references to my biological adaptation concept. I want to study how the game communicates the relationship between acquiring a mutation and gaining a new ability.

IMPRINT approaches this differently. My protagonist collects biological samples from organisms, stores acquired traits permanently as Imprints, and can use partial or complete transformations. My system also includes biological compatibility requirements for some trait combinations.

I need to make sure the number of available traits remains understandable. More combinations do not automatically make a better puzzle system; each combination must have a readable purpose.

**Official reference:** Epic Games Store, *The Eternal Cylinder*.  
https://store.epicgames.com/p/the-eternal-cylinder

### 3.2 Metroid Dread

**Research area:** Ability-based exploration and environmental gating.

Nintendo's official information for Metroid Dread describes abilities that let Samus interact with the environment in specific ways. The Morph Ball allows her to pass through small gaps, the Grapple Beam attaches to special grapple points, and the Spider Magnet enables traversal across marked surfaces. The official page also explains that acquired upgrades can open new paths and shortcuts.

**What I found useful:**
- Abilities can create new routes through an existing environment.
- Obstacles can communicate the kind of interaction they require.
- New abilities can make earlier areas worth revisiting.
- The relationship between ability and obstacle is important for readable level design.

**Application to IMPRINT:**

I want to apply this principle through biological traits. Instead of finding a conventional key or tool, players discover organisms whose physical characteristics provide a way forward.

The player should be able to understand why a particular trait might be useful when looking at an obstacle. The environment should provide clues rather than relying entirely on hidden or arbitrary solutions.

**Official reference:** Nintendo, *Metroid Dread — Samus's abilities*.  
https://metroid.nintendo.com/dread/samus/

### 3.3 Subnautica

**Research area:** Underwater exploration, depth and environmental atmosphere.

The official Steam description for Subnautica describes an underwater adventure set on an alien ocean planet. Its world includes shallow coral reefs, deeper trenches, kelp forests, plateaus and cave systems. It also describes an ocean populated by different forms of wildlife.

**What I found useful:**
- Water depth can create a natural sense of progression.
- Different underwater areas can have their own visual identity.
- Visibility, scale and depth influence the feeling of exploration.
- Wildlife can make an environment feel like a functioning ecosystem.

**Application to IMPRINT:**

This is particularly relevant to The Drowned Remnants. I want to use mixed water levels rather than making the entire environment completely submerged. Dry stone pathways, shallow flooded areas and deeper water sections can create variation within one level.

The water should influence how the player explores the area without turning IMPRINT into a survival game. I also need to consider how the player understands water depth, safe routes and points of transition.

**Official reference:** Unknown Worlds Entertainment, *Subnautica*.  
https://store.steampowered.com/app/264710/Subnautica/

### Comparison summary

| Reference | What I studied | Application to IMPRINT |
|---|---|---|
| The Eternal Cylinder | Mutation and ability combinations | Biological adaptation and experimentation |
| Metroid Dread | Ability-based progression | Environment-specific obstacles and traversal |
| Subnautica | Underwater exploration | Water depth, atmosphere and ecosystem design |

---

## 4. Environmental Puzzle Design and the MDA Framework

Puzzle-solving is one of the two main pillars of IMPRINT, alongside exploration. I want puzzles to encourage players to observe the environment, identify a problem and consider which biological adaptation could help them overcome it.

A useful way to analyse this is through the MDA framework developed by Robin Hunicke, Marc LeBlanc and Robert Zubek.

MDA stands for:
- **Mechanics:** The rules and systems available to the player.
- **Dynamics:** How those systems behave when the player interacts with them.
- **Aesthetics:** The experience and emotions created through that interaction.

### Application to IMPRINT

| MDA element | IMPRINT example |
|---|---|
| Mechanics | Collecting Imprints and changing biological traits |
| Dynamics | Experimenting with traits to overcome environmental obstacles |
| Aesthetics | Curiosity, discovery, experimentation and satisfaction |

This framework helps me understand that designing an ability is not enough. I also need to consider how the ability behaves in the environment and what kind of experience it creates.

### Puzzle design considerations

I need to ensure that:
- Players can recognise that an obstacle can be interacted with.
- The environment provides clues about possible solutions.
- Different traits have distinguishable functions.
- Puzzle difficulty increases through new situations and combinations.
- Players understand why an attempted solution succeeds or fails.

I want to avoid puzzles that depend entirely on guessing which transformation the game expects. The system should reward observation and experimentation.

**Reference:** Hunicke, R., LeBlanc, M. and Zubek, R. (2004). “MDA: A Formal Approach to Game Design and Game Research.” *AAAI Workshop on Challenges in Game AI*, WS-04-04.  
https://aaai.org/papers/ws04-04-001-mda-a-formal-approach-to-game-design-and-game-research/

---

## 5. Player Learning and Introducing New Mechanics

IMPRINT has several interconnected systems: collecting samples, acquiring permanent Imprints, partial transformation, complete transformation and compatible trait combinations. Introducing all these systems simultaneously could make the game difficult to understand.

Cao and Liu's paper, *Learning to Play: Understanding In-Game Tutorials with a Pilot Study on Implicit Tutorials* (2022), reviews research into in-game tutorials and studies implicit tutorial approaches. The paper identifies the value of player practice, timely feedback and access to guidance when it is needed.

### Application to IMPRINT

I want players to learn the central mechanic through interaction rather than relying entirely on written instructions.

A possible learning sequence for The Drowned Remnants is:
1. Introduce an organism that can be collected.
2. Allow the player to perform the short sample-collection interaction.
3. Show that a new Imprint has been permanently acquired.
4. Give the player a safe opportunity to experiment with the new trait.
5. Introduce an environmental obstacle that demonstrates its usefulness.
6. Later introduce a puzzle that encourages combinations or a different transformation approach.

This is a proposed tutorial structure, not a finalized level sequence.

### Important design consideration

The player should understand three separate things:
- What an Imprint does.
- How to activate or select it.
- When it can be changed.

The transformation restriction during active puzzle sequences makes this especially important. Players should receive a clear indication that their current configuration will be locked before they begin a puzzle sequence.

**Reference:** Cao, S. and Liu, F. (2022). “Learning to Play: Understanding In-Game Tutorials with a Pilot Study on Implicit Tutorials.” *Heliyon*, 8(11), e11482.  
https://doi.org/10.1016/j.heliyon.2022.e11482

---

## 6. Environment Design, Navigation and Readability

Since IMPRINT is a third-person adventure, the environment needs to communicate its layout and guide players without constantly relying on markers or instructions.

Feichtinger and Lankes's paper, *Where Am I? Design Pointers for Enhanced Spatial Orientation in 3D Games* (2025), discusses spatial orientation in 3D game worlds and synthesizes visual cues such as landmarks, boundaries and colour gradients into practical guidance for level designers.

### Application to The Drowned Remnants

I want the environment to contain recognisable landmarks that help players understand where they are.

Useful examples include:
- The monumental sanctuary structure visible from different parts of the area.
- Large stone arches and bridges.
- Specimen tanks that identify former research areas.
- Different water levels that create recognisable sections.
- Distinctive pathways and structural silhouettes.

The player should gradually understand the layout by exploring the location.

### Water and level readability

The mixed-water approach creates an opportunity to divide the environment into different spatial experiences:
- Dry areas can provide stable exploration and interaction spaces.
- Shallow water can create transitions between sections.
- Deeper water can introduce more challenging traversal situations.

I need to make the boundaries between these areas visually readable. The player should understand which areas are accessible and what kind of movement might be required.

**Reference:** Feichtinger, C. and Lankes, M. (2025). “Where Am I? Design Pointers for Enhanced Spatial Orientation in 3D Games.” *Proceedings of the 20th International Conference on the Foundations of Digital Games*, 54:1–54:4.  
https://doi.org/10.1145/3723498.3723826

---

## 7. Environmental Storytelling

One of the most important narrative elements in IMPRINT is the abandoned ancient civilisation. I do not want the entire history of the civilisation to be explained through dialogue or long written descriptions. I want players to understand parts of its history by exploring the environment.

Clara Fernández-Vara's paper, *Game Spaces Speak Volumes: Indexical Storytelling* (2011), examines how game spaces and their remaining objects can communicate past events. It describes how players can read a space and piece together what has happened there.

### Application to The Drowned Remnants

The environment can communicate the civilisation's history through:
- Damaged specimen chambers.
- Abandoned biological research equipment.
- Broken containment systems.
- Experimental structures overtaken by vegetation.
- Rooms that reveal different stages of the civilisation's research.
- Visual signs that the experiments were not fully successful.

These are proposed environmental storytelling elements.

The aim is to allow players to connect the research facilities with the protagonist's own biological origin. The player should gradually realise that the abandoned research complex is connected to the being they are controlling.

**Reference:** Fernández-Vara, C. (2011). “Game Spaces Speak Volumes: Indexical Storytelling.” *Proceedings of DiGRA 2011: Think Design Play*.  
https://doi.org/10.26503/dl.v2011i1.512

---

## 8. Additional Design Considerations

Through this research, I identified several questions that I need to consider during the development of IMPRINT.

### A. Trait balance
If too many traits provide similar advantages, players may not feel motivated to collect or experiment with different organisms. Each Imprint should have a recognisable function, and combinations should introduce meaningful possibilities rather than simply increasing power.

### B. Biological compatibility
Since some combinations require biological compatibility, I need to establish a clear system for communicating which traits can work together. Compatibility should feel understandable rather than arbitrary.

### C. Transformation readability
Partial and complete transformations should be visually distinguishable. Players should be able to identify which traits are currently active and understand what has changed about their character.

### D. Puzzle configuration lock
Since the player cannot change transformations during an active puzzle sequence, I need to ensure that the player has enough information to prepare beforehand. The transition into and out of a locked puzzle sequence should be clearly communicated.

### E. Exploration versus direction
The game should encourage curiosity without making the player feel lost. Landmarks, environmental composition and visual cues should guide the player naturally.

### F. Vertical slice scope
The Drowned Remnants needs to demonstrate the core gameplay without introducing too many mechanics at once. I should prioritize a small, understandable selection of Imprints and a few meaningful puzzle interactions before expanding the system.

### G. Checkpoint and retry experience
Failure should encourage experimentation rather than make the player feel punished for trying a different solution. Returning to the latest checkpoint should give players a reasonable opportunity to prepare a configuration before attempting the puzzle again.

### H. Communicating permanent collection
Because acquired Imprints remain permanently available, the player needs clear feedback when a sample has been successfully collected and stored. The collection interface should distinguish newly acquired traits from traits already available.

### I. Designing for combinations
I need to test whether a puzzle is solved by a single trait, a combination of traits or a complete transformation. The player should not be forced to test every possible combination to discover the intended interaction.

---

## 9. Research Conclusions

My research helped me understand that IMPRINT depends on more than the transformation mechanic alone. The biological adaptation system needs to connect with environmental design, puzzle readability, player learning and exploration.

The Eternal Cylinder provides a reference for mutation and ability combinations. Metroid Dread demonstrates how abilities can open new environmental opportunities. Subnautica offers useful lessons in underwater exploration and atmosphere.

The academic research helped identify the importance of animal movement, structured game mechanics, player learning, spatial orientation and environmental storytelling.

For The Drowned Remnants, I want these ideas to come together in an environment where the player learns about the ancient civilisation through exploration while using biological adaptations to navigate its abandoned research complex.

My main design priority is to make every acquired Imprint feel meaningful. I want players to understand what they have collected, experiment with how it changes their body and discover how those changes can help them interact with the world.

The central idea of IMPRINT remains:

> **Don't find a way through. Become the way through.**

---

## 10. Bibliography

### Academic research

1. Biewener, A. A., Bomphrey, R. J., Daley, M. A. and Ijspeert, A. J. (2022). “Stability and manoeuvrability in animal movement: lessons from biology, modelling and robotics.” *Proceedings of the Royal Society B*, 289(1967), 20212492.  
   https://doi.org/10.1098/rspb.2021.2492

2. Hunicke, R., LeBlanc, M. and Zubek, R. (2004). “MDA: A Formal Approach to Game Design and Game Research.” *AAAI Workshop on Challenges in Game AI*, WS-04-04.  
   https://aaai.org/papers/ws04-04-001-mda-a-formal-approach-to-game-design-and-game-research/

3. Cao, S. and Liu, F. (2022). “Learning to Play: Understanding In-Game Tutorials with a Pilot Study on Implicit Tutorials.” *Heliyon*, 8(11), e11482.  
   https://doi.org/10.1016/j.heliyon.2022.e11482

4. Feichtinger, C. and Lankes, M. (2025). “Where Am I? Design Pointers for Enhanced Spatial Orientation in 3D Games.” *Proceedings of the 20th International Conference on the Foundations of Digital Games*, 54:1–54:4.  
   https://doi.org/10.1145/3723498.3723826

5. Fernández-Vara, C. (2011). “Game Spaces Speak Volumes: Indexical Storytelling.” *Proceedings of DiGRA 2011: Think Design Play*.  
   https://doi.org/10.26503/dl.v2011i1.512

### Game references

6. ACE Team / Good Shepherd Entertainment. *The Eternal Cylinder*. Official Epic Games Store game description.  
   https://store.epicgames.com/p/the-eternal-cylinder

7. Nintendo. *Metroid Dread*. Official gameplay and ability information.  
   https://metroid.nintendo.com/dread/samus/

8. Unknown Worlds Entertainment. *Subnautica*. Official Steam game description.  
   https://store.steampowered.com/app/264710/Subnautica/

**Access date for online sources:** 4 December 2026.
