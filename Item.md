Items are split into three categories:
* Basic - Unusable items such as currency
* Consumable - Items that can be used, such as health potions
* Equippable - Items that can be equipped, such as a sword
# All
The base price is used to calculate the price at which a shopkeeper will purchase an item. Shopkeepers have a buy and sell price multiplier, which is multiplied with the base price to calculate how much it costs to buy/sell the item.

A buy price multiplier of 1.5 would make a potion of base price 30 cost 45 to purchase. A sell price multiplier of 0.5 would make a potion of base price 30 give 15 if sold.

You cannot sell an item that has a base price of 0 to a shopkeeper.

# Basic
Basic items are the simplest items to create. They should go into the Other.cs file. By default, these items lack the OCCUPIES_SPACE flag, and therefore, do not take up any inventory space. To make one, just extend the BasicItem class.
# Consumable
# Equippable