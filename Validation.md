Acherons goal is to reshape what it means to *die* in Skyrim by adding an intermediate **defeat** state between *life* and *death*. However there are situations in which creating this intermediate step can create issues, situations where there was never intended to be another way to escape other than "kill or be killed".
Ignoring these situations, enforcing the *intermediate step* anyway, can create various issues:
- Scripts becoming stuck due to their ending condition never expecting another outcome than the death of (at least one of) the participants
- A boss fight becoming impossible to progress because the arena locks up after the fight starts, making another attempt impossible
- The game outright soft locking because some door won't open until the enemy NPCs are dead
- And many more

Preventing these issues from happening is essential for a fluid gameplay experience and thus, Acheron will purposefully not intervene vanilla combat mechanics.

## Native Validation
This is a list of all instances in which Acheron does not intervene default combat behavior:

<details>
  <summary>Show list</summary>

- Defeates are disabled entirely...
  - during the Vanilla Intro (Unbound)
  - while fighting specific enemies:
    - Alduin
    - Paarthurnax
    - Durnehviir
    - Miraak
    - Miraaks Dragons
    - Gaius Maro
    - Emperor
    - Emperor Decoy
    - Astrid (Finale)
    - Mercer Frey (Thieves Guild Finale)
    - Malkoran
    - Malkoran's Shade
    - Vigilant Tyranus
    - The Caller
    - Gelebor (Finale)
    - Ancano (Finale)
    - Cicero (Only during "Cure for Madness")
    - Tullius/Ulfric (Civial War Finale)
    - Dexion (During "The Prophet")
    - Harkon (Finale)
    - Weylin
    - Vilkas (During Training)
  - during Vanilla Brawling Fights
  - during the Dark Brotherhood Sanctuary Raid
  - while locked in Boethia's Sacrifice Pole *(the locked in actor can neither defeat nor be defeated)*

- These NPC cannot be defeated:
  - Any and all Dark Brotherhood Assassination targets (While their respective quest is active)

- These NPC will always kill you:
  - Estomo
  - Stalf (During "The Bloodstone Chalice")
  - Salonia Caelia (During "The Bloodstone Chalice")


</details>

## Exclusion
To inform Acheron of instances in which it should not take any actions to intervene with the vanilla behavior (death on 0 hp), you need to write custom `yaml` files and store them in `Data\SKSE\Acheron\Exclusion`. These `Exclusion.yaml` files use the following basic structure:

```yaml
TODO...
```

TODO... Explain every attribute
