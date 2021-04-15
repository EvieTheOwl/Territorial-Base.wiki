# How locking works
Locks in territorial are a little unique. As a player you are able to lock literally any block entity ([What is a block entity?](https://minecraft.gamepedia.com/Block_entity)), vanilla or modded. This lock doesn't make the block un-breakable but instead makes it much harder to get into. There are different tiers of locks available from the ordinary padlock crafted using iron to the netherite lock which is pretty tricky to get into.

## Lock Properties
| Lock name | Blast resistance | Mining speed modifier | Break time | Break time (efficiency 5) |
| --- | --- | --- | --- | --- |
| Padlock | 4 (TNT) | 1.5% | 28s | 5s |
| Gold Padlock | 1 (Ghast) | 10% | 10s | 1s |
| Diamond Padlock | 6 (Charged creeper/End crystal) | 0.78% | 46s | 15s |
| Netherite Padlock | 8 (Wither) | 0.52% | 1 min 20s | 20s |

* `Un-enchanted break time` - Based upon how long it takes to break a chest with a diamond axe
* `Enchanted break time` - The same but with an efficiency 5 axe

## Locking a block
1) Craft a padlock and rename it in an anvil with a unique, memorable name
2) Craft a key and place in the crafting grid alongside the padlock
2) Shift right click on any block you want to lock with the padlock

`Note: The 2nd step can be skipped by disabling in the config`

## Accessing a locked block
Simply make sure you have a matching key in your inventory or in your hand. You can also store keys on keyrings

## Giving access to other players
Give another player a key which matches your locks id. To change the name of a key simply place in a crafting grid alongside a padlock or rename it in an anvil

## Removing a lock
Shift right click a locked block with the correct key in hand

## Breaking into locked blocks
### 🔓 Lockpick Method
Your best bet for getting into a locked block is by using a lockpick. These are easy to craft and are enchantable, be warned however they tend to break easily.
  
### ⛏️ By brute force
It will take a lot longer to break the lock but you can try anyway. Note that for blocks with an inventory such as a chest, not all the items will be retrieved once the lock is broken and the longer it takes to break the less likely you are to get anything out

### 🧨 Explosions
You can try blowing it up. Different locks have different blast resistances though with the netherite lock being entirely blast proof

### 🔑 Using a key
If you don't own a lock it's name gets obfuscated using squiggly magic text. If for example however you kill a player and they drop a key you can use this key and check if it fits any containers nearby. It is also possible to shift click and remove the lock entirely if you feeling extra mean 🤩

## Config options

**Simple Locking** - By default the 2nd step where a key is required by a player to unlock a block is enabled. This can however be disabled to make locking a block a bit easier by setting `requiresKey` to `false`

**Streamers** - There is a config option called `showLockName` which if set to `false` will hide the locks name, this may be useful when streaming to make sure no one makes a key with the same name as your lock and griefs/steals your stuff

**Block break time** - The `breakMultiplier` value within the config can be used to increase or decrease the speed at which the locked entities can be broken
