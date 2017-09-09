# Overview
Items are split into three categories:
* Basic - Unusable items such as currency
* Consumable - Items that can be used, such as health potions
* Equippable - Items that can be equipped, such as a sword
# All
The base price is used to calculate the price at which a shopkeeper will purchase an item. Shopkeepers have a buy and sell price multiplier, which is multiplied with the base price to calculate how much it costs to buy/sell the item.

A buy price multiplier of 1.5 would make an item of base price 30 cost 45 to purchase. A sell price multiplier of 0.5 would make an item of base price 30 give 15 if sold.

You cannot sell an item that has a base price of 0 to a shopkeeper.

# Basic
Basic items are the simplest items to create. They should go into the Other.cs file. By default, these items lack the OCCUPIES_SPACE flag, and therefore, do not take up any inventory space. 

To make one, just extend the BasicItem class and fill in the base() call.
# Consumable
Consumable items go into the Consumable.cs file.

Extend the ConsumableItem class and fill in the base call. TargetType gives the potential for offensive consumable items. GetEffects() is the method that causes the consumable item to have an effect on the target. The most common effect is probably healing, which is a AddToModStat effect.

Another effect would be adding a buff to a character. Use the AddBuff effect for that.

Currently there is no way for consumable items to be used on dead characters because of this line:  

    public bool IsUsable(SpellParams caster, SpellParams target) {  
        return caster.Stats.State == Characters.State.ALIVE;  
    }

I would change this line, but then I would have to make sure there's a lazy way to create consumable items that can't target the dead. BasicConsumableItems in the future, possibly?

## Stats
Stats have two components, a mod and a max value. The max value controls the "true" value of the statistic, much like how a character has a maximum health. The mod value controls the current value of the statistic, which may be lower than the max value.

# Equippable
Equippable items go in the Equippable.cs file. You extend the EquippableItem class. Stats are added within the constructor block with Stats.Add(...).

Don't be afraid to give equipment (especially early ones) negative stats to balance out the positive stats!

If you would like a piece of equipment to give the wearer a buff, you can override the CreateBuff() method, and return the buff you want to bestow upon the wearer.

Note: Some buffs can be dispelled (meaning they'll disappear when you sleep), and some buffs will time out. If you want an armor that gives you health regeneration, you won't be able to just use the healing over time potion's limited duration effect, you'll have to extend Buff and make an entirely new healing over time buff.

# How do I get my item in game?
Enemies can drop it, or a shop can sell it. If you're particularly ambitious, you could code a PageGroup and have looting the item be associated with a one-time button.