## Design notes
A goal of the Enhanced Randomizer is to emulate the original randomizer mode in Bloodstained Ritual of the Night.  The Enhanced Randomizer offers additional tweaks and options to help vary gameplay.  However, the primary usage is to shuffle all chests, shuffle all enemy drop tables, shuffle all enemy shards, shuffle the saves and warps, provide a randomized shop, provide randomized quests, provide a randomized crafter.  In addition, there is some basic logic to ensure the vast majority of the game can still be accessed.

## Logic:
* Zangetsuto, Silver Bromide, and the Carpenter Key cannot be placed:
  * behind Craftwork, 
  * in the Den of Behemoths, 
  * in the Icy Tomb, 
  * under the bridge in Oriental, 
  * under the bridge in Tower or the highjump chest above Valac, 
  * in the Gebel's glasses chest that requires all shards, 
  * in the two carpenter chests.
* Silver Bromide cannot be placed in the above mentioned chests.  In addition, Silver Bromide cannot be placed in the Bridge of Evil, or the Underground Sorcery Lab.
* An early enemy is guaranteed to have one of six movement shards.
  * **The six shards are:** Dimension Shift, Reflector Ray, High Jump, Double Jump, Craftwork, and Invert.
  * **The early enemies are:** Seema, Aello, Cannon Morte, Dullahammer, Bone Morte, Ghost, Bat, Giant Rat, Dullahammer Head, Forneus, Gierumund, Blood Grinder Knight, Sabnock, Mocoweed, Barbatos, Plume Parma, Toad, Killer Barber, Demon, Poltergeist, Ordog, Cyhyreath, Nyabon, Gargoyle, Bloodbringer, and Vepar.
* Logic is not perfect.  There still remains an approximate chance of 0.25% that the seeds that will not be completeable.

Static shards:
* Craftwork always has Shortcut
* Glutton Train always has Hammer Knuckle
* Shortcut globes/candles always have shortcut
* Silver Knight globes/candles always have Silver Knight
* Deep Sinker globe/candle always has Deep Sinker

Every enemy has a unique shard with the exception of Morte.  This includes enemies that previously had duplicate shards such as Puppy and Rocky, Moco Weed and Giant Moco Weed, etc...

## Enemy Drop Tables
* Enemy drop tables are shuffled, but not each individual drop.  For example, the enemy that drops a shovel will also be the enemy the drops the shovel armor.
* The drop rates are unchanged.

## Chests
Each chest that exists in the normal game exists somewhere in the enhanced randomizer.
Chest types are shuffled regardless of their contents.  This means that a blue chests that respawn can contain items that normally appear only once in the game.

## Shop
The shop randomly selects from all of the available items excluding Zangetusto.  For items that normally do not have a price, a random price is assigned between the range of 20000 and 56000.

## Crafter
* The crafter will contain random items with random ingredients of quantities 1-4.  There is no logic to check if it is possible to craft everything.
* Zangetsuto is never an input or an output.
* One crafting recipe is always be made using 1 Bat Feather plus 1 Melted Bone.  It will have an Alkahest cost of 1.
* All other recipes have a chance to require 1-4 random items.  (20% chance to require 1 item, 40% for 2 items, 20% for 3 items, and 20% for 4 items.
* Alkahest costs are randomized between 1 and 18.
* The crafter will always have the excess shards that were not placed on enemies as well as a few duplicates for a total of 12 craftable shards.
* Obtaining recipe books will unlock additional random crafts of the same amount that the book would normally unlock.
* Cooking is unchanged.

## Save / Warps
By default, the saves and warps are shuffled similar to the base randomizer with one exception that the save/warp before Alfred is always a warp.  This helps prevent a softlock scenario.

## Quests
* Lindsay's Murder's dead quest has randomized enemy targets and quantities.  The rewards are randomized.
* Abigail and Susie's quests inputs are unchanged.  The rewards are randomized.