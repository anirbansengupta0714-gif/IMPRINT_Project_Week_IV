# IMPRINT — Final Game Flowchart

The diagram below covers the planned full-game progression and the detailed gameplay loop for the selected playable vertical slice, **The Drowned Remnants**.

```mermaid
flowchart TD
    Start([Game Start]) --> Wilds[The Forgotten Wilds<br/>Introduction to exploration and basic Imprints]
    Wilds --> Remnants[The Drowned Remnants<br/>PLAYABLE VERTICAL SLICE]
    Remnants --> Enter[Enter the flooded research complex]
    Enter --> Explore[Explore dry paths, shallow water and deeper sections]
    Explore --> Found{Organism discovered?}
    Found -- No --> Explore
    Found -- Yes --> Sample[Collect a biological sample]
    Sample --> Imprint[Acquire a permanent Imprint]
    Imprint -- Continue exploring --> Explore
    Imprint --> Configure[Configure adaptation outside an active puzzle sequence<br/>Partial or complete transformation<br/>Combine compatible traits]
    Configure --> Begin[Begin active puzzle sequence<br/>Configuration becomes locked]
    Begin --> Use[Use current traits / form to approach the environmental puzzle]
    Use --> Solved{Main puzzle solved?}
    Solved -- No --> Failure[Challenge failed]
    Failure --> Checkpoint[Return to latest checkpoint]
    Checkpoint --> Reconfigure[Reconfigure traits outside the active sequence]
    Reconfigure --> Begin
    Solved -- Yes --> MainComplete[Main environmental puzzle complete]
    MainComplete --> Mechanism[Activate required ancient mechanism(s)]
    Mechanism --> Exit[Reach the level exit]
    Exit --> SliceComplete([Drowned Remnants vertical slice complete])
    SliceComplete --> Sanctuary[The Ancient Sanctuary<br/>Planned final environment]
    Sanctuary --> FinalChallenge[Complete the final challenge]
    FinalChallenge --> Reveal[Discover the truth about the protagonist's creation and the civilisation's downfall]
    Reveal --> End([Full game conclusion])

    subgraph CoreRules[Rules that affect progression]
      Persist[Collected Imprints remain permanently available]
      Transform[Partial form retains humanoid identity<br/>Complete form transforms into a discovered organism]
      Combine[Most traits combine freely<br/>Some require biological compatibility]
      Lock[Configuration cannot change during an active puzzle sequence]
    end
```

## Reading the flow

- The Forgotten Wilds and Ancient Sanctuary are part of the planned full-game progression; the Drowned Remnants is the selected playable vertical slice.
- Organism discovery loops back to exploration when no organism has been found.
- Acquired Imprints remain permanently available. The player may continue exploring to collect more before configuring an adaptation.
- Trait configuration happens outside active puzzle sequences. Once a sequence begins, the current configuration is locked.
- Failure returns the player to the latest checkpoint, where configuration can be adjusted before retrying.
- Success requires the main environmental puzzle to be completed, the required ancient mechanism(s) to be activated, and the level exit to be reached.
- The full-game conclusion follows the final challenge in the Ancient Sanctuary and reveals the protagonist's origins and the civilisation's downfall.

The chart intentionally does not prescribe exact organism abilities, compatible trait pairs, puzzle beats or checkpoint locations; those remain design and prototyping decisions.
