# 07 — Game Flow and Levels

## Overall progression

The planned game progression moves through three environments:

1. **The Forgotten Wilds** — introduction to exploration, organism discovery and basic Imprints.
2. **The Drowned Remnants** — partially flooded ancient research complex; selected playable vertical slice.
3. **The Ancient Sanctuary** — final challenge and revelation about the protagonist's creation and the civilisation's downfall.

## Core gameplay flow

Start level → Explore environment → Discover organism → Collect biological sample → Add permanent Imprint → Configure compatible traits outside active puzzle sequences → Enter puzzle sequence → Use current configuration to solve environmental challenge.

**Success branch:** Complete main puzzle → Activate required ancient mechanism → Reach exit → Complete level / progress.

**Failure branch:** Fail active challenge → Return to latest checkpoint → Prepare a configuration outside the active puzzle sequence → Retry.

## Transformation decision

Outside an active puzzle sequence, the player can manage traits and transformations. During an active puzzle sequence, the configuration is locked until the sequence is completed or failed.

## Vertical slice flow — The Drowned Remnants

Enter the research ruins → Explore dry, shallow-water and deeper-water areas → Discover organisms → Collect Imprints → Prepare partial or complete transformations → Attempt the main environmental puzzle → Activate required ancient mechanism → Reach the exit → Vertical slice complete.

## Full-game ending

After progressing through the planned environments, the player reaches the Ancient Sanctuary. Completing its final challenge reveals the truth about the protagonist's creation and the ancient civilisation's downfall.

## Diagram status

The written flow specification and a Mermaid draft are present in `flowcharts/IMPRINT_GAME_FLOW.mmd`. The final presentation-ready diagram still needs to be reviewed for visual hierarchy, level/rule coverage and clear success/failure paths. Exact puzzle beats, organism abilities, mechanism dependencies and checkpoint positions remain to be designed; they should not be invented in the final diagram.
