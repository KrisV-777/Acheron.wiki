Acherons goal is to reshape what it means to *die* in Skyrim by adding an intermediate **defeat** state between *life* and *death*. However there are situations in which creating this intermediate step can create issues, situations where there was never intended to be another way to escape other than "kill or be killed".
Ignoring these situations, enforcing the *intermediate step* anyway, can create various issues, such as:
- Scripts becoming stuck due to their ending condition never expecting another outcome than the death of (at least one of) the participants
- A boss fight becoming impossible to progress because the arena locks up after the fight starts, disallowed you to "rejoin and try again" after being kicked out
- The game outright soft locking because some door won't open until the enemy NPCs are dead
- And many more

To prevent these things from happening, Acheron will purposefully not prevent any of the participating actors from dying. Skipping the intermediate step if it knows that not doing so will create issues. However, it isn't possible to be aware of *all* these situations from the get go, especially not if they are added by other mods.

## Exclusion
To inform Acheron of instances in which it should not take any actions to intervene with the vanilla behavior (death on 0 hp), you need to write custom `yaml` files and store them in `Data\SKSE\Acheron\Exclusion`. These `Exclusion.yaml` files use the following basic structure:

```yaml
TODO...
```

Let's go over each key:

TODO...
