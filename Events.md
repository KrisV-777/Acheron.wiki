Acheron, by default, does not provide any complex Events on its own. Instead it relies on external mods to create their own quest and append them to Acherons internal event storage. These events will then be started when combat is ending iff their respective conditions apply

## Types of Events
There are many ways how combat can end and how they end can influence what should happen after everyone sheathed their weapon. Acheron simplifies this division for mod authors by dividing events into 5 categories:

### Hostile
The player and all their followers have all been defeated by some enemy faction with at least one of that enemy faction still being alive and well.

### Follower
The player is defeated, as well as every actor of the enemy faction but a follower is still standing and saved the day!

### Civilian
The player and all their followers are defeated but some (to the player friendly) passerby got in combat with the enemy before they could collect their spoils of war. Think of this as some hunter helping you out and winning, or perhaps an Imperial/Stormcloak patrol helping you out in your time of need.

### Guard
The player and all their followers are defeated by some guard they were in combat with.  
This is similar to the Hostile type, except this time the *enemy faction* is some guard faction.

### NPC
The player was not involved in the encounter.  
Perhaps an Imperial and Stormcloak patrol are clashing near the road and you just pass by. If you do not join the fight and all actors of one faction are defeated, then this event type will be invoked.

## Event Start
When Acheron calls for your event, the following exposition holds:
- All actors which are not defeated will be in combat by the time your quest is started
- Hostility remains unchanged. The "IsHostileToActor" condition/papyrus function will continue to return the expected result

Using these two pieces of information, you can collect every actor of the winning party by filling your first quest alias with some actor which is still in combat and not defeated:
```Java
// Assailant
subject.IsInCombat() == 1 AND subject.HasKeyword( AcheronDefeated ) == 0
```

and the remaining aliases by looking for allies of that actor:

```Java
// Assailant_Ally
subject.IsHostileToActor( Assailant ) == 0 AND subject.HasKeyword( AcheronDefeated ) == 1 OR subject.IsInCombat()
```

similarly, you can obtain the actors the winning party was fighting against, by asking for:
```Java
// Victim_Party
subject.IsHostileToActor( Assailant ) == 1 AND subject.HasKeyword( AcheronDefeated ) == 1
// Victim_Ally
subject.IsHostileToActor( Assailant ) == 1 AND subject.IsHostileToActor( Victim_Party ) == 0 AND subject.HasKeyword( AcheronDefeated ) == 1
```
notice how we do not need to check for combat here, as the enemy actors are all either defeated or dead by the time your event is called

You can also find the actors of a third party by cross checking hostility, and similar for any other n'th party:
```Java
// Third_Party
subject.IsHostileToActor( Assailant ) == 1 AND subject.IsHostileToActor( Victim_Party ) == 1 AND subject.HasKeyword( AcheronDefeated ) == 1
// Fourth_Party
subject.IsHostileToActor( Assailant ) == 1 AND subject.IsHostileToActor( Victim_Party ) == 1 AND subject.IsHostileToActor( Third_Party ) == 1 AND subject.HasKeyword( AcheronDefeated ) == 1
// Fifth_Party...
```

**However**, there is also an important detail to remember here:  
By the time your quest starts, you are in combat. This means that any combat specific events as well as Scenes which stop on combat will fire/stop the moment your quest starts. For that matter, I recommend starting your Quest with an `RegisterForSingleUpdate(0.5)` and putting your actual initialization into the `OnUpdate` code instead and potentially condition combat specific events on some Quest Stage that you set once the `OnUpdate` event is invoked

## Best Practices
- **Use Friend Factions**  
Hostility in Acheron remains unchanged, so when 2 actors become aware of each other, they *will* turn hostile. To avoid this, create a faction which references itself as a friend and attach it to every Alias in your quest. This way you can avoid that AI packages or dialogue cause combat to break out unexpectedly. 
- **When your event ends, ensure that the player is neither defeated nor pacified**  
It is your responsibility to ensure that the player can continue their game as usual once your event ends
- **Think about what happens when combat breaks out again**  
By default, Acheron does not disable itself after some Event starts. This means that is technically possible that after combat breaks out during your event, Acheron will start another event once combat has ended again. The event that has been started is claiming ownership of the existing environment. This means that in such cases, your quest is expected to shut down.  
If this is causes issues in your story, consider disabled consequences for the duration of your event. (`Acheron.DisableConsequence(true)`). Make sure to enable them again afterwards
