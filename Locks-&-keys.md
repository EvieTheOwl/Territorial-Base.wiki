# How locking works
Locks in territorial are a little unique. As a player you are able to lock literally any block entity ([What is a block entity?](https://minecraft.gamepedia.com/Block_entity)), vanilla or modded. This lock doesn't make the block un-breakable but instead makes it much harder to get into. There are different tiers of locks available from the ordinary padlock crafted using iron to the netherite lock which is pretty tricky to get into.

## Lock Properties
| Lock name | Blast resistance | Mining speed modifier | Break time | Break time (efficiency 5) |
| --- | --- | --- | --- | --- |
| Padlock | 4 (TNT) | 1.5% | 28s | 5s |
| Gold Padlock | 1 (Ghast) | 10% | 10s | 1s |
| Diamond Padlock | 6 (Charged creeper/End crystal) | 0.78% | 46s | 15s |
| Netherite Padlock | 8 (Wither) | 0.52% | 2 mins | 20s |

* `Un-enchanted break time` - Based upon how long it takes to break a chest with a diamond axe
* `Enchanted break time` - The same but with an efficiency 5 axe

[Mining speed modifier graph](https://imgur.com/a/a53Ta1O)

## Locking a block ([Video Example](https://streamable.com/e/lo3z08))
1) Craft a padlock and rename it in an anvil with a unique, memorable name
2) Shift right click on any block entity you want to lock, this can be a chest, enchantment table, modded block etc...

## Giving access to other players
1) Craft a key and rename it in an anvil to the same name as your padlock
2) Give it to another player
3) That player can now access the chest whenever the key is in there hand, inventory or key ring / wallet

## Breaking a lock
### 🔓 Lockpick Method
Your best bet for getting into a locked block is by using a lockpick. These are easy to craft and are enchantable, be warned however they tend to break easily.
  
### ⛏️ By brute force
It will take a lot longer to break the lock but you can try anyway. Note that for blocks with an inventory such as a chest, not all the items will be retrieved once the lock is broken and the longer it takes to break the less likely you are to get anything out

### 🧨 Explosions
You can try blowing it up. Different locks have different blast resistances though with the netherite lock being entirely blast proof

## Config options

**Streamers** - There is a config option called `showLockName` which if set to `false` will hide the locks name, this may be useful when streaming to make sure no one makes a key with the same name as your lock and griefs/steals your stuff

**Block break time** - The `breakMultiplier` value within the config can be used to increase or decrease the speed at which the locked entities can be broken
