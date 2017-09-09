# Overview
Characters use SpellBooks to cast Spells on targets.

# BasicSpellBook
Most spells cannot target the dead. Extending this class allows you to be lazy and not write in the "can't target dead people" check for every spell.

## TargetType
Denotes whether a SpellBook is for creating friendly-targeted or enemy-targeted spells.

## SpellType
The category of a spell. Damage spells are OFFENSE types.

## CreateDescriptionHelper()
This is where you would put the description for the SpellBook.

## GetHitEffects
If you don't override IsHit, you spell will always hit, so this is where you would put your various spell effects.