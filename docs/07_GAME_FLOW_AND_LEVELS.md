# 07 — Game Flow and Levels

## Overall progression

The planned game progression moves through three environments:

1. **The Forgotten Wilds** — an overgrown natural environment introducing exploration, organism discovery and basic Imprints.
2. **The Drowned Remnants** — a partially flooded ancient research complex; this is the selected playable vertical slice.
3. **The Ancient Sanctuary** — the original research site, where the final challenge reveals the protagonist's origins and the civilisation's downfall.

The Forgotten Wilds and Ancient Sanctuary are part of the planned overall journey. The Drowned Remnants is the selected playable vertical slice; the other environments are not being claimed as completed playable builds.

## Core gameplay flow

Explore the environment → discover an organism → collect a biological sample → permanently acquire the Imprint → configure traits and transformations outside an active puzzle sequence → begin the puzzle sequence → use the current configuration to solve the environmental challenge.

**Exploration branch:** If no organism is found, continue exploring. After collecting an Imprint, the player may continue exploring for more organisms or prepare an adaptation.

**Success branch:** Complete the main environmental puzzle → activate the required ancient mechanism(s) → reach the level exit → complete the level.

**Failure branch:** Fail the active challenge → return to the latest checkpoint → adjust the configuration outside the active sequence → retry the puzzle.

## Transformation and configuration rules

- Partial transformation keeps the protagonist in a humanoid form while adapting selected body parts.
- Complete transformation changes the protagonist fully into a discovered organism and is selected through a transformation menu.
- Most traits can be combined freely; some combinations require biological compatibility.
- Collected Imprints remain permanently available.
- Players can change configurations outside active puzzle sequences. The selected configuration is locked during an active sequence.

## Vertical slice flow — The Drowned Remnants

Enter the flooded research complex → explore dry pathways, shallow water and deeper sections → discover organisms → collect samples and acquire permanent Imprints → prepare partial or complete transformations → attempt the main environmental puzzle → activate the required ancient mechanism(s) → reach the exit.

If the player fails the active challenge, they return to the latest checkpoint and can prepare a different configuration before retrying.

## Full-game conclusion

After the planned progression through the environments, the player reaches the Ancient Sanctuary. Completing its final challenge reveals the truth about the protagonist's creation and the ancient civilisation's downfall.

## Diagram and completion conditions

The final editable Mermaid flowchart is stored in `flowcharts/IMPRINT_GAME_FLOW.mmd`, with a GitHub-rendered preview in `flowcharts/IMPRINT_Game_Flowchart.md`.

The Drowned Remnants vertical slice is complete when the player:
1. Completes the main environmental puzzle.
2. Activates the required ancient mechanism(s).
3. Reaches the level exit.

Exact controller bindings, organism abilities, specific compatible trait pairs, detailed puzzle beats, mechanism dependencies and checkpoint positions are not prescribed by this flowchart because those details have not yet been finalized.
