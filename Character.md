# Overview
Characters are the basic unit of this game. Representing a bundle of stats, items, equipment, and more. Only the Brain of a character needs to be extended from a base class. Everything else is created through functions.

Characters should go in a <AreaName>NPCs file. These files should be in the Scripts.Game.Defined.Characters namespace.

# StandardEnemy()
Probably the easiest way to create an enemy. Calling this automatically allows the NPC to drop items and give experience. Other helper methods can be found in CharacterUtil. Note that most these methods return character, allowing for method chaining. Bool isAdded can be used to give enemies a chance of having certain items by using Util.IsChance() as the parameter.

# Brain
The brain is the decision maker of the character. Player characters have a brain that creates buttons for the player to input commands. Creating NPCs with unique behavior will require you to extend the brain class.

## PriorityBrain
This simple brain just goes down a list of possible actions until it hits an action that is performable. BigKnight uses this Brain to cast Counter whenever it can, and Attack if it cannot.

## BasicBrain
This brain can be used to make more advanced AIs. See the Replicant's brain implementation.

# How do I get my character in game?
Include them in an encounter, which needs to be included in a stage, which needs to be included in an area.