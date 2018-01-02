Turn-based combat takes place in a 2d side-scrolling arena. Each arena may have a maximum of six (6) units total, including the player and their companion. Turns progress in a fixed pattern, starting with the unit with the highest speed and continuing until all units have gone before starting again.

# Win / Loss States

The player will win the battle if all entities with alliances different from their own are KO'd or permanently stunned. The player will lose if they are KO'd, regardless of whether their companion is still active. 

If the player is defeated, they lose the contents of their inventory, excepting any special items. They will also be returned to the closest town, and will lose several in-game hours of time. They may also have to deal with Mistress Sera's wrath, if they are unable to fulfill her demands.

# Entity Stats

Unit stats are divided into two types: **Stats** and **Resources**.

A **Stat** is a struct containing two variables: int _max_ and int _current_. _Max_ represents the true value of the stat, and should not be changed. _Current_ represents the stat as it is affected by status effects and other factors. 

A **Resource** is a struct containing three variables, int _max_, int _trueMax_ and int _current_. _TrueMax_ represents the proper maximum value of the resource, and should not be changed. _Max_ represents the maximum value of the resource as it is affected by status effects and other factors. _Current_ represents how much of the resource remains to be used. Best practice is to not allow this value to drop below zero.

Both Stats and Resources have a method called Reset() which sets current = max, but Resources also have a method called TrueReset(), which sets current = max = trueMax.

As of time of writing, entities have the following stats:

**Resources**

hp - Represents current health

mov - Represents ability to move across the battlefield.

lust - Represents current level of arousal. (This stat is displayed in reverse; although it will appear to the player to increase, in code it decreases just like any other resource) (TODO - Not fully implemented)

**Stats**

atk - Represents capacity for damage output with basic attack.

spd - Represents speed. Faster entities get to go before slower ones.

movRegen - Represents the amount of mov regenerated at the end of an entity's turn.


def - Represents resistance to physical damage.
resFire - Represents resistance to fire damage.
resSound - Represents resistance to sound damage.
resSalt - Represents resistance to salt damage.
resSilver - Represents resistance to silver damage.

Resistances can be accessed via GetResistance(string res).

# Movement

Each entity has the ability to move back and forth across the battlefield. Each time an entity moves, their mov.current stat is reduced. The player regains mov when returning to the position they started their turn in, allowing them to experiment with different strategies during their turn. At the end of their turn, all entities regain an amount of mov equal to their movRegen.current stat. If an entity has no remaining mov, they cannot move any further.

Entities cannot move across other entities if their Blocking variable is true. In the case of multi-tile entities, or spontaneous orgies, an entity that tries to move across the mass will need to cross the entire mass without stopping (this still only consumes one mov point).

Certain attacks are limited to adjacent units only, and others hit multiple units at once, so the player will need to move back and forth in order to both avoid attacks, and trigger them in more opportune places so that other units are also hurt. Since the player's main sources of damage is their limited supply of potions and their AI-controlled partner, this is often the best way to influence the outcome of battle.

# Actions

Entities perform actions by setting three variables, Entity _currentTarget_, delegate Empty _currentAttack_, and string _currentAnim_ (which can be done using SetAttack()) then using the PlayAttack() method, which triggers currentAnim. The animations performed by PlayAttack should contain two animation events, one being RunAttack() (which runs currentAttack on currentTarget) and the other being Advance(), which advances the battle to the next turn.

Player actions are performed through button presses. First, the player selects an action they wish to perform (this may be using an item, performing an attack, grappling, or fleeing). Then, they select an entity they wish to perform this action on. Provided the entity is within range (as displayed by the presence of a red attack indicator) the entity returns a self-reference to the player, who plays the attack and advances the battle.

Enemy and companion actions are controlled through AI via similar means.

**Types of Player Actions:**

Attack - Simple attack which deals your current weapon's damage (TODO) to one adjacent enemy.

(TODO)Grapple - Grabs an adjacent entity and forces them into an impromptu sex scene, which lasts for a maximum of three turns. During this time, both participants are unable to attack, and damage done to one also damages the other. Each turn, both participants' lust.current is increased by a semi-random amount, until one maxes out and ends the encounter. Whichever entity orgasms first will become permanently stunned until the end of battle, while the other has their lust reset to zero. When the player does this, it will generate a Monster Essence item, regardless of whether or not the encounter was successful. Enemy units are also able to perform this action. 

(TODO)Flee - Attempts to flee the battle, prematurely ending it. If this is not successful, the player loses a turn. This will also vastly increase the chance for an enemy to successfully grapple them. (as of the time of this writing, the Flee button instead advances battle for debug purposes.)

Use Item - Uses an item on an enemy. This may be a potion, which affect a single target and can only be used on adjacent entities, or a bomb, which has infinite range and may affect multiple targets. Potion ingredients obviously cannot be used for this purpose, as they have no function by themselves.


# Set Pieces

Each tile of the map may contain up to six (6) set pieces. These can range from bushes to statues to big ol floppy dildoes to whatever. Some set pieces have in-combat effects, while others do not. An example is a bush, which may contain alchemy ingredients, which can be set on fire to damage entities over time, destroying the loot in the process.

The set piece a unit is standing on is determined using Entity.LocNormal, which returns the location of an entity normalized around the center of the setPieces array. As an example, if a battle contains three units, the entity at loc = 0 will be standing on setPieces[1].