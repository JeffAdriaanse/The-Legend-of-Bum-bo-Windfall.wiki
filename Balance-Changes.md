This page lists all balance changes that are toggled by the 'Balance Changes' option in the 'Windfall Options' menu, as of the most recent mod update. This is also a good place to view the collective balance changes across all updates of the mod when comparing to the vanilla game.

To view statistics and general information regarding collectibles and enemies from the vanilla game, I recommend visiting [The Legend of Bum-bo Wiki](https://thelegendofbumbo.fandom.com/wiki/The_Legend_of_Bum-bo_Wiki). Obviously, information on the wiki does not include changes made in this mod.

Quality of life changes and bug fixes cannot be disabled, even if they indirectly affect game balance.

## General
- Damage taken in the current room is now preserved when reloading a save
  - Progress in the room will not be preserved, only damage taken

### Skull Game
- Skull game coin rewards reworked
  - Old reward: 4 coins (50% chance), 6 coins (50% chance)
    - Average payout: 5 coins
  - New reward: 8 coins (33.333…% chance), 9 coins (33.333…% chance), 10 coins (33.333…% chance)
    - Average payout: 9 coins

## Characters
- Bum-bo the Dead
  - Attack Fly starting spell mana cost increased: 4 → 5
  - Attack Fly no longer rerolls its mana cost in a special way when in the first spell slot
- Bum-bo the Lost
  - Heart tiles no longer naturally appear on the puzzle board
  - Banned several spells
    - Cat Heart
    - Lard
    - Mom's Lipstick
    - Rotten Meat
    - Snack
    - Yum Heart
  - Banned several trinkets
    - Artery
    - Breakfast
    - Dinner
    - Dracula Teeth
    - Stem Cell
    - Swallowed Penny
    - Turtle Shell
- Bum-bo the Weird
  - Magic Marker starting spell mana cost increased: 4 → 6

## Enemies
- Tainted Peeper
  - Movement reduced: 2 → 1
- Mega Poofer
  - On death explosion range reduced 
  - The explosion can no longer damage the player from the back two rows

### Damage Resistance
- Enemy spell/puzzle damage resistance is now weaker
  - Damage is now reduced by 75% (rounded down) instead of being entirely nullified
    - For example, attacking an enemy that has puzzle damage resistance for four puzzle damage will result in the enemy taking one damage. (Attacking for three damage or less will result in no damage taken)

### Champions
- Each enemy now has a chance to spawn as a champion; consequently, it is now possible to encounter more than one champion in a single room
- Champions are now more likely to spawn once the player has unlocked 'Everything Is Terrible!'
- Champion spawn chance is now more balanced across chapters

## Collectibles
- Spells are more likely to cost fewer different colors of mana
- Mana cost reduction has been reworked
  - Spell mana costs are reduced by a percentage of their total mana cost instead of a flat decrease
    - Mana Needle mana cost reduction changed: 1 mana → 25% of total mana cost
    - The maximum mana cost reduction that can be applied to a spell now depends on the spell's base mana cost
      - Specifically, the spell's total mana cost cannot be reduced below 50% of its base mana cost, and also not below two mana total
        - For example, the mana cost of Wooden Spoon (which has a base mana cost of sixteen) cannot be reduced below eight
  - Permanent and temporary mana cost reduction is preserved when rerolling a spell's mana cost

### Spells
- 20/20
  - Base mana cost increased: 4 → 5
- Attack Fly
  - Damage of initial attack changed: 1 → (spell damage)
  - Damage over time is unchanged
- Barbed Wire
  - Effect now lasts for the full room instead of only affecting the next enemy phase
  - Effect now stacks when activating the spell multiple times
  - Effect cannot stack above 3 + (spell damage) damage
  - Description changed: "Melee Attackers Take Damage" → "Damage Attackers In Room"
- Blender Blade
  - Base mana cost reduced: 6 → 5
- Brimstone
  - Damage changed: 3 → (spell damage)
- Converter
  - Special mana cost generation is now preserved when rerolling the spell's mana cost
  - Mana gain on use increased: 1 → 2
- Dog Tooth
  - Damage changed: 1 → (spell damage)
- Euthanasia
  - Damage to attacking enemy reduced: 6 → 5
  - Description changed: "Hurts an Enemy that Hits You" → "Hurts an Attacking Enemy"
  - Notification on use changed: "Hurt Next Enemy!" → "Hurt Next Attacking Enemy!"
- Exorcism Kit
  - Enemy healing reduced: 2 → 1
- Golden Tick
  - Mana cost reduction changed: 1 mana of each color → 40% of total mana cost
- Hair Ball
  - Damage of initial attack changed: 2 → (spell damage)
  - Damage to enemies behind initial target is unchanged
  - Base mana cost reduced: 6 → 5
- Hat Pin
  - Damage changed: 1 → (spell damage)
- Juiced!
  - Base mana cost increased: 4 → 5
- Krampus Cross
  - Base mana cost reduced: 6 → 5
- Lemon
  - Damage changed: 1 → (spell damage)
  - Base mana cost increased: 4 → 5
- Loose Change
  - Recharge time increased: 0 → 1
  - Coin gain on getting hit increased: 1 → 4
- Magic Marker
  - Base mana cost increased: 4 → 6
  - Mana cost now cannot be reduced below 5 total mana
- Mama Foot
  - Will not damage the player if they are at half a heart
  - Base mana cost reduced: 16 → 13
- Mama Shoe
  - Damage changed: 2 → (spell damage)
- Metronome
  - No longer refunds mana when the activated spell is canceled
- Missing Piece
  - Base mana cost reduced: 10 → 8
  - Added notification on use: "Hit Harder In Room!"
- Orange Belt
  - Effect now stacks when activating the spell multiple times in one turn
  - Effect now cannot stack above 3 + (spell damage) damage
  - Damage type changed: puzzle damage → spell damage
  - Effect now always triggers against attacking enemies; previously, the effect only triggered if the enemy hit Bum-bo
- Pause
  - Effect no longer stacks when activating the spell multiple times in one turn
- Pentagram
  - No longer grants puzzle damage when used
- Pliers
  - Damage changed: 1 → (spell damage)
  - Base mana cost increased: 4 → 5
- Rock Friends
  - Number of rocks dropped on enemies changed: 3 → 1 + (spell damage)
  - Description changed: "Hits 3 Random Enemies" → "Hits Random Enemies = to Spell Damage"
  - Base mana cost reduced: 6 → 5
- Roid Rage
  - Effect no longer expires at the start of each turn
- Sleight of Hand
  - Mana cost reduction changed: 1 mana → 25% of total mana cost
- Smoke Machine
  - Notification on use changed: "Super Likely To Dodge Next Hurt!" → "Super Likely to Dodge Next Wave!"
- Stray Barb
  - Damage type changed: puzzle damage → spell damage
  - Effect now always triggers against attacking enemies; previously, the effect only triggered if the enemy hit Bum-bo
  - Description changed: "Enemies May Take Damage" → "Attackers May Take Damage"
- The Virus
  - Base mana cost increased: 2 → 3
  - Effect now always triggers against attacking enemies; previously, the effect only triggered if the enemy hit Bum-bo
  - Effect now expires at the start of each turn
  - Description changed: "Poisons Enemy that Hits You" → "Poisons Attacking Enemies"
- Time Walker
  - Base mana cost reduced: 20 → 16
- Wooden Spoon
  - Base mana cost reduced: 16 → 13
- White Belt
  - Maximum enemy damage threshold reduced: 1 heart → ½ heart
- Yellow Belt
  - Effect now cannot be stacked beyond 75% dodge chance
  - Description changed: "+5% to Dodge Next Attacks" → "+5% to Dodge Attacks"
  - Notification on use changed: "Bum-bo Try To Dodge Next Attack!" → "Bum-bo Try to Dodge Attacks!"

### Chance Based Trinkets
- Chance based trinkets are now affected by Bum-bo's luck stat
  - Specifically, the trigger chances are multiplied by a new luck multiplier, which increases by 10% for each level of luck the player has
- Most chance based trinkets can now stack their effect past 100%, in which case the effect has a chance to be multiplied

### Trinkets
- AAA Battery
  - Activation chance is now affected by Bum-bo's luck stat
  - Activation chance can now stack past 100%, potentially increasing the amount of movement points gained
- AA Battery
  - Activation chance is now affected by Bum-bo's luck stat
  - Activation chance can now stack past 100%, potentially increasing the amount of movement points gained
- Bag-O-Sucking
  - Activation chance is now affected by Bum-bo's luck stat
  - Activation chance can now stack past 100%, potentially increasing the amount of mana gained
- Bloody Battery
  - Activation chance changed: 25% → 15%
  - Activation chance is now affected by Bum-bo's luck stat
  - Activation chance can now stack past 100%, potentially increasing the amount of movement points gained
- Brown Tick
  - Can now upgrade spells that have a recharge time of one
- Curved Horn
  - Activation chance is now affected by Bum-bo's luck stat
  - Activation chance can now stack past 100%, potentially increasing the amount of spell damage gained
- Death
  - Damage to bosses reduced: Fatal damage → 3
- Dracula Teeth
  - Activation chance is now affected by Bum-bo's luck stat
  - Activation chance can now stack past 100%, potentially increasing the amount of healing gained
- Experimental
  - Notification on spell damage up changed: "Gained Item Damage!" → "Gained Spell Damage!"
- Magnet
  - Activation chance is now affected by Bum-bo's luck stat
  - Activation chance can now stack past 100%, potentially increasing the number of coins gained
- Mom's Photo
  - Activation chance is now affected by Bum-bo's luck stat
- Mysterious Bag
  - Activation chance is now affected by Bum-bo's luck stat
  - Activation chance can now stack past 100%, potentially increasing the amount of damage inflicted
- Nine Volt
  - Activation chance is now affected by Bum-bo's luck stat
  - Activation chance can now stack past 100%, potentially increasing the amount of charge gained
- Pink Eye
  - Activation chance is now affected by Bum-bo's luck stat
- Pinky
  - Activation chance is now affected by Bum-bo's luck stat
  - Activation chance can now stack past 100%, potentially increasing the amount of wild tiles placed
- Rainbow Tick
  - Mana cost reduction changed: 1 mana → 15% of total mana cost
- Rat Heart
  - Activation chance is now affected by Bum-bo's luck stat
  - Activation chance can now stack past 100%, potentially increasing the amount of soul hearts gained
- Rat Tail
  - Activation chance is now affected by Bum-bo's luck stat
- Santa Sangre
  - Activation chance is now affected by Bum-bo's luck stat
  - Activation chance can now stack past 100%, potentially increasing the amount of soul hearts gained
- Sharp Nail
  - Activation chance is now affected by Bum-bo's luck stat
  - Activation chance can now stack past 100%, potentially increasing the amount of damage inflicted
- Soul Bag
  - Activation chance is now affected by Bum-bo's luck stat
  - Activation chance can now stack past 100%, potentially increasing the amount of movement points gained
- Stray Barb
  - Activation chance is now affected by Bum-bo's luck stat
  - Activation chance can now stack past 100%, potentially increasing the amount of damage inflicted
- Super Ball
  - Activation chance is now affected by Bum-bo's luck stat
- Swallowed Penny
  - Activation chance is now affected by Bum-bo's luck stat
  - Activation chance can now stack past 100%, potentially increasing the number of coins gained
- Tweezers
  - Activation chance is now affected by Bum-bo's luck stat
  - Activation chance can now stack past 100%, potentially increasing the amount of mana gained
- Wet Diaper
  - Activation chance changed: 25% → 20%
  - Activation chance is now affected by Bum-bo's luck stat
  - Activation chance can now stack past 100%, potentially increasing the amount of movement points gained