Acheron is a Death Alternative Framework for Skyrim SE

The goal is to create a streamlined, diverse and fluent gameplay experience by adding various outcomes to death beyond the already established reloading while also offering entirely new ways of being defeated in combat than reloading a save.

---

As a framework attempting to centralize death alternative style projects, Acheron hence offers a variety of ways to be interacted with:
1. [**Events**](https://github.com/Scrabx3/Acheron/wiki/Events)  
Acheron does not offer anything meaningful to the question _what should happen when the player is defeated_, allowing it to stay neutral and bend to pretty much any interpretation of what a Death Alternative should really be doing.  
Events are appended to Acheron through `.yml` files which describe the Event and the environment it should be played in.
2. [**Hunter Pride**](https://github.com/Scrabx3/Acheron/wiki/Hunter-Pride)  
Hunter Pride is used to allow the player to interact with defeated NPC. When a NPC is defeated, the activation prompt is changed to "Defeated" and activating this defeated NPC will open a new menu managed by Acheron. By default Acheron offers options to..
    - *Rescue* a NPC with a potion
    - *Execute* (kill) that NPC
    - *Rob* the NPCs inventory
    - *Drain* (Feed and kill) that NPC   

    but authors may also add their own options to give the player entirely new ways of interacting with defeated NPC; Like poisoning them or tying them up.
3. [**Papyrus**](https://github.com/Scrabx3/Acheron/wiki/Papyrus)  
Acheron also offers a Papyrus API that can be used to be integrated with. This API is primarily going to be used by the two previous options, but consider that you can also use the API to react to an Actor being defeated passively. Like adding a debuff to the Player/a NPC every time they are defeated.
4. [**Validation**](https://github.com/Scrabx3/Acheron/wiki/Validation)  
Less exciting, but just as important, Validation uses `.yml` files to create a config system which allows you to disable Acheron (partially or entirely) under certain conditions. This can be incredibly useful when you want to avoid Acheron to ensure that certain NPC are always killed (never defeated) or that Acheron does not choose an Event which teleports the player away.

