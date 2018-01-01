Turn-based combat takes place in a 2d side-scrolling arena. Each arena may have a maximum of six (6) units total, including the player and their companion. Turns progress in a fixed pattern, starting with the unit with the highest speed and continuing until all units have gone before starting again.


# Entity Stats

Unit stats are divided into two types: **Stats** and **Resources**.

A **Stat** is a struct containing two variables: int _max_ and int _current_. _Max_ represents the true value of the stat, and should not be changed. _Current_ represents the stat as it is affected by status effects and other factors. 

A **Resource** is a struct containing three variables, int _max_, int _trueMax_ and int _current_. _TrueMax_ represents the proper maximum value of the resource, and should not be changed. _Max_ represents the maximum value of the resource as it is affected by status effects and other factors. _Current_ represents how much of the resource remains to be used. Best practice is to not allow this value to drop below zero.

Both Stats and Resources have a method called Reset() which sets current = max, but Resources also have a method called TrueReset(), which sets current = max = trueMax.


# Actions

Entities perform actions by setting three variables, Entity _currentTarget_, delegate Empty _currentAttack_, and string _currentAnim_ (which can be done using SetAttack()) then using the PlayAttack() method, which triggers currentAnim. The animations performed by PlayAttack should contain two animation events, one being RunAttack() (which runs currentAttack on currentTarget) and the other being Advance(), which advances the battle to the next turn.

Player actions are performed through button presses. First, the player selects an action they wish to perform (this may be using an item, performing an attack, grappling, or fleeing). Then, they select an entity they wish to perform this action on. Provided the entity is within range (as displayed by the presence of a red attack indicator) the entity returns a self-reference to the player, who plays the attack and advances the battle.

Enemy and companion actions are controlled through AI via similar means.