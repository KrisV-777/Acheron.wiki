Acheron, by default, does not provide any complex Events on its own. Instead it relies on external mods to create their own quest and append them to Acherons internal event storage. These events will then be started when combat is ending iff their respective conditions apply

# Adding an Event
Events are stored as `yaml` files in `Data\\SKSE\\Acheron\\Consequences\\<EventType>`. When you want to add a new Event to Acheron, you hence create a new `event.yaml` file and add it to appropriate folder.  
For example, a "Hostile" type event would go into `Data\\SKSE\\Acheron\\Consequences\\Hostile\\MyCoolEvent.yml`

## Types of Events
There are many ways how combat can end and how they end can influence what should happen in an event. Acheron simplifies this division for mod authors by dividing events into 5 categories, which allows you to only focus on a specific environment at a time.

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

## Creating the Config File

### Example
```yaml
Version: 2

Name: Example Name
Description: Some description to describe Event "Example Name"
Quest: 0xABC|Example.esp

Priority: 2
Cooldown: 0
Teleport: false
InCombat: false
Hidden: false

Requirements:
    - Temples.esm
    - Horses.esp

Conditions:
    Assailant:
        RaceType:
            - Human
        Faction:
            - 0x7F30E|Temples.esm: true
            - 0xA7EF|Example.esp: false
        Keyword:
            - 688827|Skyrim.esm: true

    Victim:
        Faction:
            - 0x7F30E|Temples.esm: false
        Keyword:
            - 0xA82BB: false
        Location:
            - 0x976ABC|Horses.esp: false
        Worldspace:
            - 0x3C

    Quest:
        Running:
            - 0x01EA51|Skyrim.esm: false
        Completed:
            - 0x01EA51|Skyrim.esm: false
            - 0x1EA50|Skyrim.esm

```

### Attributes

<details>
  <summary>List of Attributes</summary>

- **Version**:
The version of the *parser* to use, i.e. how your file should be interpreted and read by Acheron. Unless you know what you are doing, it is recommended to leave this at the same version as the guide you are using as reference.

- **Name**:
The (human readable) name of your event. This is the name displayed the the User in Acherons MCM. The name should be unique across all other events in that category, hence I recommend using the following naming scheme: `(<Prefix>) Name`

- Description:
A short (human readable) description for your event. This should be at most 1 sentence long and will be displayed in the MCM as the description text when your event is hovered.

- **Quest**
Acheron Events are all stored as quests. This here should point at the quest form containing the event Acheron should start.

- **Priority**
The priority of your event. Should be one of the following:
  1. _Default Events_ (0); Simple fallback events that require little to no context to be played. No story, fully radiant.
  2. _Common Events_; Generic events which may include some story reference but are mostly radiant still.
  3. _Story Events_; Events which want to start or continue some story. These events are usually not radiant and are intended to advance character/story progression in some way, but aren't time sensitive, i.e. don't _break_ the underlying story when the event isn't played on the very next defeat.
  4. _Priority Events_; 

  #### Priority (Mandatory)
  - 1: (0) Default events; A simple fallback event. These events should contain little to no story and be very generic and radiant
  - 2: (1) Common events; majority of events should be placed here. If you dont know which category to use, you likely want to use this one
  - 3: (2) Story Generic events; Story events, usually with strict conditioning that are NOT time sensitive.  
  Ask yourself: "Does it break my quest if this event doesnt happen the next time the player is defeated?"
  - 4: (3) Story Priority events; Time sensitive story events. Useful when you want a specific event to definitely be chosen in a very specific environment

  #### Cooldown
  The time (in in-game hours) that should pass between individual calls to this event;
  Default: 0

  #### Teleport (Mandatory)
  If this event teleports the player away.

  #### InCombat (Mandatory)
  If this event may start while the player is still in combat.

  #### Requirements
  Other mods this event depends on.

  #### Conditions
  A set of conditions that needs to apply in order for the event to be chosen. Conditions may be written down as scalars (single value) or a map, which case the second entry is either `true` or `false` stating if the value should be present, or not. Scalars are implicitly treated as `true`.

  #### Assailant
  Conditions to run on the faction winning the encounter. For `true` conditions, the condition must evaluate `true` for some actor in the group. For `false` conditions, the condition must be invalid for all actors in the group.

  #### Victim
  Conditions to run on the victim of the group. This is either the player or (in case the player didn't participate) the last actor that has been defeated.

  #### RaceType
  One of:
  - Wolf  
  - Dog  
  - Chicken  
  - Hare  
  - FlameAtronach  
  - FrostAtronach  
  - StormAtronach  
  - Bear  
  - Chaurus  
  - Cow  
  - Deer  
  - ChaurusHunter  
  - Gargoyle  
  - Lurker  
  - Boar  
  - DwarvenBallista  
  - Seeker  
  - Netch  
  - Riekling  
  - AshHopper  
  - Dragon  
  - DragonPriest  
  - Draugr  
  - DwarvenSphere  
  - DwarvenSpider  
  - DwarvenCenturion  
  - Falmer  
  - Spider  
  - Giant  
  - Goat  
  - Hagraven  
  - Horker  
  - Horse  
  - IceWraith  
  - Mammoth  
  - Mudcrab  
  - Sabrecat  
  - Skeever  
  - Slaughterfish  
  - Spriggan  
  - Troll  
  - VampireLord  
  - Werewolf  
  - Wispmother  
  - Wisp  

  #### Faction
  A list of faction forms to check the condition target against

  #### Keyword
  A list of keyword forms to check the condition target against

  #### Location
  A list of location forms to check the condition target against

  #### Worldspace
  A list of Worldspace forms to check the condition target against

  #### Quest
  Conditions to run on a quest

  #### Running
  A list of quest forms to check if they are running or not

  #### Completed
  A list of quest forms to check if they are completed or not

</details>

# Event Start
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
notice how we do not need to check for combat here, as the assailants enemies are all either defeated or dead by the time your event is called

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

# Best Practices
## Use Friend Factions
Hostility in Acheron remains unchanged, so if 2 hostile actors become aware of each other, they *will* turn hostile, independent of their pacification status. To avoid this, create a faction which references itself as a friend and attach it to every Alias in your quest. This way you can avoid that AI packages or dialogue cause combat to break out unexpectedly. 

## Rescue the Player
At the end of your event, make sure the player is neither defeated nor pacified. It is your responsibility to ensure that the player can continue their game as usual once your event ends

## Avoid or handle Combat
By default, Acheron does not disable itself after some Event starts. This means that is technically possible that after combat breaks out during your event, Acheron will start another event once combat has ended again.  
The event that has been started last is claiming ownership of the existing environment. This means that in such cases, your quest is expected to shut down. If this is causes issues in your story, consider temporarily disabling consequences for the duration of your event. (`Acheron.DisableConsequence(true)`).
