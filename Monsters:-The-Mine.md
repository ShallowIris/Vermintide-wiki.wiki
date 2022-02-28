- [Barricade](#barricade)
- [Clan Rat Halberdier](#clan-rat-halberdier)
- [Clan Rat Maceman](#clan-rat-maceman)
- [Clan Rat Warrior](#clan-rat-warrior)
- [Deathmaster](#deathmaster)
- [Doomwheel](#doomwheel)
  - [Doomwheel Torchrat](#doomwheel-torchrat)
- [Globadier](#globadier)
- [Grey Seer](#grey-seer)
  - [Rat Ogre Bonebreaker](#rat-ogre-bonebreaker)
  - [Council Guard](#council-guard)
  - [Council Guard Captain](#council-guard-captain)
- [Gutter Runner](#gutter-runner)
- [Hell Pit Abomination](#hell-pit-abomination)
  - [Hell Pit Heart](#hell-pit-heart)
  - [Hell Pit Liver](#hell-pit-liver)
  - [Hell Pit Rib](#hell-pit-rib)
- [Rat Ogre Rage](#rat-ogre-rage)
- [Rat Ogre Sly](#rat-ogre-sly)
- [Ratling Gunner](#ratling-gunner)
- [Sack Rat](#sack-rat)
- [Slave Rat Halberdier](#slave-rat-halberdier)
- [Slave Rat Swordsman](#slave-rat-swordsman)
- [Stormfiend](#stormfiend)
  - [Stormfiend Stalactite](#stormfiend-stalactite)
- [Stormvermin Halberdier](#stormvermin-halberdier)
- [Stormvermin Warrior](#stormvermin-warrior)
- [Unclean Hybrid](#unclean-hybrid)
  - [Wolf Rat Mutated](#wolf-rat-mutated)
  - [Unclean Showcage](#unclean-showcage)
- [Warlock Engineer](#warlock-engineer)
- [Warpfire Thrower](#warpfire-thrower)
- [Wolf Rat](#wolf-rat)

# Black Hunger

Long fight(hp under 70%) make certain monsters to enter frenzy and binge on whatever they see. The quick will eat the dead and heal themself, with some buffs.

> |      |      | apprentice | veteran  |  champion  |                           |
> | :--- | :--- | :---------- | :-------- | :---------- | :------------------------ |
> | size | heal | dot heal    | dot heal  | dot heal    | buffs                     |
> | 1    | 30%  | 2\*3rds     | 3\*3rds   | 4\*3rds     | spd +3, DMG +20%, ACC +10 | 
> | 2    | 45%  | 3\*3rds     | 4\*3rds   | 5\*3rds     | spd +4, DMG +25%, ACC +15 | 
> | 3    | 60%  | 4\*3rds     | 5\*3rds   | 6\*3rds     | spd +5, DMG +30%, ACC +20 | 

Used by: Clanrat, Slave Rat, Stormvermin

## Barricade

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/p1.png]]

<details><summary>STAT</summary>

>**TYPE**: Carpentry<br/>**INITIATIVE**: 0 per rds

> |            | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | veteran    | 58  | -      | 0    | 0   | 500%     | 60%        | 500%      | 500%       | 500%     |
> | champion   | 78  | -      | 0    | 0   | 500%     | 80%        | 500%      | 500%       | 500%     |

> SPAWN: guard certain monsters, reflects 30% of DMG taken
> hp_reaction: if HP 50% or below, it cannot guard monsters anymore.

</details>

<details> <summary>SKILL</summary>

> | .id                        | .type   | .atk   | .dmg | .crit | .launch | .target | .effect                       | .misc     |
> | :------------------------- | :------ | :----- | :--- | :---- | :------ | :------ | :---------------------------- | :-------- |
> | "barricade_reinforcements" | ""      |        |      |       | 4321    |         | ""VB Summon Reinforcements 3" |           |
> | "barricade_reinforcements" | ""      |        |      |       | 4321    |         | ""VB Summon Reinforcements 5" |           |

` barricade_reinforcements: Summon a Stormvermin squad `

</details>

<details><summary>AI & ATTRIBUTES</summary>

***Reinforcements!***: At the start of round 7, will call reinforcements and disappear.

---

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/vmt_barricade),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L64-L67),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L176-L183),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L5-L15)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-950008468

## Clan Rat Halberdier

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/clanrat_halberdier.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, MAN<br/>**INITIATIVE**: 1 per rds

> |            | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 10  | 7.50%  | 0    | 5   | 25%      | 10%        | 10%       | 10%        | 10%      |
> | veteran    | 15  | 16.25% | 0    | 6   | 45%      | 30%        | 30%       | 30%        | 30%      |
> | champion   | 21  | 30.00% | 0    | 7   | 65%      | 50%        | 50%       | 50%        | 50%      |

</details>

<details> <summary>SKILL</summary>

> | .id            | .type   | .atk   | .dmg | .crit | .launch | .target | .effect                | .misc     |
> | :------------- | :------ | :----- | :--- | :---- | :------ | :------ | :--------------------- | :-------- |
> | "CRH_stabbing" | "melee" | 77.5%  | 4 8  | 6%    | 432     | 34      | "CRH Debuff MoveRes 1" |           |
> | "CRH_stabbing" | "melee" | 83.75% | 5 11 | 11%   | 432     | 34      | "CRH Debuff MoveRes 3" |           |
> | "CRH_stabbing" | "melee" | 97.5%  | 8 16 | 12%   | 432     | 34      | "CRH Debuff MoveRes 5" |           |
> | "open_wounds"  | "melee" | 72.5%  | 2 3  | 2%    | 1       | 1234    | "CRH Bleed 1"          | .move 1 0 |
> | "open_wounds"  | "melee" | 78.75% | 3 4  | 6%    | 1       | 1234    | "CRH Bleed 3"          | .move 1 0 |
> | "open_wounds"  | "melee" | 92.5%  | 4 7  | 7%    | 1       | 1234    | "CRH Bleed 5"          | .move 1 0 |

` CRH_stabbing: Debuff - move resist * 100/120/140% * -10/20/30% * 3rds `

` Open Wounds: Bleed - 100/120/140% * 1/2/3 * 3rds `

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id            | .chance |
> | :------------- | :------ |
> | "CRH_stabbing" | 1       |
> | "open_wounds"  | 1       |

***Black Hunger***: Long fight(hp under 70%) make certain monsters to enter frenzy and binge on whatever they see.

---

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/clanrat_halberdier),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L33-L50),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L92-L113),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L6-L24)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-823553691


## Clan Rat Maceman

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/clanrat_maceman.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, MAN<br/>**INITIATIVE**: 1 per rds

> |            | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 12  | 7.50%  | 0    | 4   | 25%      | 10%        | 10%       | 10%        | 10%      |
> | veteran    | 17  | 16.25% | 0    | 5   | 45%      | 30%        | 30%       | 30%        | 30%      |
> | champion   | 25  | 30.00% | 0    | 6   | 65%      | 50%        | 50%       | 50%        | 50%      |

</details>

<details><summary>SKILL</summary>

> | .id             | .type   | .atk   | .dmg | .crit | .launch | .target | .effect            | .misc |
> | :-------------- | :------ | :----- | :--- | :---- | :------ | :------ | :----------------- | :---- |
> | "skull_shaking" | "melee" | 72.5%  | 3 7  | 6%    | 43      | 234     | "CRM Dot Suffle 1" |       |
> | "skull_shaking" | "melee" | 78.75% | 5 9  | 11%   | 43      | 234     | "CRM Dot Suffle 3" |       |
> | "skull_shaking" | "melee" | 92.5%  | 7 13 | 12%   | 43      | 234     | "CRM Dot Suffle 5" |       |
> | "smash_skull"   | "melee" | 82.5%  | 3 5  | 6%    | 321     | 123     | "CRM Stun 1"       |       |
> | "smash_skull"   | "melee" | 88.75% | 5 7  | 11%   | 321     | 123     | "CRM Stun 3"       |       |
> | "smash_skull"   | "melee" | 102.5% | 6 9 | 12%   | 321     | 123     | "CRM Stun 5"       |       |

`Skull Shaking: Dot Shuffle: 100/120/140% * 1rds`

`Smash Skull: Stun - 100/120/140% * 1rds`

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id             | .chance |
> | :-------------- | :------ |
> | "skull_shaking" | 1       |
> | "smash_skull"   | 1       |

***Eyes on the Weak***: This unit tends to aim the enemy who has lower stun & move resistanc.

> | difficult  | id            | random target | lower stun res. | lower mov res. |
> | :--------- | :------------ | :------------ | :-------------- | :------------- |
> | ALL        | skull shaking | 1             |                 | 4              |
> | ALL        | smash skull   | 1             | 4               |                |

***Black Hunger***: Long fight(hp under 70%) make certain monsters to enter frenzy and binge on whatever they see.
***Mercy***: Smash skull will not target an already stunned hero.

---

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/clanrat_maceman),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L52-L69),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L118-L139),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L26-L103)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-823553824

## Clan Rat Warrior

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/clanrat_warrior.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, MAN<br/>**INITIATIVE**: 1 per rds

> |            | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 18  | 0%     | 0.1  | 0   | 25%      | 10%        | 10%       | 10%        | 10%      |
> | veteran    | 27  | 8.75%  | 0.2  | 1   | 45%      | 30%        | 30%       | 30%        | 30%      |
> | champion   | 36  | 22.50% | 0.2  | 2   | 65%      | 50%        | 50%       | 50%        | 50%      |

</details>

<details><summary>SKILL</summary>

> | .id               | .type   | .atk   | .dmg | .crit | .launch | .target | .effect                                                                                                                     | .misc                    |
> | :---------------- | :------ | :----- | :--- | :---- | :------ | :------ | :-------------------------------------------------------------------------------------------------------------------------- | :----------------------- |
> | "slash_the_wound" | "melee" | 62.5%  | 2 4  | 2%    | 43      | 12      | "CRW Slash Bleed 1"                                                                                                         | .move 0 1                |
> | "slash_the_wound" | "melee" | 68.75% | 3 5  | 6%    | 43      | 12      | "CRW Slash Bleed 3"                                                                                                         | .move 0 1                |
> | "slash_the_wound" | "melee" | 82.5%  | 4 8  | 7%    | 43      | 12      | "CRW Slash Bleed 5"                                                                                                         | .move 0 1                |
> | "stab_the_wound"  | "melee" | 72.5%  | 4 6  | 6%    | 21      | 12      | "CRW Stab Bleed 1"                                                                                                          |                          |
> | "stab_the_wound"  | "melee" | 78.75% | 6 8  | 11%   | 21      | 12      | "CRW Stab Bleed 3"                                                                                                          |                          |
> | "stab_the_wound"  | "melee" | 92.5%  | 8 11 | 12%   | 21      | 12      | "CRW Stab Bleed 5"                                                                                                          |                          |
> | "verminous_guard" |         |        |      |       | 4321    | @1234   | "CRW Clear Guard Performer"<br/>"CRW Clear Guard Target"<br/>"CRW Guard"<br/>"CRW Guard Buff On Guard"<br/> "CRW Pull Perf" | .self_target_valid false |
> | "verminous_guard" |         |        |      |       | 4321    | @1234   | "CRW Clear Guard Performer"<br/>"CRW Clear Guard Target"<br/>"CRW Guard"<br/>"CRW Guard Buff On Guard"<br/> "CRW Pull Perf" | .self_target_valid false |
> | "verminous_guard" |         |        |      |       | 4321    | @1234   | "CRW Clear Guard Performer"<br/>"CRW Clear Guard Target"<br/>"CRW Guard"<br/>"CRW Guard Buff On Guard"<br/> "CRW Pull Perf" | .self_target_valid false |

`Stab the Wound: Bleed - 100/120/140% * 1/2/3 * 3rds`

`Slash the Wound: Bleed - 100/120/140% * 1/2/3 * 3rds`

`Verminous Guard: Buff - prot +25% * 2rds, Pull - 300% * 2 * performer`

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id               | .chance | .cond                          |
> | :---------------- | :------ | :----------------------------- |
> | "stab_the_wound"  | 1       |                                |
> | "slash_the_wound" | 1       |                                |
> | "verminous_guard" | 3       | exists non guard/guarded pairs |

***First Aid***: The most damaged enemy will get +10 target chances of guard.

***Black Hunger***: Long fight(hp under 70%) make certain monsters to enter frenzy and binge on whatever they see.

---

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/clanrat_warrior),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L71-L90),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L144-L170),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L104-L143)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-823553926

## Deathmaster

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/deathmaster_combat.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, HUSK, ELDRITCH
>**SPAWN**: -50% DMG RECEIVED

**PHASE 1**
> |         | hp  | def | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :------ | :-- | :-- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | darkest | 135 | 63% | 0%   | -13 | 500%     | 70%        | 70%       | 70%        | 70%      |

>**SPAWN**: Restoration 5, until the phase changes

**PHASE 2**
> |         | hp  | def | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :------ | :-- | :-- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | darkest | 135 | 63% | 0%   | 5   | 500%     | 70%        | 70%       | 70%        | 70%      |

**PAHSE 3**
> |         | hp  | def | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :------ | :-- | :-- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | darkest | 135 | 23% | 0%   | 13  | 70%      | 70%        | 70%       | 70%        | 70%      |


</details>

<details><summary>SKILL</summary>

**PHASE 1**
> | .id                     | .type    | .atk    | .dmg | .crit | .launch | .target | .effect                                | .misc                                                            |
> | :---------------------- | :------- | :------ | :--- | :---- | :------ | :------ | :--------------------------------------| :--------------------------------------------------------------- |
> | "DM_reinforcement"      |          |         |      |       | 4321    |         | "DM Summon Reinforcements"             |                                                                  |
> | "DM_reveal"             |          |         |      |       | 4321    |         | "To DM E"                              |                                                                  |
> | "DM_execute"            | "melee"  | INF     | 5    | 13%   | 4321    | 1234    | "DM WB Bleed"<br/>"DM WB Blight"       | .ignore_protection true .ignore_stealth true .ignore_guard true  |

`DM_reinforcement: Summons 2 Stormvermins, Limit: 1 for Warrior, 2 for Halberdier`

`DM_execute: 150% * 7 * 1 rd Blight and Bleed`

**PHASE 2**

> | .id                 | .type    | .atk    | .dmg | .crit | .launch | .target | .effect                                                                                 | .misc                                                            |
> | :------------------ | :------- | :------ | :--- | :---- | :------ | :------ | :-------------------------------------------------------------------------------------- | :--------------------------------------------------------------- |
> | "DM_conceal"        |          |         |      |       | 4321    |         | "dm_heal_over_time"                                                                     |                                                                  |
> | "DM_running_death"  | "melee"  | 117.5%  | 2    | 13%   | 4321    | ~1234   | "DM RD Shuffle Party"                                                                   | .ignore_protection true .ignore_stealth true                     |
> | "DM_weeping_blade"  | "melee"  | INF     | 5    | 6.5%   | 4321    | 1234    | "DM WB Bleed"<br/>"DM WB Blight"                                                        | .ignore_protection true .ignore_stealth true .ignore_guard true  |
> | "DM_deathsigil"     | "ranged" | INF     |      | 0%    | 4321    | 1234    | "DM DS Mark"<br/>"DM DS Stress"<br/>"DM DS Summon Stormvermin"  | .ignore_stealth true .ignore_guard true                          |
> | "DM_execute"        | "melee"  | INF     | 5    | 6.5%   | 4321    | 1234    | "DM WB Bleed"<br/>"DM WB Blight"                                                        | .ignore_protection true .ignore_stealth true .ignore_guard true  |
> | "DM_anotherplan"    |          |         |      |       | 4321    |         | "To DM G"                                                                               |                                                                  |

`DM_running_death: 100% chance to shuffle party`

`DM_deathsigil: Summons 1 Stormvermin, Limit: 1 for Warrior, 1 for Halberdier, Stress +10

`DM_execute, DM_weeping_blade: 150% * 7 * 1 rd Blight and Bleed`

**PHASE 3**

> | .id                       | .type    | .atk   | .dmg  | .crit | .launch | .target | .effect               | .misc                                        |
> | :------------------------ | :------- | :----- | :---- | :---- | :------ | :------ | :-------------------- | :------------------------------------------- |
> | "DM_scurryaway"           |          |        |       |       | 4321    |         | "DM SA Buff Def Perf" |                                              |
> | "DM_running_death"        | "melee"  | 117.5% | 13    | 13%   | 4321    | ~1234   | "DM RD Shuffle Party" | .ignore_protection true .ignore_stealth true |
> | "DM_runaway"              |          |        |       |       | 4321    |         | "kill_self_queued"    |                                              |

`DM_scurryaway: `dodge +100 until combat end`

`DM_running_death: 100% chance to shuffle party`

</details>

<details><summary>AI & ATTRIBUTES</summary>

***Death from Above***: Most of Deathmaster's attacks ignore stealth, guard, and PROT.

***Executioner***: Deathmaster will go for those who are on the verge of death, dealing the killing blow.

**Phase 1**

> | .id                  | .chance |
> | :------------------- | :------ |
> | "DM_reinforcement"   | 1       |
> | "DM_execute"         | 65535   |
> | "DM_reveal"          | INF     |

***Attack from Shadows***: Deathmaster will only become targetable if torch level is below or 25. DM_conceal and DM_reveal has a shared cooldown of 2 initiatives.

***Lamb to the Slaughter***: If one or more heroes are at death's door, Deathmaster will go for the kill instead of summoning Stormvermins from the portal.

**Phase 2**

> | .id                | .chance  |
> | :----------------- | :------  |
> | "DM_execute"       | INF      |
> | "DM_conceal"       | 67108863 |
> | "DM_running_death" | 1        |
> | "DM_weeping_blade" | 1        |
> | "DM_deathsigil"    | 1        |

***Lamb to the Slaughter***: If one or more heroes are at death's door, Deathmaster will go for the kill instead of using any other skills.

***Shadow Fade***: If the torch is too bright (26 or above), Deathmaster will return back to the shadows. DM_conceal and DM_reveal has a shared cooldown of 2 initiatives.

***Spot the weak link***: If one or more heroes are guarded, Deathmaster will try to break the guard by marking low HP heroes with his own sigil. 

DM_running_death, DM_weeping_blade, and DM_deathsigil cannot be used more than once in a round, and the order in which skills are used will vary from round to round.

***Dishonour before Death***: If his HP drops below 33%, Deathmaster will try to save his life and run away. His dodge, and stun resist will be greatly decreased.

**Phase 3**

> | .id                  | .chance |
> | :------------------- | :------ |
> | "DM_scurryaway"      | 1677215 |
> | "DM_runningdeath"    | 1       |
> | "DM_runaway"         | INF     |

***One Last Bite***: Deathmaster will increase his dodge as his first action in Phase 3. DM_running_death as second, and DM_runaway as third.

> He will use DM_runaway if three or more rounds have passed after using DM_anotherplan.

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/deathmaster),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L149-L186),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L237-L272),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L139-L234)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-945326902

---

## Doomwheel

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/doomwheel.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, UNHOLY, *WARP ENGINEERED*<br/>**INITIATIVE**: 1/2/3 on relax/standard/overheat per rds<br/>**SIZE**: 3

**standard**
> |            | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 95  | 0%     | 20%  | 4   | 70%      | 40%        | 200%      | 100%       | 90%      |
> | veteran    | 143 | 8.75%  | 20%  | 5   | 90%      | 60%        | 220%      | 120%       | 110%     |
> | champion   | 195 | 22.50% | 30%  | 6   | 110%     | 80%        | 240%      | 140%       | 130%     |

**overheat**
> |            | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 95  | 0%     | 20%  | 4   | 40%      | 40%        | 200%      | 20%        | 70%      |
> | veteran    | 143 | 8.75%  | 20%  | 5   | 60%      | 60%        | 220%      | 40%        | 90%      |
> | champion   | 195 | 22.50% | 30%  | 6   | 80%      | 80%        | 240%      | 60%        | 110%     |

**relax**
> |            | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 95  | 0%     | 20%  | 4   | 100%     | 40%        | 200%      | 100%       | 50%      |
> | veteran    | 143 | 8.75%  | 20%  | 5   | 120%     | 60%        | 220%      | 120%       | 70%      |
> | champion   | 195 | 22.50% | 30%  | 6   | 140%     | 80%        | 240%      | 140%       | 90%      |

</details>

<details><summary>SKILL</summary>

**standard**

> | .id                        | .type    | .atk    | .dmg  | .crit | .launch | .target | .effect                                                                              | .misc                  |
> | :------------------------- | :------- | :------ | :---- | :---- | :------ | :------ | :----------------------------------------------------------------------------------- | :--------------------- |
> | "always_more_beside"       | "ranged" | 102.5%  | 1 1   |       | 21      | 1234    | "DW Debuff Stress Recv By Light"<br/>"DW AMB DotStress 1"<br/>"DW Summon Torchrat 1" |                        |
> | "always_more_beside"       | "ranged" | 108.75% | 1 1   |       | 21      | 1234    | "DW Debuff Stress Recv By Light"<br/>"DW AMB DotStress 3"<br/>"DW Summon Torchrat 3" |                        |
> | "always_more_beside"       | "ranged" | 122.5%  | 1 1   |       | 21      | 1234    | "DW Debuff Stress Recv By Light"<br/>"DW AMB DotStress 5"<br/>"DW Summon Torchrat 5" |                        |
> | "man_thing_flayer"         | "melee"  | 102.5%  | 1 1   | 2%    | 21      | ~12     | "DW Debuff Stress Recv By Light"<br/>"DW MTF DotStress 1"<br/>"DW MTF Bleed 1"       | .move 0 1              |
> | "man_thing_flayer"         | "melee"  | 108.75% | 2 3   | 6%    | 21      | ~12     | "DW Debuff Stress Recv By Light"<br/>"DW MTF DotStress 3"<br/>"DW MTF Bleed 3"       | .move 0 1              |
> | "man_thing_flayer"         | "melee"  | 122.5%  | 3 5   | 7%    | 21      | ~12     | "DW Debuff Stress Recv By Light"<br/>"DW MTF DotStress 5"<br/>"DW MTF Bleed 5"       | .move 0 1              |
> | "rolling_doom"             | "melee"  | 122.5%  | 6 11  | N/A   | 1       | ~1234   | "DW Debuff Atk By Light"<br/>"DW Shuffle Party"                                      |                        |
> | "rolling_doom"             | "melee"  | 128.75% | 8 15  | N/A   | 1       | ~1234   | "DW Debuff Atk By Light"<br/>"DW Shuffle Party"                                      |                        |
> | "rolling_doom"             | "melee"  | 142.5%  | 12 24 | N/A   | 1       | ~1234   | "DW Debuff Atk By Light"<br/>"DW Shuffle Party"                                      |                        |
> | "thoughtless_rolling_doom" | "melee"  | 122.5%  | 6 11  | N/A   | 4       | 1       | "DW Debuff Atk By Light"<br/>"DW TRD Kill Man PerfGrp"                               | .move 0 1              |
> | "thoughtless_rolling_doom" | "melee"  | 128.75% | 8 15  | N/A   | 4       | 1       | "DW Debuff Atk By Light"<br/>"DW TRD Kill Man PerfGrp"                               | .move 0 1              |
> | "thoughtless_rolling_doom" | "melee"  | 142.5%  | 12 24 | N/A   | 4       | 1       | "DW Debuff Atk By Light"<br/>"DW TRD Kill Man PerfGrp"                               | .move 0 1              |
> | "zzzzzap"                  | "ranged" | 92.5%   | 3 7   | 2%    | 21      | 1234    | "DW Zap Blight 1"                                                                    |                        |
> | "zzzzzap"                  | "ranged" | 98.75%  | 4 9   | 6%    | 21      | 1234    | "DW Zap Blight 3"                                                                    |                        |
> | "zzzzzap"                  | "ranged" | 112.5%  | 7 13  | 7%    | 21      | 1234    | "DW Zap Blight 5"                                                                    |                        |
> | "dw_overheat"              |          |         |       |       | 21      |         | "DW OVH Torch Inc"                                                                   |                        |
> | "dw_overheat"              |          |         |       |       | 21      |         | "DW OVH Torch Inc"                                                                   |                        |
> | "dw_overheat"              |          |         |       |       | 21      |         | "DW OVH Torch Inc"                                                                   |                        |


`Always More Beside: Dot Stress - 3/4/5  * 5rds, Summon - doomwheel_torchrat_A/B/C * rank 4`

`Man Thing Flayer: Dot Stress - 3/4/5 * 5rds, Bleed - 3/4/5 * 100/120/140% * 3rds`

`Rolling Doom: Shuffle Party`

`Thoughtless Rolling Doom: Kill - type man`

`Zzzzap: Blight - 100%/120%/140% * 3/4/5/ * 3rds, Disease - warp_stone_addiction_exposed * 20%`

`Overheat: Torch Increase - 50`

**overheat**

> | .id                        | .type    | .atk    | .dmg  | .crit | .launch | .target | .effect                                                                              | .misc                  |
> | :------------------------- | :------- | :------ | :---- | :---- | :------ | :------ | :----------------------------------------------------------------------------------- | :--------------------- |
> | "always_more_beside"       | "ranged" | 102.5%  | 1 1   |       | 21      | 1234    | "DW Debuff Stress Recv By Light"<br/>"DW AMB DotStress 1"<br/>"DW Summon Torchrat 1" |                        |
> | "always_more_beside"       | "ranged" | 108.75% | 1 1   |       | 21      | 1234    | "DW Debuff Stress Recv By Light"<br/>"DW AMB DotStress 3"<br/>"DW Summon Torchrat 3" |                        |
> | "always_more_beside"       | "ranged" | 122.5%  | 1 1   |       | 21      | 1234    | "DW Debuff Stress Recv By Light"<br/>"DW AMB DotStress 5"<br/>"DW Summon Torchrat 5" |                        |
> | "rolling_doom"             | "melee"  | 122.5%  | 6 11  | N/A   | 1       | ~1234   | "DW Debuff Atk By Light"<br/>"DW Shuffle Party"<br/>"DW OVH RD Damage Perf 1"        |                        |
> | "rolling_doom"             | "melee"  | 128.75% | 8 15  | N/A   | 1       | ~1234   | "DW Debuff Atk By Light"<br/>"DW Shuffle Party"<br/>"DW OVH RD Damage Perf 3"        |                        |
> | "rolling_doom"             | "melee"  | 142.5%  | 12 24 | N/A   | 1       | ~1234   | "DW Debuff Atk By Light"<br/>"DW Shuffle Party"<br/>"DW OVH RD Damage Perf 5"        |                        |
> | "thoughtless_rolling_doom" | "melee"  | 122.5%  | 6 11  | N/A   | 4       | 1       | "DW Debuff Atk By Light"<br/>"DW OVH RD Damage Perf 1"<br/>"DW TRD Kill Man PerfGrp" | .move 0 1              |
> | "thoughtless_rolling_doom" | "melee"  | 128.75% | 8 15  | N/A   | 4       | 1       | "DW Debuff Atk By Light"<br/>"DW OVH RD Damage Perf 3"<br/>"DW TRD Kill Man PerfGrp" | .move 0 1              |
> | "thoughtless_rolling_doom" | "melee"  | 142.5%  | 12 24 | N/A   | 4       | 1       | "DW Debuff Atk By Light"<br/>"DW OVH RD Damage Perf 5"<br/>"DW TRD Kill Man PerfGrp" | .move 0 1              |
> | "zzzap_zzzap"              | "ranged" | 82.5%   | 5 9   | 6%    | 21      | 1234    | "DW Zap_Zap Blight 1"<br/>"DW Zap_Zap Damage Perf 1"                                 |                        |
> | "zzzap_zzzap"              | "ranged" | 88.75%  | 6 12  | 11%   | 21      | 1234    | "DW Zap_Zap Blight 3"<br/>"DW Zap_Zap Damage Perf 3"                                 |                        |
> | "zzzap_zzzap"              | "ranged" | 102.5%  | 9 19  | 12%   | 21      | 1234    | "DW Zap_Zap Blight 5"<br/>"DW Zap_Zap Damage Perf 5"                                 |                        |
> | "dw_relax"                 |          |         |       |       | 21      |         | "DW Heal 1"                                                                          |                        |
> | "dw_relax"                 |          |         |       |       | 21      |         | "DW Heal 3"                                                                          |                        |
> | "dw_relax"                 |          |         |       |       | 21      |         | "DW Heal 5"                                                                          |                        |

`Always More Beside: Dot Stress - 3/4/5  * 5rds, Summon - doomwheel_torchrat_A/B/C * rank 4`

`Rolling Doom: Shuffle Party, Health Damage - 10/14/18 * performer`

`Thoughtless Rolling Doom: Health Damage - 10/14/18 * performer, Kill - type man`

`Zzzap Zzzap: Blight - 100%/120%/140% * 3/4/5 * 3rds, Damage - performer * 5/7/9, Disease - warp_stone_addiction_exposed * 20%`

`Relax: Heal - performer * 10/15/20`

**relax**

> | .id                  | .type   | .atk    | .dmg | .crit | .launch | .target | .effect                                                                              | .misc                            |
> | :------------------- | :------ | :------ | :--- | :---- | :------ | :------ | :----------------------------------------------------------------------------------- | :------------------------------- |
> | "always_more_beside" | "melee" | 102.5%  | 1 1  |       | 21      | 1234    | "DW Debuff Stress Recv By Light"<br/>"DW AMB DotStress 1"<br/>"DW Summon Torchrat 1" | .move 0 1, is_continue_turn true |
> | "always_more_beside" | "melee" | 108.75% | 1 1  |       | 21      | 1234    | "DW Debuff Stress Recv By Light"<br/>"DW AMB DotStress 3"<br/>"DW Summon Torchrat 3" | .move 0 1, is_continue_turn true |
> | "always_more_beside" | "melee" | 122.5%  | 1 1  |       | 21      | 1234    | "DW Debuff Stress Recv By Light"<br/>"DW AMB DotStress 5"<br/>"DW Summon Torchrat 5" | .move 0 1, is_continue_turn true |
> | "man_thing_flayer"   | "melee" | 102.5%  | 1 1  | 2%    | 21      | ~12     | "DW Debuff Stress Recv By Light"<br/>"DW MTF DotStress 1"<br/>"DW MTF Bleed 1"       | .move 0 1                        |
> | "man_thing_flayer"   | "melee" | 108.75% | 2 3  | 6%    | 21      | ~12     | "DW Debuff Stress Recv By Light"<br/>"DW MTF DotStress 3"<br/>"DW MTF Bleed 3"       | .move 0 1                        |
> | "man_thing_flayer"   | "melee" | 122.5%  | 3 5  | 7%    | 21      | ~12     | "DW Debuff Stress Recv By Light"<br/>"DW MTF DotStress 5"<br/>"DW MTF Bleed 5"       | .move 0 1                        |
> | "dw_preheat"         |         |         |      |       | 21      |         |                                                                                      |                                  |
> | "dw_preheat"         |         |         |      |       | 21      |         |                                                                                      |                                  |
> | "dw_preheat"         |         |         |      |       | 21      |         |                                                                                      |                                  |

`Always More Beside: Dot Stress - 3/4/5  * 5rds, Summon - doomwheel_torchrat_A/B/C * rank 4`

`Man Thing Flayer: Dot Stress - 3/4/5 * 5rds, Bleed - 3/4/5 * 100/120/140% * 3rds`

</details>

<details><summary>AI & ATTRIBUTES</summary>

***Opportunist***: *This unit waits for the enemies get weaken, always. If the situation not goes so well, he turns it's direction, quick-quickly.*
 
> |                     | buff/debuff        |
> | :------------------ | :----------------- |
> | Virtued > Afflicted | crit -3%, dmg -15% |
> | Virtued = Afflicted | -                  |
> | Virtued < Afflicted | crit +3%, dmg +15% |

> *If there exists rat carcass(trinket), doomwheel get debuff(crit -3%, dmg -15%).*

***Night Blindness***: *He see nothing while darkness falls*; Debuff Attack By Light

> | Light Meter | Attack rating |
> | :---------- | :------------ |
> | 76+         | 0%            |
> | 51-75       | -30%          |
> | 26-50       | -60%          |
> | 1-25        | -90%          |
> | 0           | -130%          |

***Sound Behind Fog***: *The darker, the louder*; Buff/Debuff Stress Dot Received Percent

> | Light Meter | Stress Dot Received Percent |
> | :---------- | :-------------------------- |
> | 76+         | -50%                        |
> | 51-75       | -                           |
> | 26-50       | 50%                         |
> | 1-25        | 100%                        |
> | 0           | 150%                        |

***Not Always More Beside***: To summon torch rat, it takes 3 turns, except relaxed. *It is clear that torch rat lives matters.*

---

**standard**

> | .id                        | .chance |
> | :------------------------- | :------ |
> | "always_more_beside"       | INF     |
> | "man_thing_flayer"         | 1       |
> | "rolling_doom"             | 1       |
> | "thoughtless_rolling_doom" | 1       |
> | "zzzzzap"                  | 1       |

> ***Underheat***: There exists cooldown(1) when standard form, except alway more beside.

**overheat**

> | .id                        | .chance |
> | :------------------------- | :------ |
> | "always_more_beside"       | INF     |
> | "rolling_doom"             | 3       |
> | "thoughtless_rolling_doom" | 3       |
> | "zzzap_zzzap"              | 1       |

**relax**

> | .id                  | .chance |
> | :------------------- | :------ |
> | "always_more_beside" | INF     |
> | "man_thing_flayer"   | 1       |

---

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/doomwheel),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L113-L478),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L191-L277),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L179-L481)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-827087619

### Doomwheel Torchrat

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/doomwheel_torchrat.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, MAN<br/>**INITIATIVE**: 1 per rds

> |            | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 8   | 0%     | 0%   | 4   | 50%      | 50%        | 50%       | 50%        | 50%      |
> | veteran    | 12  | 8.75%  | 0%   | 5   | 70%      | 70%        | 70%       | 70%        | 70%      |
> | champion   | 16  | 22.5%  | 0%   | 6   | 90%      | 90%        | 90%       | 90%        | 90%      |

</details>

<details><summary>SKILL</summary>

> | .id             | .type | .atk | .dmg | .crit | .launch | .target | .effect         | .misc |
> | :-------------- | :---- | :--- | :--- | :---- | :------ | :------ | :-------------- | :---- |
> | "dwt_lights_on" |       | 100% |      |       | 4321    |         | "DWT Torch Inc" |       |

`Torch Inc: +25`

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id             | .chance |
> | :-------------- | :------ |
> | "dwt_lights_on" | 1       |

---

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/doomwheel_torchrat),
[Audio](),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L282),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L482-L492)

**Comments & Change Log**: 

## Globadier

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/globadier.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, *WARP ENGINEERED*<br/>**INITIATIVE**: 1 per rds

> |            | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 15  | 5%     | 0%   | 1   | 25%      | 100%       | 20%       | 30%        | 25%      |
> | veteran    | 22  | 13.75% | 0%   | 2   | 45%      | 120%       | 40%       | 50%        | 45%      |
> | champion   | 31  | 27.50% | 0%   | 3   | 65%      | 140%       | 60%       | 70%        | 65%      |

</details>

<details><summary>SKILL</summary>

> | .id                  | .type    | .atk   | .dmg | .crit | .launch | .target | .effect                                                                                                              | .misc |
> | :------------------- | :------- | :----- | :--- | :---- | :------ | :------ | :------------------------------------------------------------------------------------------------------------------- | :---- |
> | "globes_to_behind"   | "ranged" | 92.5%  | 1 1  | 2%    | 43      | ~34     | "GD GtB Blight 1"<br/>"GD GtB Buff DmgVsMarked"<br/>"GD GtB WSA Infection"<br/>"GD GtB Stress 1"<br/>"GD GtB Pull 1" |       |
> | "globes_to_behind"   | "ranged" | 98.75% | 3 3  | 6%    | 43      | ~34     | "GD GtB Blight 3"<br/>"GD GtB Buff DmgVsMarked"<br/>"GD GtB WSA Infection"<br/>"GD GtB Stress 3"<br/>"GD GtB Pull 3" |       |
> | "globes_to_behind"   | "ranged" | 112.5% | 5 5  | 7%    | 43      | ~34     | "GD GtB Blight 5"<br/>"GD GtB Buff DmgVsMarked"<br/>"GD GtB WSA Infection"<br/>"GD GtB Stress 5"<br/>"GD GtB Pull 5" |       |
> | "globes_to_front"    | "ranged" | 92.5%  | 1 1  | 2%    | 21      | ~12     | "GD GtF Blight 1"<br/>"GD GtF Buff DmgVsMarked"<br/>"GD GtF WSA Infection"<br/>"GD GtF Stress 1"                     |       |
> | "globes_to_front"    | "ranged" | 98.75% | 3 3  | 6%    | 21      | ~12     | "GD GtF Blight 3"<br/>"GD GtF Buff DmgVsMarked"<br/>"GD GtF WSA Infection"<br/>"GD GtF Stress 3"                     |       |
> | "globes_to_front"    | "ranged" | 112.5% | 5 5  | 7%    | 21      | ~12     | "GD GtF Blight 5"<br/>"GD GtF Buff DmgVsMarked"<br/>"GD GtF WSA Infection"<br/>"GD GtF Stress 5"                     |       |
> | "spread_rot_n_decay" | "ranged" | 92.5%  | 1 1  | 0%    | 4321    | ~1234   | "GD RnD Blight 1"<br/>"GD RnD Blight PerfGrp 1"<br/>"GD RnD WSA Infection"                                           |       |
> | "spread_rot_n_decay" | "ranged" | 98.75% | 3 3  | 0%    | 4321    | ~1234   | "GD RnD Blight 3"<br/>"GD RnD Blight PerfGrp 3"<br/>"GD RnD WSA Infection"                                           |       |
> | "spread_rot_n_decay" | "ranged" | 112.5% | 5 5  | 0%    | 4321    | ~1234   | "GD RnD Blight 5"<br/>"GD RnD Blight PerfGrp 5"<br/>"GD RnD WSA Infection"                                           |       |

` Globes to Behind: Blight - 100/120/140% * 2/3/4 * 3rds, Buff - dmg +50% * vs Mark, Stress - 2/4/5, Disease - 20% * warp_stone_addiction_exposed, Pull - 80/100/120% * 2`

` Globes to Front: Blight - 100/120/140% * 2/3/4 * 3rds, Buff - dmg +50% * vs Mark, Stress - 2/4/5, Disease - 20% * warp_stone_addiction_exposed`

` Spread Rot N Decay: Blight - 100/120/140% * 2/3/4 * 3rds, Blight performer group - 150%/170%/190% * 4/5/6 * 3rds, Disease - 20%  * warp_stone_addiction_exposed`

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id                  | .chance | cond         |
> | :------------------- | :------ | :----------- |
> | "globes_to_front"    | 1       | hp above 35% |
> | "globes_to_behind"   | 1       | hp above 35% |
> | "spread_rot_n_decay" | 1       | hp below 35% |

***MUTUAL ASSURED DESTRUCTION(MAD)***: When hp goes under 35%, this unit only uses 'spread rot and decay' which poison all things. *If you say why not bomb tomorrow, I say, why not today? If you say today at five o'clock, I say why not one o'clock?*

---

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/globadier),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L480-L493),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L287-L318),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L494-L506)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-823554950

## Grey Seer

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/grey_seer.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, UNHOLY<br/>**INITIATIVE**: 1 per rds

**PHASE 1**
> |         | hp  | def | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :------ | :-- | :-- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | darkest | 215 | 35% | 30%  | 10  | 140%     | 110%       | 90%       | 120%       | 70%      |

**PHASE 2**
> |         | hp  | def | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :------ | :-- | :-- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | darkest | 215 | 35% | 30%  | 10  | 140%     | 110%       | 90%       | 120%       | 70%      |

**PAHSE 3**
> |         | hp  | def | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :------ | :-- | :-- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | darkest | 215 | 35% | 30%  | 10  | 140%     | 110%       | 90%       | 120%       | 70%      |


</details>

<details><summary>SKILL</summary>

**PHASE 1**
> | .id                     | .type    | .atk    | .dmg | .crit | .launch | .target | .effect                                                                                                                                                                 | .misc                                        |
> | :---------------------- | :------- | :------ | :--- | :---- | :------ | :------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------- |
> | "bless_of_regeneration" |          |         |      |       | 4321    |         | "GS PH1 BoR Cure Perf"                                                                                                                                                  | .heal 15 15                                  |
> | "spell_of_steal"        | "ranged" | INF     |      | N/A   | 4321    | ~1234   | "GS Steal Buff"                                                                                                                                                         | .ignore_stealth true                         |
> | "the_one_is_waiting"    | "ranged" | 228.75% |      | N/A   | 4321    | 1234    | "GS Ritual Damage"<br/>"GS Ritual Stress"<br/>"GS First Ritual Summon CG"<br/>"GS First Ritual Summon CGC"<br/>"To Grey Seer E"<br/>"GS First Ritual Buff DmgRecv Perf" | .ignore_protection true .ignore_stealth true |
> | "wither"                | "ranged" | 122.5%  |      | 5%    | 4321    | 1234    | "GS Wither Debuff StressDmgRecv"<br/>"GS PH1 Wither Stress"                                                                                                             |                                              |

`Bless of Regeneration: Cure * performer`

`Spell of Steal: Steal buff - type curio * on miss: true `

`The one is waiting: Health damage - 100 pts * type poison, Stress - 500 pts, Summon - Council Guard * rank 1 & 2, Summon - Council Guard Captain * in rank 3, Buff - damage received percent -10% * combat end * type item`

`Wither: Debuff - 140% * stress damage received percent 10% * combat end, Stress - 15`

**PHASE 2**

> | .id              | .type    | .atk    | .dmg | .crit | .launch | .target | .effect                                                                                                                                                                                             | .misc                |
> | :--------------- | :------- | :------ | :--- | :---- | :------ | :------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------- |
> | "face_the_one"   | "ranged" | 228.75% |      | N/A   | 4321    | 1234    | "GS Ritual Damage"<br/>"GS Ritual Stress"<br/>"GS Second Ritual Kill PerfGrpOther"<br/>"GS Second Ritual Clear Corpses PerfGrp"<br/>"To Grey Seer F"<br/>"GS Second Ritual DmgRecv Buff Steal Perf" |                      |
> | "skitter_leap"   |          |         |      |       | 4321    |         | "GS SKL Stealth PerfGrp"<br/>"GS SKL Buff PerfGrp"                                                                                                                                                  |                      |
> | "warp_lightning" | "ranged" | 122.5%  | 8 16 | 15%   | 4321    | 1234    | "GS WPL Destealth"<br/>"GS WPL Stun"                                                                                                                                                                | .ignore_stealth true |
> | "wither"         | "ranged" | 122.5%  | 8 8  | 5%    | 4321    | 1234    | "GS Wither Debuff StressDmgRecv"<br/>"GS PH2 Wither Stress"                                                                                                                                         | .ignore_stealth true |

`Face the one: Health damage - 100 pts * type poison, Stress - 500 pts, Kill - performer group other, Kill - type corpse, Steal Buff - performer * type item`

`Skitter Leap: Stealth - performer group * 1 rds, Buff - spd +5 * def +20% * 3 rds`

`Warp Lightning: Unstealth, Stun - 150% * 1 rds`

`Wither: Debuff - 140% * stress damage received percent 10% * combat end, Stress - 7`

**PHASE 3**

> | .id                       | .type    | .atk   | .dmg  | .crit | .launch | .target | .effect                                  | .misc                                     |
> | :------------------------ | :------- | :----- | :---- | :---- | :------ | :------ | :--------------------------------------- | :---------------------------------------- |
> | "bless_of_regeneration"   |          |        |       |       | 4321    | @1234   | "GS PH3 BoR Cure"<br/> "GS PH3 BoR Buff" | .heal 15 15<br/> .self_target_valid false |
> | "the_horned_rat_want_you" | "ranged" | INF    |       | N/A   | 4321    | 12      | "GS HRB Control"                         | .ignore_stealth true                      |
> | "warp_lightning"          | "ranged" | 122.5% | 8 16  | 15%   | 4321    | 1234    | "GS WPL Destealth"<br/> "GS WPL Stun"    | .ignore_stealth true                      |
> | "wither"                  | "ranged" | 122.5% | 15 15 | 5%    | 4321    | 1234    | "GS Wither Debuff Dmg"                   | .ignore_stealth true                      |

`Bless of Regeneration: Cure - on miss true, Buff - atk 10% * crit 3% * combat end`

`The Horned Rat Want You You: Control - inf rds(unless get critical hit, or dead) * on miss true`

`Warp Lightning: Unstealth, Stun - 150% * 1 rds`

`Wither: Debuff - 140% * damage -500% * 1 rds`

</details>

<details><summary>AI & ATTRIBUTES</summary>

***Warpfire Projectors***: *No one is skilled with warp stone like grey seer*. Wither and Warp lightning ignore stealth. Futhermore warp lightning unstealth target.

***Envoy of the Great Horned Rat***: *As envoy of the great horned rat, he carries out the great will. As he known...* When skavenblights unit get useless(when rat ogre bone breaker is dead & council guards are dead or remain just one unit while over 5 rounds), he takes power of the great one or *someone who mimic himslef as the great one*(100 damgage unguardable with 500 stress to target).

> `the one is waiting & face the one: If all heroes are afflicted - the most stressed, else - the least stressed`

**Phase 1**

> | .id                  | .chance |
> | :------------------- | :------ |
> | "wither"             | 1       |

***Warp-amulet***: This unit get heal 15 point for each end stage of rounds.

> `bless of regeneration: target - performer`

***Protection of the Horned Rat***: This unit has unbreakable protection(damage reduction 75% by heroes) by the Horned rat or *something weird*.

***Magic Reaver***: As magician, this unit steals magic on heroes at first stage of 4th round.

> `spell of steal: steal all of curio buffs which heroes have`

***Warpstone tokens***: *He takes too much warpstones.* Wither target the least stressed.

**Phase 2**

> | .id              | .chance |
> | :--------------- | :------ |
> | "skitter_leap"   | 8       |
> | "warp_lightning" | 1       |
> | "wither"         | 1       |

***Mystic Sheild***: With council guards, this unit get armor(damage reduction 10% by heroes) to finish ritual till they get useless.

***Warpstone tokens***: *He takes too much warpstones.* Wither target the least stressed.

***Warpstone Addiction Side Effects***: Warp Lightning and Skitter Leap has cooldown 2, 1 rounds resp. Also, Warp Lightning cannot target the stunned one.

**Phase 3**

> | .id                     | .chance |
> | :---------------------- | :------ |
> | "bless_of_regeneration" | 5       |
> | "warp_lightning"        | 1       |
> | "wither"                | 2       |

***MAGIC: MADNESS***: At 1st round in 3rd Phase, he allure one hero if there are more than 4 heroes. If he is alone and there are 4 heroes on other side, he case another discords. However this magic take a lot of essense of warp stone, so it targets just heroes in 1st and 2nd rank and who has lower debuff resistance.

> `If all heroes afflicted: the one who has least debuff resistance +10, else one +1 target chance. Else if, the one who has least debuff resistance +7, the least stressed +2, random +1`

***Warp-amulet***: To keep discord around heroes, he uses his warp-amulet for allured one not for himself.

***Yet Addicted***: Warp Lightning cannot target the stunned one.

---

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/grey_seer),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L495-L519),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L323-L358),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L508-L639)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-823555052

### Rat Ogre Bonebreaker

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/rat_ogre_bonebreaker.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, ELDRITCH<br/>**INITIATIVE**: 1 per rds<br/>**SIZE**: 2

> |         | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :------ | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | darkest | 177 | 32.50% | 0%   | 12  | 130%     | 165%       | 65%       | 70%        | 145%     |

</details>

<details><summary>SKILL</summary>

> | .id               | .type    | .atk   | .dmg  | .crit | .launch | .target | .effect                                                                                                                                          | .misc                              |
> | :---------------- | :------- | :----- | :---- | :---- | :------ | :------ | :----------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------- |
> | "agony_of_death"  |          | INF    |       | N/A   | 321     | ~1234   | "ROB AoD Steal bsrc_t VP"<br/>"ROB AoD Kill Perf"                                                                                                | .ignore_stealth true               |
> | "beasts_roar"     | "ranged" | 162.5% |       |       | 321     | ~1234   | "ROB BRO Debuff Damage"<br/>"ROB BRO Debuff StressRecv"<br/>"ROB BRO Stress Dot"<br/>"ROB BRO Buff Speed Perf"<br/>"ROB BRO Debuff StunRes Perf" | .ignore_stealth true               |
> | "beasts_rush"     | "melee"  | 102.5% | 6 14  | 12%   | 321     | ~1234   | "ROB BRU Debuff Speed"<br/>"ROB BRU Shuffle Party"                                                                                               | .move 0 2<br/>.ignore_stealth true |
> | "bone_break"      | "melee"  | 112.5% | 11 20 | 17%   | 321     | 123     | "ROB BNB Stun"<br/>"ROB BNB Bleed"<br/>"ROB BNB Blight"                                                                                          |                                    |
> | "crushing_blow"   | "melee"  | 117.5% | 22 26 | 17%   | 321     | 1       | "ROB CRB Push"<br/>"ROB CRB Bleed"<br/>"ROB CRB Blight"                                                                                          |                                    |
> | "roar_in_madness" |          | INF    |       | 100%  | 321     | ~1234   | "ROB RiM Debuff Dmg vsGS"                                                                                                                        | .ignore_stealth true               |

`Agony of Death: Steal Buff - bsrc vampire * on miss true, Kill - performer`

`Beast's Roar: Debuff - 140% * dmg -10% * 3rds, Debuff - 140% * stress received percent +20% *, Dot Stress - 75% * 3 * 3rds, Debuff - performer * stun resistance 70% * 2rds * on miss true, Buff - perfomer * spd +4 * 2rds * on miss true`

`Beast's Rush: Debuff - 150% * spd -6 * 3rds, Shuffle Party - 100%`

`Bone Break: Stun - 150% * 1rds, Bleed - 150% * 3 * 3rds, Blight - 150% * 3 * 3rds`

`Crushing Blow: Push - 150% * 3, Bleed - 150% * 3 * 3rds, Blight - 150% * 3 * 3rds` 

`Roar In Madness: Debuff - 500% * dmg -75% * combat end * vs Grey Seer * type brsc vampire` 

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id             | .chance |
> | :-------------- | :------ |
> | "beasts_roar"   | 1       |
> | "beasts_rush"   | 1       |
> | "bone_break"    | 1       |
> | "crushing_blow" | 1       |

***Medium of Protection of the Horned Rat***: While this unit alive, grey seer get unbreakable protection(damage reduction 75% by heroes) of the Horned rat or *something weird*.

***Terrible Subject of Experiment***: When he die he relieve heroes by dismiss protection of the great one of *something*. Nothing remains when he die.

***Mark Target Preference***: Marked heroes will get +2 targeting chance.

---

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/rat_ogre_bonebreaker),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L579-L594),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L455-L477),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L811-L831)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-823555873

### Council Guard

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/council_guard.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, MAN<br/>**INITIATIVE**: 1 per rds

> |         | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :------ | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | darkest | 29  | 27.50% | 10%  | 8   | 65%      | 60%        | 60%       | 80%        | 65%      |

</details>

<details><summary>SKILL</summary>

> | .id             | .type   | .atk   | .dmg | .crit | .launch | .target | .effect             | .misc     |
> | :-------------- | :------ | :----- | :--- | :---- | :------ | :------ | :------------------ | :-------- |
> | "march_forward" | "melee" | 102.5% | 4 8  | 17%   | 32      | ~1234   | "CG Buff"           |           |
> | "rend_off"      | "melee" | 92.5%  | 4 8  | 7%    | 1       | 12      | "CG Buff" "CG Push" | .move 1 0 |
> | "sturdy_cleave" | "melee" | 102.5% | 8 16 | 12%   | 4       | 34      | "CG Buff"           | .move 0 1 |

`Buff: atk +10% / crit +1% / dmg +20% * combat end`

`Push: 140% * 1`

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id             | .chance |
> | :-------------- | :------ |
> | "march_forward" | 1       |
> | "rend_off"      | 1       |
> | "sturdy_cleave" | 1       |

---

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/council_guard),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L92-L101),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L175-L176),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L145-L155)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-827087619

### Council Guard Captain

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/council_guard_captain.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, MAN<br/>**INITIATIVE**: 1 per rds

> |         | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :------ | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | darkest | 51  | 22.50% | 25%  | 10  | 65%      | 60%        | 60%       | 60%        | 65%      |

</details>

<details><summary>SKILL</summary>

> | .id               | .type   | .atk  | .dmg | .crit | .launch | .target | .effect                                                                                     | .misc                                  |
> | :---------------- | :------ | :---- | :--- | :---- | :------ | :------ | :------------------------------------------------------------------------------------------ | :------------------------------------- |
> | "sneaky_chop"     | "melee" | 92.5% | 4 8  | 7%    | 43      | 12      | "CGC Bleed" "CGC Buff"                                                                      | .move 0 2                              |
> | "sneaky_swipe"    | "melee" | 97.5% | 5 11 | 12%   | 21      | 12      | "CGC Bleed" "CGC Buff"                                                                      |                                        |
> | "verminous_guard" |         |       |      |       | 4321    | @1234   | "CGC Clear Guard Perf"<br/>"CGC Clear Guard Target"<br/>"CGC Guard"<br/>"CGC Buff On Guard" | .move 0 2<br/>.self_target_valid false |

`Bleed: 140% * 4 * 3rds`

`Buff(sneaky chop, sneaky swipe): atk 10% / crit 1% / dmg 20% * combat end`

`Buff(verminous guard): prot 25% * 2rds`

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id               | .chance |
> | :---------------- | :------ |
> | "sneaky_swipe"    | 1       |
> | "sneaky_chop"     | 1       |
> | "verminous_guard" | 1       |

***Fidelious Guarder***: This unit guards grey seer only. If There is grey seer, it will use gaurd first with cooldown 2.

---

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/council_guard_captain),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L103-L111),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L181-L186),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L157-L177)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-827087619

## Gutter Runner

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/gutterrunner.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, MAN<br/>**INITIATIVE**: 1 per rds

> |         | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :------ | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 12  | 15%  | 0%   | 10   | 50%      | 50%        | 50%       | 30%        | 30%     |
> | veteran  | 18  | 23.75%  | 0%   | 11   | 70%      | 70%        | 70%       | 50%        | 50%     |
> | champion | 25 | 37.5% | 0%   | 12   | 90%      | 90%        | 90%       | 70%        | 70%     |

`SPAWN: Stealth for 2 rds, if difficulty above or Veteran. +100 ACC if Stealthed`

</details>

<details><summary>SKILL</summary>

> | .id           | .type    | .atk    | .dmg | .crit | .launch | .target | .effect                                                                                                                                          | .misc                                               |
> | :------------ | :------- | :------ | :--- | :---- | :------ | :------ | :----------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------- |
> | "handle_the_witness" | "melee" | 92.5% |  2 4  | 0%   | 4321    | 1234   | "GR HTW CRITvsMarked"<br/>"GR HTW Unmark"<br/>"GR HTW Stress Dot"<br/>"GR HTW DmgRecv Debuff 1"<br/>"GR HTW Deep Scar" |  .move 0 2                            |
> | "handle_the_witness" | "melee" | 98.75% |  3 5  | 0%   | 4321    | 1234   | "GR HTW CRITvsMarked"<br/>"GR HTW Unmark"<br/>"GR HTW Stress Dot"<br/>"GR HTW DmgRecv Debuff 3"<br/>"GR HTW Deep Scar" |  .move 0 2                            |
> | "handle_the_witness" | "melee" | 112.5% |  4 8  | 0%   | 4321    | 1234   | "GR HTW CRITvsMarked"<br/>"GR HTW Unmark"<br/>"GR HTW Stress Dot"<br/>"GR HTW DmgRecv Debuff 5"<br/>"GR HTW Deep Scar" |  .move 0 2                            |
> | "gutter_marked_to_death" | "melee" | 92.5% |  N/A  | 6%   | 4321    | 34   | "GR MTD Bleed 1"<br/>"GR MTD Mark"<br/>"GR MTD Stress Dot"<br/>"GR MTD DmgRecv Debuff 1"<br/>"GR MTD Deep Scar" |  .move 0 2                              |
> | "gutter_marked_to_death" | "melee" | 98.75% |  N/A  | 11%   | 4321    | 34   | "GR MTD Bleed 3"<br/>"GR MTD Mark"<br/>"GR MTD Stress Dot"<br/>"GR MTD DmgRecv Debuff 3"<br/>"GR MTD Deep Scar" |  .move 0 2                              |
> | "gutter_marked_to_death" | "melee" | 112.5% |  N/A  | 12%   | 4321    | 34   | "GR MTD Bleed 5"<br/>"GR MTD Mark"<br/>"GR MTD Stress Dot"<br/>"GR MTD DmgRecv Debuff 5"<br/>"GR MTD Deep Scar" |  .move 0 2                              |
> | "into_the_shadows" | "melee"  | 92.5%  | N/A  | 6%    | 4321    | 1234   | "GR ITS Stealth Perf"<br/>"GR ITS Stress"<br/>"GR ITS Torch Decrease"                                                                      | .starting_cooldown 3 |
> | "into_the_shadows" | "melee"  | 98.75%  | N/A  | 11%    | 4321    | 1234   | "GR ITS Stealth Perf"<br/>"GR ITS Stress"<br/>"GR ITS Torch Decrease"                                                                      | .starting_cooldown 3 |
> | "into_the_shadows" | "melee"  | 112.5%  | N/A  | 12%    | 4321    | 1234   | "GR ITS Stealth Perf"<br/>"GR ITS Stress"<br/>"GR ITS Torch Decrease"                                                                      | .starting_cooldown 3 |  

`Bleed: 140% * 4 * 3rds in Champion`
`Horror: 5 * 2 rds`
`Buff vsMarked (handle the witness): 100% CRIT`
`Debuff: +20% DMG Received, 100 / 120 / 140% base`
`Mark Duration: 3 rds`

`Stress: 15, Torch Decrease: 35`

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id             | .chance | cond                 |
> | :-------------- | :------ | :------------------- |
> | "gutter_marked_to_death" | 10       | marked_heroes_max: 1   |
> | "handle_the_witness"  | 1       | +10 if marked_heroes_min: 2 |
> | "into_the_shadows"    | 10       | starting_cooldown: 3, cooldown 1      |

***gutter_marked_to_death***: Used only if one or less heroes are marked.

***handle_the_witness***: Deals a critical blow with 100% CRIT on marked heroes. Much likely to be used if there are two or more marked heroes.

***into_the_shadows***: Used only after it used 3 initiatives. Dims the light, and deals significant stress DMG.

***Regular Target Preference***: base chance 1 for every skill.

***Mark Target Preference***: 0.001 base chance to use marked_to_death against marked heroes. Always targets marked heroes with handle_the_witness, if there are any.

***Stress Target Preference***: into_the_shadows has 4 base chance to target the most stressed hero.
</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/council_guard_captain),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L103-L111),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L181-L186),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L157-L177)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-827087619

---

**Internal Code & Files**: 

[Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/gutter_runner),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L521-L528),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L358-L383),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L641-L663)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-823555134

---

## Hell Pit Abomination

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/hell_pit_abomination.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, BEAST<br/>**INITIATIVE**: 3 per rds

> |         | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :------ | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | darkest | 400  | 0%  | 10%   | -13   | 125%      | 40%        | 40%       | 90%        | 500%     |

</details>

<details><summary>SKILL</summary>

> | .id           | .type    | .atk    | .dmg | .crit | .launch | .target | .effect                                                                                                                                          | .misc                                               |
> | :------------ | :------- | :------ | :--- | :---- | :------ | :------ | :----------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------- |
> | "hyperfast_metabolism" | - | - |  -  | -  | 4321    | Self   | "HPA Metabolism Bleed Res Buff"<br/>"HPA Metabolism Blight Res Buff"<br/>"HPA Metabolism PROT Buff" | Only one of three buffs is applied per round |
> | "avalanche_of_flesh" | - | - |  -  | -  | 4321    | Self   | "HPA Avalanche Summon"<br/>"HPA Avalanche DMG Perf"<br/>"HPA False Attr Daze"<br/>"HPA Disable Daze" | Shared cooldown of 3rds with ravenous_feast, via fake effect + disable_attribute  |
> | "ravenous_feast_heart" | - | - |  -  | -  | 4321    | @1234   | "HPA Feast Heart Transfer Bleed"<br/>"HPA Feast Heart Transfer Blight"<br/>"HPA Feast Kill Target"<br/>"HPA Feast Heart Heal"<br/>"HPA False Attr Daze"<br/>"HPA Disable Daze"  |  .self_target_valid false<br/>.is_knowledgeable false<br/>Shared cooldown       |
> | "ravenous_feast_liver" | - | - |  -  | -  | 4321    | @1234   | "HPA Feast Kill Target"<br/>"HPA Feast Liver Heal Cure"<br/>"HPA False Attr Daze"<br/>"HPA Disable Daze"  |  .self_target_valid false<br/>.is_knowledgeable false<br/>Shared cooldown         |
> | "ravenous_feast_rib" | - | - |  -  | -  | 4321    | @1234   | "HPA Feast Kill Target"<br/>"HPA Feast Rib DMG Perf"<br/>"HPA False Attr Daze"<br/>"HPA Disable Daze"  |  .self_target_valid false<br/>.is_knowledgeable false<br/>Shared cooldown     | 
> | "hpa_terrifying" | "ranged" | INF |  N/A  | N/A   | 4321    | 1234   | "HPA Terrifying Stress DoT"<br/>"HPA Perf DoT Heal" |  .ignore_stealth true   |
> | "hpa_flailing_fist" | "melee" | 105% |  6 9  | 12%   | 4321    | 1234   | "HPA Flail Stun"<br/>"HPA Flail DoT Shuffle"<br/>"HPA Perf DoT Heal" |  .ignore_protection true    |
> | "hpa_trample" | "melee" | 105% |  6 9  | 12%   | 4321    | 1234   | "HPA Trample Stun"<br/>"HPA Perf DoT Heal" |  .ignore_protection true    |
> | "hpa_too_horrible_to_die_alive" | -  | -  | -  | -    | 4321   | Self   | "HPA False Attr Tag"<br/>"HPA Horrible Refresh"<br/>"HPA Horrible Healp"     | .is_knowledgeable false<br/>blocked after using once |
> | "hpa_too_horrible_to_die_emerge" | -  | -  | -  | -    | 4321    | Self   | "HPA Horrible Summon CRW"<br/>"HPA Horrible Summon CRH"<br/>"HPA Kill Self"       | .is_knowledgeable false |

`HPA Avalanche Summon: summons one spawn, with 1/3 chance respectively`

`Upon eating: 
heart - 50 heal, transfer DoT from Heart to Hellpit Abom
liver - 25 heal, cure DoT
rib - 10 DMG to Hellpit Abom
`

`Upon using terrifying, flailing fist, trample: 4 * 3rds Heal over time, 33% chance`

`Stun: 140% chance`

`Shuffle: 150% chance`

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id             | .chance | cond                 |
> | :-------------- | :------ | :------------------- |
> | "hyperfast_metabolism" | -       | Used as a bonus initiative at the start of a turn  |
> | "avalanche_of_flesh"  | 4294967295       | monsters_max: 1 |
> | "ravenous_feast"  | 4294967295       | if heart/liver/rib is alive + Performer HP below 0.5 |
> | "hpa_terrifying"    | 65535       |      |
> | "hpa_flailing_fist"    | 1       |  non_stunned_heroes_min: 1    |
> | "hpa_trample"    | 1       |  non_stunned_heroes_min: 1    |
> | "hpa_too_horrible_to_die"    | -       |  used as a normal initiative if HP below 0.1% (at 0 HP)    |

***Regular Target Preference***: base chance 1 for every skill.

***Stunned Target Preference***: 0.001 base chance for flailing fist, and trample to target a stunned hero.

***Stun Target Preference***: 65536 base chance for flailing fist to target a hero with lowest stun resistance.

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/hell_pit_abomination),
[Audio](),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L425-L481),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L665-L694)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-858588892

### Hell Pit Heart

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/hell_pit_heart.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT <br/>**INITIATIVE**: 1 per rds

> |         | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :------ | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | darkest | 30  | 0% | 0%  | 13  | 50%      | 40%        | 40%       | 50%        | 50%      |

`life_link: hell_pit_abomination"`

</details>

<details><summary>SKILL</summary>

> | .id               | .type   | .atk  | .dmg | .crit | .launch | .target | .effect                                                                                     | .misc                                  |
> | :---------------- | :------ | :---- | :--- | :---- | :------ | :------ | :------------------------------------------------------------------------------------------ | :------------------------------------- |
> | "vigorous_beating"     | "ranged" | 105% | -  | 5%    | 4321      | ~1234      | "HPH Beating StressRecv Debuff" "HPH Beating Worries" "HPH Beating Stress"                                                                      | .move 0 2                              |

`Stress Received Debuff: 150% base chance, +20%`

`Stress 5 Dealt, applied after debuff roll`

`Worries: 1% chance, crit roll is not applied to chance`

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id               | .chance |
> | :---------------- | :------ |
> | "vigorous_beating"    | 1       |

`Hell Pit Abomination heals 50 HP & absorbs heart's DoT upon eating it.`

---

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/hell_pit_heart),
[Audio](),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L487-L489),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L696-L706)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-858588892

### Hell Pit Liver

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/hell_pit_liver.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT <br/>**INITIATIVE**: 1 per rds

> |         | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :------ | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | darkest | 30  | 0% | 20%  | 13  | 50%      | 40%        | 40%       | 50%        | 50%      |

`life_link: hell_pit_abomination"`

</details>

<details><summary>SKILL</summary>

> | .id               | .type   | .atk  | .dmg | .crit | .launch | .target | .effect                                                                                     | .misc                                  |
> | :---------------- | :------ | :---- | :--- | :---- | :------ | :------ | :------------------------------------------------------------------------------------------ | :------------------------------------- |
> | "restless_dispersion"     | "melee" | 105% | 1 1  | 5%    | 4321      | ~12, ~23, ~34      | "HPL Dispersion Blight"                                                                      |           |

`Blight: 5 * 3rds, 150% base chance`

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id               | .chance |
> | :---------------- | :------ |
> | "restless_dispersion"    | 1       |

`Hell Pit Abomination heals 25 HP & cures DoT upon eating it.`

---

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/hell_pit_liver),
[Audio](),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L491),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L708-L720)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-858588892

### Hell Pit Rib

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/hell_pit_rib.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT <br/>**INITIATIVE**: 1 per rds

> |         | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :------ | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | darkest | 30  | 0% | 50%  | 13  | 50%      | 40%        | 40%       | 50%        | 50%      |

`life_link: hell_pit_abomination"`

</details>

<details><summary>SKILL</summary>

> | .id               | .type   | .atk  | .dmg | .crit | .launch | .target | .effect                                                                                     | .misc                                  |
> | :---------------- | :------ | :---- | :--- | :---- | :------ | :------ | :------------------------------------------------------------------------------------------ | :------------------------------------- |
> | "unbounded_relaxation"     | "ranged" | 105% | 2 2  | 5%    | 4321      | 1234     | "HPR Relaxation Bleed"                                                                      |           |

`Bleed: 10 * 3rds, 150% base chance`

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id               | .chance |
> | :---------------- | :------ |
> | "unbounded_relaxation"    | 1       |

`Hell Pit Abomination is inflicted with 10 HP DMG upon eating it.`

---

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/hell_pit_rib),
[Audio](),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L493),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L722-L732)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-858588892

---

## Rat Ogre Rage

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/rat_ogre_rage.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, ELDRITCH<br/>**INITIATIVE**: 1 per rds<br/>**SIZE**: 2

> |          | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | veteran  | 86  | 8.75%  | 0%   | 2   | 75%      | 40%        | 40%       | 50%        | 120%     |
> | champion | 122 | 22.50% | 0%   | 3   | 95%      | 60%        | 60%       | 70%        | 140%     |

</details>

<details><summary>SKILL</summary>

> | .id             | .type   | .atk   | .dmg  | .crit | .launch | .target | .effect                                                       | .misc                |
> | :-------------- | :------ | :----- | :---- | :---- | :------ | :------ | :------------------------------------------------------------ | :------------------- |
> | "battlecry"     |         | INF    |       |       | 4321    | ~1234   | "ROR BTC Debuff DmgRecv"<br/>"ROR BTC Debuff DmgRecv PerfGrp" | .ignore_stealth true |
> | "battlecry"     |         | INF    |       |       | 4321    | ~1234   | "ROR BTC Debuff DmgRecv"<br/>"ROR BTC Debuff DmgRecv PerfGrp" | .ignore_stealth true |
> | "cowered_blow"  | "melee" | 88.75% | 6 10  | 4%    | 43      | 1       | "ROR BLO Push 3"<br/>"ROR BLO Bleed 3"                        | .move 0 2            |
> | "cowered_blow"  | "melee" | 102.5% | 7 15  | 5%    | 43      | 1       | "ROR BLO Push 5"<br/>"ROR BLO Bleed 5"                        | .move 0 2            |
> | "powerful_blow" | "melee" | 88.75% | 8 15  | 11%   | 43      | 1       | "ROR BLO Push 3"<br/>"ROR BLO Bleed 3"                        | .move 0 2            |
> | "powerful_blow" | "melee" | 102.5% | 11 20 | 12%   | 43      | 1       | "ROR BLO Push 5"<br/>"ROR BLO Bleed 5"                        | .move 0 2            |
> | "ttaapp"        | "melee" | 98.75% | 3 7   | 6%    | 1       | 12      | "ROR TMP Stun 3"<br/>"ROR TMP Bleed 3"                        |                      |
> | "ttaapp"        | "melee" | 112.5% | 6 11  | 7%    | 1       | 12      | "ROR TMP Stun 5"<br/>"ROR TMP Bleed 5"                        |                      |
> | "tthhuummpp"    | "melee" | 98.75% | 5 11  | 16%   | 1       | 12      | "ROR TMP Stun 3"<br/>"ROR TMP Bleed 3"                        |                      |
> | "tthhuummpp"    | "melee" | 112.5% | 8 16  | 17%   | 1       | 12      | "ROR TMP Stun 5"<br/>"ROR TMP Bleed 5"                        |                      |

`battle cry: Debuff - 200% * damage received percent 10% * combat end * not removable * on miss true, Debuff - performer group * 200% * damage received percent 10% * combat end * not removable * on miss true`

`powerful blow/cowered blow: Push - 120/140% * 3, Bleed - 120/140% * 2/3 * 3rds`

`tthhuummpp/ttaapp: Stun - 120/140% * 1, Bleed - 120/140% * 2/3 * 3rds`

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id             | .chance | cond                 |
> | :-------------- | :------ | :------------------- |
> | "powerful_blow" | 1       |                      |
> | "cowered_blow"  | 1       | in bleeding/poisoned |
> | "tthhuummpp"    | 1       |                      |
> | "ttaapp"        | 1       | in bleeding/poisoned |

***Battle Cry***: At first round, if not stunned then this unit uses battle cry which both heroes and monsters get more damage. If stunned, nothing happens.

***Fragile***: When at 40% HP or lower, this unit will get weakened using cowered_blow/ttaapp instead of powerful_blow/tthhuummpp.

***Mark Target Preference***: Marked heroes will get +3 targeting chance.

***Stun Target Preference***: Stunned heroes will get -3.999 target chance of tthhummpp/ttaapp.

---

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/rat_ogre_rage),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L596-L609),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L482-L493),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L833-L852)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-823555805

## Rat Ogre Sly

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/rat_ogre_sly.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, ELDRITCH<br/>**INITIATIVE**: 1 per rds<br/>**SIZE**: 2

> |            | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 45  | 0.00%  | 0%   | 10  | 100%     | 20%        | 20%       | 30%        | 100%     |
> | veteran    | 65  | 8.75%  | 0%   | 11  | 120%     | 40%        | 40%       | 50%        | 120%     |
> | champion   | 92 | 22.50% | 0%   | 12  | 140%     | 60%        | 60%       | 70%        | 140%     |

</details>

<details><summary>SKILL</summary>

> | .id           | .type    | .atk    | .dmg | .crit | .launch | .target | .effect                                                                                                                                          | .misc                                               |
> | :------------ | :------- | :------ | :--- | :---- | :------ | :------ | :----------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------- |
> | "beasts_roar" | "ranged" | 133.25% |      | N/A   | 4321    | ~1234   | "ROS BRO Debuff Dmg 1"<br/>"ROS BRO Debuff Stress Recv 1"<br/>"ROS BRO Stress Dot"<br/>"ROS BRO Buff Spd Perf"<br/>"ROS BRO Debuff StunRes Perf" | .starting_cooldown 2                                |
> | "beasts_roar" | "ranged" | 148.75% |      | N/A   | 4321    | ~1234   | "ROS BRO Debuff Dmg 3"<br/>"ROS BRO Debuff Stress Recv 3"<br/>"ROS BRO Stress Dot"<br/>"ROS BRO Buff Spd Perf"<br/>"ROS BRO Debuff StunRes Perf" | .starting_cooldown 2                                |
> | "beasts_roar" | "ranged" | 162.5%  |      | N/A   | 4321    | ~1234   | "ROS BRO Debuff Dmg 5"<br/>"ROS BRO Debuff Stress Recv 5"<br/>"ROS BRO Stress Dot"<br/>"ROS BRO Buff Spd Perf"<br/>"ROS BRO Debuff StunRes Perf" | .starting_cooldown 2                                |
> | "beasts_rush" | "melee"  | 82.5%   | 1 1  | 5%    | 4321    | ~1234   | "ROS BRU Shuffle Party 1"                                                                      | .move 0 2 .starting_cooldown 1 .ignore_stealth true |
> | "beasts_rush" | "melee"  | 88.75%  | 2 2  | 7%    | 4321    | ~1234   | "ROS BRU Shuffle Party 3"                                                                      | .move 0 2 .starting_cooldown 1 .ignore_stealth true |
> | "beasts_rush" | "melee"  | 102.5%  | 4 4  | 9%    | 4321    | ~1234   | "ROS BRU Shuffle Party 5"                                                                      | .move 0 2 .starting_cooldown 1 .ignore_stealth true |


`Beast's Roar: Debuff - 100/120/140% * dmg -10/15/20% * 3rds, Debuff - 100/120/140% * stress received percent +20% * 3rds, Dot Stress - 75% * 3 * 3rds, Buff - performer SPD 4 * 2rds, Debuff - performer * stun resistance -70% * 2rds, on miss true`

`Beast's Rush: Shuffle Party: 80/90/100%`

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id           | .chance |
> | :------------ | :------ |
> | "beasts_roar" | 1       |
> | "beasts_rush" | 1       |

***Beast's Roar***: At start stage of first round, this unit uses beasts roar.

***Sharp Timer***: This unit has cooltime(1) for skills(beasts roar, beasts rush).

---

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/rat_ogre_sly),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L611-L620),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L498-L514),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L854-L871)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-823555742

## Ratling Gunner

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/ratling_gunner.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, *WARP ENGINEERED*<br/>**INITIATIVE**: 1 per rds

> |            | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 16  | 5%     | 10%  | 5   | 25%      | 60%        | 20%       | 15%        | 25%      |
> | veteran    | 22  | 13.75% | 10%  | 6   | 45%      | 80%        | 40%       | 35%        | 45%      |
> | champion   | 31  | 27.50% | 10%  | 7   | 65%      | 100%       | 60%       | 55%        | 65%      |

</details>

<details><summary>SKILL</summary>

> | .id                | .type    | .atk   | .dmg | .crit | .launch | .target | .effect                                         			| .misc                  |
> | :----------------- | :------- | :----- | :--- | :---- | :------ | :------ | :-------------------------------------------------------- 	| :--------------------- |
> | "focusing_fire"    | "ranged" | 82.5%  | 3 7  | 12%   | 43      | 123     | "RG FCF Buff DmgVsMarked"                       			| .can_be_riposted false |
> | "focusing_fire"    | "ranged" | 88.75% | 4 9  | 16%   | 43      | 123     | "RG FCF Buff DmgVsMarked"                       			| .can_be_riposted false |
> | "focusing_fire"    | "ranged" | 102.5% | 7 13 | 17%   | 43      | 123     | "RG FCF Buff DmgVsMarked"                       			| .can_be_riposted false |
> | "shoot_that_thing" | "ranged" | 92.5%  | 2 4  | 6%    | 21      | 1234    | "RG Buff Spd Perf 1"<br/>"RG Mark"<br/>"RG WSA Infection" 	| .can_be_riposted false |
> | "shoot_that_thing" | "ranged" | 98.75% | 3 5  | 11%   | 21      | 1234    | "RG Buff Spd Perf 3"<br/>"RG Mark"<br/>"RG WSA Infection" 	| .can_be_riposted false |
> | "shoot_that_thing" | "ranged" | 112.5% | 4 8  | 12%   | 21      | 1234    | "RG Buff Spd Perf 5"<br/>"RG Mark"<br/>"RG WSA Infection" 	| .can_be_riposted false |
> | "shoot_this_thing" | "ranged" | 92.5%  | 2 4  | 6%    | 43      | 12      | "RG Buff Spd Perf 1"<br/>"RG Mark"<br/>"RG WSA Infection" 	| .can_be_riposted false |
> | "shoot_this_thing" | "ranged" | 98.75% | 3 5  | 11%   | 43      | 12      | "RG Buff Spd Perf 3"<br/>"RG Mark"<br/>"RG WSA Infection" 	| .can_be_riposted false |
> | "shoot_this_thing" | "ranged" | 112.5% | 4 8  | 12%   | 43      | 12      | "RG Buff Spd Perf 5"<br/>"RG Mark"<br/>"RG WSA Infection" 	| .can_be_riposted false |
> | "suppression_fire" | "ranged" | 92.5%  | 2 2  | -10%  | 43      | ~12     | "RG SPR Stress 1"<br/>"RG SPR Debuff AccCrit 1" 			| .can_be_riposted false |
> | "suppression_fire" | "ranged" | 98.75% | 3 3  | -8%   | 43      | ~12     | "RG SPR Stress 3"<br/>"RG SPR Debuff AccCrit 3" 			| .can_be_riposted false |
> | "suppression_fire" | "ranged" | 112.5% | 5 5  | -6%   | 43      | ~12     | "RG SPR Stress 5"<br/>"RG SPR Debuff AccCrit 5" 			| .can_be_riposted false |

`Focusing Fire: Buff - tagged * dmg +100% `

`Shoot That/This Thing: Buff - performer * spd +3/4/5 * 2rds * on_miss true, Mark - 3rds, Disease - 20%  * warp_stone_addiction_exposed`

`Suppression Fire - Stress -2/3/5, Debuff - 100/120/140% * crit -8/12/15 * atk -8/12/15 * 2rds`

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id                | .chance |
> | :----------------- | :------ |
> | "focusing_fire"    | 1       |
> | "shoot_that_thing" | 4       |
> | "shoot_this_thing" | 4       |
> | "suppression_fire" | 1       |

***Fire Control System, FCS***: If there exist marked hero, base chances of focusing fire and suppression fire will increase by 50, chance for targeting marked heroes will increase by 100 for focusing fire. Also, shoot this/that thing target chance decrease by 1 to marked heroes.

---

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/ratling_gunner),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L622-L633),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L519-L531),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L873-L891)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-823556215

## Sack Rat

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/sack_rat.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, MAN<br/>**INITIATIVE**: 1 per rds

> |            | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 14  | 40%    | 0%   | 5   | 10%      | 10%        | 10%       | 10%        | 10%      |
> | veteran    | 21  | 48.75% | 0%   | 6   | 30%      | 30%        | 30%       | 30%        | 30%      |
> | champion   | 27  | 62.50% | 0%   | 7   | 50%      | 50%        | 50%       | 50%        | 50%      |

</details>

<details><summary>SKILL</summary>

> | .id                   | .type   | .atk    | .dmg | .crit | .launch | .target | .effect                        | .misc                |
> | :-------------------- | :------ | :------ | :--- | :---- | :------ | :------ | :----------------------------- | :------------------- |
> | "miiine_all_miiiiine" | "melee" | 97.5%   | 1 1  | N/A   | 4321    | ~1234   | "SCR Stun 1"                   |                      |
> | "miiine_all_miiiiine" | "melee" | 103.75% | 1 1  | N/A   | 4321    | ~1234   | "SCR Stun 3"                   |                      |
> | "miiine_all_miiiiine" | "melee" | 117.5%  | 1 1  | N/A   | 4321    | ~1234   | "SCR Stun 5"                   |                      |
> | "mine_mine"           |         |         |      |       | 4321    |         | "SCR Buff Def Perf 1"          |                      |
> | "mine_mine"           |         |         |      |       | 4321    |         | "SCR Buff Def Perf 3"          |                      |
> | "mine_mine"           |         |         |      |       | 4321    |         | "SCR Buff Def Perf 5"          |                      |
> | "scurry_away"         |         | INF     |      | N/A   | 4321    | ~1234   | "SCR Swap Perf 1" "SCR Stress" | .ignore_stealth true |
> | "scurry_away"         |         | INF     |      | N/A   | 4321    | ~1234   | "SCR Swap Perf 3" "SCR Stress" | .ignore_stealth true |
> | "scurry_away"         |         | INF     |      | N/A   | 4321    | ~1234   | "SCR Swap Perf 5" "SCR Stress" | .ignore_stealth true |

`Miiine all Miiiiine: Stun - 100/120/140 * 1rds`

`Mine Mine: Buff - performer * def +20/20/30 * combat end * on miss true`

`Scurry away: Stress - 5, Set Monster - performer * set monster * reset hp true * reset buff true `

> | Apprentice             | _Chance | Veteran                  | _Chance | Champion                 | _Chance |
> | :--------------------- | :------ | :----------------------- | :------ | :----------------------- | :------ |
> | clanrat_halberdier_A   | 1       | clanrat_halberdier_B     | 1       | clanrat_halberdier_C     | 1       |
> | clanrat_maceman_A      | 1       | clanrat_maceman_B        | 1       | clanrat_maceman_C        | 1       |
> | clanrat_warrior_A      | 1       | clanrat_warrior_B        | 1       | clanrat_warrior_C        | 1       |
> | slave_rat_halberdier_A | 1       | slave_rat_halberdier_B   | 1       | stormvermin_halberdier_C | 1       |
> | slave_rat_swordsman_A  | 1       | slave_rat_swordsman_B    | 1       | stormvermin_warrior_C    | 1       |
> |                        |         | stormvermin_halberdier_B | 1       |                          |         |
> |                        |         | stormvermin_warrior_B    | 1       |                          |         |

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id                   | .chance | performing turn |
> | :-------------------- | :------ | :-------------- |
> | "mine_mine"           | 1       | 1               |
> | "miiine_all_miiiiine" | 1       | 2               |
> | "scurry_away"         | 1       | 3               |

***Loot Rats***: *Here be treasure*! Drops items when killed.

***Leave No Trace***: This unit will leave no trace. Any case, run away or dead.

---

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/sack_rat),
[!Audio](),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L536-L545),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L893-L905)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-823556529

## Slave Rat Halberdier

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/slave_rat_halberdier.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, MAN <br/> **INITIATIVE**: 1 per rds

> |            | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 10  | 0%     | 0%   | 5   | 10%      | 10%        | 10%       | 10%        | 10%      |
> | veteran    | 15  | 8.75%  | 0%   | 6   | 30%      | 30%        | 30%       | 30%        | 30%      |
> | champion   | 21  | 22.50% | 0%   | 7   | 50%      | 50%        | 50%       | 50%        | 50%      |

</details>

<details><summary>SKILL</summary>

> | .id                    | .type   | .atk   | .dmg | .crit | .launch | .target | .effect | .misc |
> | :--------------------- | :------ | :----- | :--- | :---- | :------ | :------ | :------ | :---- |
> | "pricky_thrust"        | "melee" | 82.5%  | 3 7  | 6%    | 43      | 1234    |         |       |
> | "pricky_thrust"        | "melee" | 88.75% | 4 9  | 11%   | 43      | 1234    |         |       |
> | "pricky_thrust"        | "melee" | 102.5% | 7 13 | 12%   | 43      | 1234    |         |       |
> | "wound_gashing_strike" | "melee" | 82.5%  | 2 5  | 0%    | 21      | 1234    |         |       |
> | "wound_gashing_strike" | "melee" | 88.75% | 2 6  | 0%    | 21      | 1234    |         |       |
> | "wound_gashing_strike" | "melee" | 102.5% | 3 9  | 0%    | 21      | 1234    |         |       |

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id                    | .chance |
> | :--------------------- | :------ |
> | "pricky_thrust"        | 1       |
> | "wound_gashing_strike" | 1       |

***Black Hunger***: Long fight(hp under 70%) make certain monsters to enter frenzy and binge on whatever they see.

---

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/slave_rat_halberdier),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L635-L652),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L550-L565),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L907-L927)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-823556676

## Slave Rat Swordsman

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/slave_rat_swordsman.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, MAN <br/> **INITIATIVE**: 1 per rds

> |            | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 15  | 0%     | 0%   | 2   | 10%      | 10%        | 10%       | 10%        | 10%      |
> | veteran    | 23  | 8.75%  | 0%   | 3   | 30%      | 30%        | 30%       | 30%        | 30%      |
> | champion   | 30  | 22.50% | 0%   | 4   | 50%      | 50%        | 50%       | 50%        | 50%      |

</details>

<details><summary>SKILL</summary>

> | .id                   | .type   | .atk   | .dmg | .crit | .launch | .target | .effect | .misc     |
> | :-------------------- | :------ | :----- | :--- | :---- | :------ | :------ | :------ | :-------- |
> | "pricky_swing"        | "melee" | 82.5%  | 3 5  | 6%    | 21      | 12      |         |           |
> | "pricky_swing"        | "melee" | 88.75% | 3 7  | 11%   | 21      | 12      |         |           |
> | "pricky_swing"        | "melee" | 102.5% | 5 11 | 12%   | 21      | 12      |         |           |
> | "wound_gashing_slash" | "melee" | 82.5%  | 2 5  | 0%    | 43      | 12      |         | .move 0 1 |
> | "wound_gashing_slash" | "melee" | 88.75% | 2 6  | 0%    | 43      | 12      |         | .move 0 1 |
> | "wound_gashing_slash" | "melee" | 102.5% | 3 9  | 0%    | 43      | 12      |         | .move 0 1 |

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id                   | .chance |
> | :-------------------- | :------ |
> | "pricky_swing"        | 1       |
> | "wound_gashing_slash" | 1       |

***Black Hunger***: Long fight(hp under 70%) make certain monsters to enter frenzy and binge on whatever they see.

---

</details>

**Internal Code & Files**

[Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/slave_rat_swordsman),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L654-L671),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L570-L585),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L928-L948)

**Comments & Change Log**

https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-823556676


## Stormfiend

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/stormfiend.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, ELDRITCH<br/>**INITIATIVE**: 2/1 on in_control/out_control per rds<br/>**SIZE**: 2

**IN CONTROL**

> |            | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 210 | 8.75%  | 60%  | 5   | 180%     | 50%        | 50%       | 180%       | 300%     |
> | veteran    | 316 | 17.50% | 60%  | 6   | 200%     | 70%        | 70%       | 200%       | 320%     |
> | champion   | 430 | 31.25% | 60%  | 7   | 220%     | 90%        | 90%       | 220%       | 340%     |

**OUT CONTROL**

> |            | hp  | def | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :-- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 210 | 0%  | 0%   | 5   | 180%     | 20%        | 20%       | 20%        | 300%     |
> | veteran    | 316 | 0%  | 0%   | 6   | 200%     | 40%        | 40%       | 40%        | 320%     |
> | champion   | 430 | 0%  | 0%   | 7   | 220%     | 60%        | 60%       | 60%        | 340%     |

</details>

<details><summary>SKILL</summary>

**IN CONTROL**

> | .id                  | .type    | .atk    | .dmg  | .crit | .launch | .target | .effect                                                                                  | .misc                                                |
> | :------------------- | :------- | :------ | :---- | :---- | :------ | :------ | :--------------------------------------------------------------------------------------- | :--------------------------------------------------- |
> | "burn_them_all_all"  | "ranged" | 102.5%  | 3 7   | 12%   | 4321    | ~1234   | "SF BTA Blight 1"<br/>"SF BTA Stress 1"<br/>"SF BTA Clear Mark"<br/>"SF BTA Clear Guard" | .ignore_stealth true                                 |
> | "burn_them_all_all"  | "ranged" | 108.75% | 5 10  | 16%   | 4321    | ~1234   | "SF BTA Blight 3"<br/>"SF BTA Stress 3"<br/>"SF BTA Clear Mark"<br/>"SF BTA Clear Guard" | .ignore_stealth true                                 |
> | "burn_them_all_all"  | "ranged" | 122.5%  | 6 14  | 17%   | 4321    | ~1234   | "SF BTA Blight 5"<br/>"SF BTA Stress 5"<br/>"SF BTA Clear Mark"<br/>"SF BTA Clear Guard" | .ignore_stealth true                                 |
> | "grap_this_one_one"  | "ranged" | 102.5%  |       | N/A   | 4321    | 1234    | "SF GTO Mark"<br/>"SF GTO Stress 1"                                                      | .extra_targets_count 1<br/>.extra_targets_chance 0.5 |
> | "grap_this_one_one"  | "ranged" | 108.75% |       | N/A   | 4321    | 1234    | "SF GTO Mark"<br/>"SF GTO Stress 3"                                                      | .extra_targets_count 1<br/>.extra_targets_chance 0.5 |
> | "grap_this_one_one"  | "ranged" | 122.5%  |       | N/A   | 4321    | 1234    | "SF GTO Mark"<br/>"SF GTO Stress 5"                                                      | .extra_targets_count 1<br/>.extra_targets_chance 0.5 |
> | "sf_curiosity"       |          |         |       |       | 4321    | @1234   | "To SF D"<br/>"SF SFC Init Inc"                                                          | .move 0 2<br/>.self_target_valid false               |
> | "sf_curiosity"       |          |         |       |       | 4321    | @1234   | "To SF E"<br/>"SF SFC Init Inc"                                                          | .move 0 2<br/>.self_target_valid false               |
> | "sf_curiosity"       |          |         |       |       | 4321    | @1234   | "To SF F"<br/>"SF SFC Init Inc"                                                          | .move 0 2<br/>.self_target_valid false               |
> | "sf_rush"            | "melee"  | 92.5%   | 3 7   | 6%    | 4321    | ~12     | "SF SFR Dot Shuffle 1"<br/>"SF SFR HpDmg PerfGrpOther 1"<br/>"SF SFR False Attr Push"    | .ignore_stealth true                                 |
> | "sf_rush"            | "melee"  | 98.75%  | 6 9   | 11%   | 4321    | ~12     | "SF SFR Dot Shuffle 3"<br/>"SF SFR HpDmg PerfGrpOther 3"<br/>"SF SFR False Attr Push"    | .ignore_stealth true                                 |
> | "sf_rush"            | "melee"  | 112.5%  | 7 13  | 12%   | 4321    | ~12     | "SF SFR Dot Shuffle 5"<br/>"SF SFR HpDmg PerfGrpOther 5"<br/>"SF SFR False Attr Push"    | .ignore_stealth true                                 |
> | "slam_grounds"       | "melee"  | 82.5%   | 1 3   | 2%    | 4321    | ~1234   | "SF SG HpDmg PerfGrpOther 1"<br/>"SF SG Summon SFS 1"                                    | .ignore_stealth true                                 |
> | "slam_grounds"       | "melee"  | 88.75%  | 2 4   | 6%    | 4321    | ~1234   | "SF SG HpDmg PerfGrpOther 3"<br/>"SF SG Summon SFS 3"                                    | .ignore_stealth true                                 |
> | "slam_grounds"       | "melee"  | 102.5%  | 2 5   | 7%    | 4321    | ~1234   | "SF SG HpDmg PerfGrpOther 5"<br/>"SF SG Summon SFS 5"                                    | .ignore_stealth true                                 |
> | "warp_flame_thrower" | "ranged" | 102.5%  | 6 9   | 12%   | 4321    | 1234    | "SF WFT Blight 1"<br/>"SF WFT Stress 1"<br/>"SF WFT Buff DmgVsMarked"                    |                                                      |
> | "warp_flame_thrower" | "ranged" | 108.75% | 9 13  | 16%   | 4321    | 1234    | "SF WFT Blight 3"<br/>"SF WFT Stress 3"<br/>"SF WFT Buff DmgVsMarked"                    |                                                      |
> | "warp_flame_thrower" | "ranged" | 122.5%  | 12 18 | 17%   | 4321    | 1234    | "SF WFT Blight 5"<br/>"SF WFT Stress 5"<br/>"SF WFT Buff DmgVsMarked"                    |                                                      |

`Burn Them All All!: Poison - 100/120/140% * 2/3/4 * 3rds, Stress - 3/4/5, Clear Mark, Clear Guarding/Guarded`

`Grap This One One!: Mark - 3rds, Stress - 10/12/14`

`Stormfiend Curiosity: Set - stormfiend D/E/F * clear initiative, Initiative - +1 * queued`

`Stormfiend Rush: Dot Shuffle - 100/120/140% * 2rds, Health Damage - performer group other - 10/15/19`

`Slam Grounds: Health Damage - performer group other 5/7/9 * on_miss true, Summon - stormfiend_stalactite * summon roll init: true`

`Warp Flame Thrower: Poison - 100/120/140% * 2/3/4 * 3rds, Stress - 5/6/7, Buff - dmg +25% * vs marked`

**OUT CONTROL**

> | .id                 | .type   | .atk   | .dmg | .crit | .launch | .target | .effect                                                               | .misc |
> | :------------------ | :------ | :----- | :--- | :---- | :------ | :------ | :-------------------------------------------------------------------- | :---- |
> | "scream_of_wallrat" | "melee" | 92.5%  | 1 1  | 0%    | 4321    | ~1234   | "SF SoW Debuff Critrecv on Riposte"<br/>"SF SoW Stress"<br/>"To SF A" |       |
> | "scream_of_wallrat" | "melee" | 98.75% | 1 1  | 0%    | 4321    | ~1234   | "SF SoW Debuff Critrecv on Riposte"<br/>"SF SoW Stress"<br/>"To SF B" |       |
> | "scream_of_wallrat" | "melee" | 112.5% | 1 1  | 0%    | 4321    | ~1234   | "SF SoW Debuff Critrecv on Riposte"<br/>"SF SoW Stress"<br/>"To SF C" |       |

`Scream of Wallrat: Debuff - performer * crit received +100%, Stress - 15, Set - stormfiend A/B/C`

</details>

<details><summary>AI & ATTRIBUTES</summary>

**IN CONTROL**

> ***PUPPET***: *We're all puppets, Laurie. I'm just a puppet who can see the strings*
> 
> > |          |               |      |                    | :chance       |     |               |      |                    | :percentage   |
> > | :------- | :------------ | :--- | :----------------- | :------------ | :-- | :------------ | :--- | :----------------- | :------------ |
> > | # marked | Grap this one | Rush | Warp flame thrower | Burn them all |     | Grap this one | Rush | Warp flame thrower | Burn them all |
> > | 0        | 15            | 5    |                    |               |     | 75%           | 25%  |                    |               |
> > | 1        | 8             | 10   | 2                  |               |     | 40%           | 50%  | 10%                |               |
> > | 2        | 8             | 5    | 6                  | 1             |     | 40%           | 25%  | 30%                | 5%            |
> > | 3        | 1             |      | 5                  | 4             |     | 10%           |      | 50%                | 40%           |
> > | 4        |               |      | 5                  | 20            |     |               |      | 20%                | 80%           |
> 
> ***CONTROLED FIRE***: Wallrat sign to stormfiend, marked target get -2.9999 / the least health get +2 target chance for grap this one one. Warp flame thrower will target to marked with more chance(12) than not.
> 
> ***ENVIRONMENTAL DEVASTATOR***: At each start stage of rounds, stormfiend uses slam_grounds.
> 
> ***CURIOUSITY***: If there is the strange sound of unstable statlactite, stormfiend uses curiosity(4294967296).
> 
> ***THE LAST FLAME***: If stormfiend's hp get lowered(under 25%), stormfiend uses burn them all one time.

**OUT CONTROL**

> ***EXPOSURE***: Protection of stormfiend decrease to 0. When get counter, all counter attack will be critical attack.
> 
> ***Screaming***: Exposed wallrat will uses scream of wallrat only.

---

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/stormfiend_stalactite),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L673-L688),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L590-L631),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L950-L997)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-823557266

### Stormfiend Stalactite

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/stormfiend_stalactite.png]]

<details><summary>STAT</summary>

**STABLE**

>**TYPE**: STONEWORK<br/>**INITIATIVE**: 1 per rds<br/>**SIZE**: 2

> |            | hp  | def | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :-- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 74  | 0%  | 0.5  | 0   | 300%     | 300%       | 300%      | 300%       | 300%     |
> | veteran    | 116 | 0%  | 0.5  | 0   | 320%     | 320%       | 320%      | 320%       | 320%     |
> | champion   | 149 | 0%  | 0.5  | 0   | 340%     | 340%       | 340%      | 340%       | 340%     |

**UNSTABLE**

>**TYPE**: STONEWORK<br/>**INITIATIVE**: 0 per rds<br/>**SIZE**: 2

> |            | hp  | def | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :-- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 25  | 0%  | 0    | 0   | 300%     | 300%       | 300%      | 300%       | 300%     |
> | veteran    | 37  | 0%  | 0    | 0   | 320%     | 320%       | 320%      | 320%       | 320%     |
> | champion   | 50  | 0%  | 0    | 0   | 340%     | 340%       | 340%      | 340%       | 340%     |

</details>

<details><summary>SKILL</summary>

**STABLE**

> | .id        | .type    | .atk    | .dmg | .crit | .launch | .target | .effect                                | .misc                                         |
> | :--------- | :------- | :------ | :--- | :---- | :------ | :------ | :------------------------------------- | :-------------------------------------------- |
> | "omen"     | "ranged" | 222.5%  |      | N/A   | 4321    | 1234    | "SFS Rank Target"                      | .ignore_stealth true                          |
> | "omen"     | "ranged" | 228.75% |      | N/A   | 4321    | 1234    | "SFS Rank Target"                      | .ignore_stealth true                          |
> | "omen"     | "ranged" | 242.5%  |      | N/A   | 4321    | 1234    | "SFS Rank Target"                      | .ignore_stealth true                          |
> | "rockfall" | "ranged" | 92.5%   | 1 3  | N/A   | 4321    | 1234    | "SFS Clear Rank Perf"<br/>"SFS Stun 1" | .ignore_stealth true<br/>.starting_cooldown 1 |
> | "rockfall" | "ranged" | 98.75%  | 2 5  | N/A   | 4321    | 1234    | "SFS Clear Rank Perf"<br/>"SFS Stun 3" | .ignore_stealth true<br/>.starting_cooldown 1 |
> | "rockfall" | "ranged" | 112.5%  | 2 6  | N/A   | 4321    | 1234    | "SFS Clear Rank Perf"<br/>"SFS Stun 5" | .ignore_stealth true<br/>.starting_cooldown 1 |

`Rockfall: Stun - 120/140/160 * 1rds`

**UNSTABLE**

| .id        | .type | .atk | .dmg | .crit | .launch | .target | .effect                            | .misc                    |
| :--------- | :---- | :--- | :--- | :---- | :------ | :------ | :--------------------------------- | :----------------------- |
| "rockfall" |       |      |      |       | 4321    | @1234   | "SFSU Stun Dmg 1" "SFSU Kill Perf" | .self_target_valid false |
| "rockfall" |       |      |      |       | 4321    | @1234   | "SFSU Stun Dmg 3" "SFSU Kill Perf" | .self_target_valid false |
| "rockfall" |       |      |      |       | 4321    | @1234   | "SFSU Stun Dmg 5" "SFSU Kill Perf" | .self_target_valid false |

`Rockfall: Stun - 280/300/320 * 1rds, Health damage 18/27/36`

</details>

<details><summary>AI & ATTRIBUTES</summary>

**STABLE**

> | .id        | .chance |
> | :--------- | :------ |
> | "omen"     | 9999999 |
> | "rockfall" | 1       |
>
>***DANGER ZONE***: At first turn there be dangerous area, then rockfalls there next round which occurs repeatly. *It is stupid to be there when Stormfiend uses slam grounds*.
>
>***INSTABILITY***: When stalactite's hp become below 25%, it become unstable stalactite while clear rank.

**UNSTABLE**
>***COLLAPSE***: When unstable stalactite get initiative, it will breakdown damaging stormfiend with stun.

---

</details>

**STABLE**

> **Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/stormfiend_stalactite),
> [Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L690-L695),
> [Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L636-L643),
> [AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L999-L1020)

**UNSTABLE**

> **Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/stormfiend_stalactite_u),
> [Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/stormfiend_stalactite_u),
> [Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L648-L651),
> [AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L1022-L1031)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-823554175

## Stormvermin Halberdier

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/stormvermin_halberdier.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, MAN<br/>**INITIATIVE**: 1 per rds

> |          | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | veteran  | 20  | 13.75% | 0.1  | 7   | 70%      | 40%        | 40%       | 40%        | 45%      |
> | champion | 29  | 27.50% | 0.1  | 8   | 90%      | 60%        | 60%       | 60%        | 65%      |

</details>

<details><summary>SKILL</summary>

> | .id                  | .type   | .atk   | .dmg | .crit | .launch | .target | .effect      | .misc     |
> | :------------------- | :------ | :----- | :--- | :---- | :------ | :------ | :----------- | :-------- |
> | "sneaky_collision"   | "melee" | 78.75% | 3 5  | 6%    | 21      | 12      | "SVH Push 3" | .move 1 0 |
> | "sneaky_collision"   | "melee" | 92.5%  | 4 8  | 7%    | 21      | 12      | "SVH Push 5" | .move 1 0 |
> | "sneaky_sweep"       | "melee" | 88.75% | 5 11 | 11%   | 432     | 34      |              |           |
> | "sneaky_sweep"       | "melee" | 102.5% | 8 16 | 12%   | 432     | 34      |              |           |
> | "sneaky_transpierce" | "melee" | 88.75% | 3 5  | 16%   | 432     | ~1234   |              |           |
> | "sneaky_transpierce" | "melee" | 102.5% | 4 8  | 17%   | 432     | ~1234   |              |           |

`sneaky_collision: Push - 120/140 * 1`

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id                  | .chance |
> | :------------------- | :------ |
> | "sneaky_sweep"       | 1       |
> | "sneaky_transpierce" | 1       |
> | "sneaky_collision"   | 1       |

***Black Hunger***: Long fight(hp under 70%) make certain monsters to enter frenzy and binge on whatever they see.

***Marked Target Preference***: Marked heroes will get +2 targeting chance.

---

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/stormvermin_halberdier),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L702-L723),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L656-L670),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L1033-L1055)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-823557447

## Stormvermin Warrior

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/stormvermin_warrior.png]]

<details><summary>STAT</summary>

> **TYPE**: RAT, MAN<br/>**INITIATIVE**: 1 per rds

> |          | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | veteran  | 30  | 8.75%  | 0.33 | 1   | 70%      | 40%        | 40%       | 40%        | 45%      |
> | champion | 40  | 22.50% | 0.33 | 2   | 90%      | 60%        | 60%       | 60%        | 65%      |

</details>

<details><summary>SKILL</summary>

> | .id                  | .type   | .atk   | .dmg | .crit | .launch | .target | .effect                                                                                                   | .misc                    |
> | :------------------- | :------ | :----- | :--- | :---- | :------ | :------ | :-------------------------------------------------------------------------------------------------------- | :----------------------- |
> | "sneaky_chop_it_off" | "melee" | 78.75% | 3 7  | 6%    | 43      | 12      | "SVW Bleed 3"                                                                                             | .move 0 2                |
> | "sneaky_chop_it_off" | "melee" | 92.5%  | 5 11  | 7%    | 43      | 12      | "SVW Bleed 5"                                                                                             | .move 0 2                |
> | "sneaky_swipe"       | "melee" | 88.75% | 4 8  | 11%   | 21      | 12      | "SVW Bleed 3"                                                                                             |                          |
> | "sneaky_swipe"       | "melee" | 102.5%  | 6 12 | 12%   | 21      | 12      | "SVW Bleed 5"                                                                                             |                          |
> | "verminous_guard"    |         |        |      |       | 4321    | @4321   | "SVW Clear Guard Perf"<br/>"SVW Clear Guard"<br/>"SVW Guard"<br/>"SVW Buff Prot Perf"<br/>"SVW Pull Perf" | .self_target_valid false |
> | "verminous_guard"    |         |        |      |       | 4321    | @4321   | "SVW Clear Guard Perf"<br/>"SVW Clear Guard"<br/>"SVW Guard"<br/>"SVW Buff Prot Perf"<br/>"SVW Pull Perf" | .self_target_valid false |

`Sneaky Chop It Off: Bleed- 120/140% * 3/4 * 3rds`

`Sneaky Swipe: Bleed- 120/140% * 3/4 * 3rds`

`Verminous Guard: Buff - prot +25 * 3rds * performer, Pull - performer * 2`

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id                  | .chance | cooltime |
> | :------------------- | :------ | :------- |
> | "sneaky_chop_it_off" | 1       |          |
> | "sneaky_swipe"       | 1       |          |
> | "verminous_guard"    | 65536   | 2        |

***Black Hunger***: Long fight(hp under 70%) make certain monsters to enter frenzy and binge on whatever they see.

***Sneaky Guaudian***: Stormvermin guard the most damaged(10) unguarded(-10) one.

***Marked Target Preference***: Marked heroes will get +2 targeting chance.

---

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/stormvermin_warrior),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L725-L744),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L675-L694),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L1056-L1094)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-823557548

## Unclean Hybrid

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/unclean_hybrid.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, HUSK, ELDRITCH<br/>**INITIATIVE**: 2 per rds<br/>**SIZE**: 2

**PACKMASTER**

> |            | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 99  | 3%     | 15%  | 7   | 200%     | 80%        | 45%       | 35%        | 55%      |
> | veteran    | 149 | 11.75% | 15%  | 8   | 220%     | 100%       | 65%       | 55%        | 75%      |
> | champion   | 203 | 25.50% | 15%  | 9   | 240%     | 120%       | 85%       | 75%        | 95%      |

**SLAVE HUNTER**

> |            | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 99  | 3%     | 15%  | 7   | 200%     | 80%        | 45%       | 35%        | 55%      |
> | veteran    | 149 | 11.75% | 15%  | 8   | 220%     | 100%       | 65%       | 55%        | 75%      |
> | champion   | 203 | 25.50% | 15%  | 9   | 240%     | 120%       | 85%       | 75%        | 95%      |

</details>

<details> <summary>SKILL</summary>

**PACKMASTER**

> | .id                  | .type   | .atk    | .dmg | .crit | .launch | .target | .effect                                                                               | .misc                                                |
> | :------------------- | :------ | :------ | :--- | :---- | :------ | :------ | :------------------------------------------------------------------------------------ | :--------------------------------------------------- |
> | "crack_the_whip"     |         |         |      |       | 4321    | ~@4321  | "UH CtW Bleed PerfGrpOth 1"<br/>"UH CtW Buff DmgAtkCri"<br/>"UH CtW Buff Ignore Prot" | .self_target_valid false                             |
> | "crack_the_whip"     |         |         |      |       | 4321    | ~@4321  | "UH CtW Bleed PerfGrpOth 3"<br/>"UH CtW Buff DmgAtkCri"<br/>"UH CtW Buff Ignore Prot" | .self_target_valid false                             |
> | "crack_the_whip"     |         |         |      |       | 4321    | ~@4321  | "UH CtW Bleed PerfGrpOth 5"<br/>"UH CtW Buff DmgAtkCri"<br/>"UH CtW Buff Ignore Prot" | .self_target_valid false                             |
> | "eldritch_strike"    | "melee" | 92.5%   | 2 3  | 2%    | 4321    | 1234    | "UH ERS Stress 1"<br/>"UH ERS Bleed 1"<br/>"UH ERS Blight 1"                          | .extra_targets_count 1<br/>.extra_targets_chance 0.5 |
> | "eldritch_strike"    | "melee" | 98.75%  | 3 5  | 6%    | 4321    | 1234    | "UH ERS Stress 3"<br/>"UH ERS Bleed 3"<br/>"UH ERS Blight 3"                          | .extra_targets_count 1<br/>.extra_targets_chance 0.5 |
> | "eldritch_strike"    | "melee" | 112.5%  | 4 6  | 7%    | 4321    | 1234    | "UH ERS Stress 5"<br/>"UH ERS Bleed 5"<br/>"UH ERS Blight 5"                          | .extra_targets_count 1<br/>.extra_targets_chance 0.5 |
> | "the_hunt_begins"    |         |         |      |       | 4321    |         | "UH Summon Showcage 1"<br/>"To Unclean D"                                             |                                                      |
> | "the_hunt_begins"    |         |         |      |       | 4321    |         | "UH Summon Showcage 3"<br/>"To Unclean E"                                             |                                                      |
> | "the_hunt_begins"    |         |         |      |       | 4321    |         | "UH Summon Showcage 5"<br/>"To Unclean F"                                             |                                                      |
> | "unclean_call"       |         |         |      |       | 4321    |         | "UH UCC Summon WRM 1"                                                                 | .per_battle_limit 2                                  |
> | "unclean_call"       |         |         |      |       | 4321    |         | "UH UCC Summon WRM 3"                                                                 | .per_battle_limit 2                                  |
> | "unclean_call"       |         |         |      |       | 4321    |         | "UH UCC Summon WRM 5"                                                                 | .per_battle_limit 2                                  |
> | "whip_of_domination" | "melee" | 102.5%  | 1 1  | 2%    | 4321    | 1234    | "UH WoD Bleed 1"                                                                      |                                                      |
> | "whip_of_domination" | "melee" | 108.75% | 1 2  | 6%    | 4321    | 1234    | "UH WoD Bleed 3"                                                                      |                                                      |
> | "whip_of_domination" | "melee" | 122.5%  | 2 2  | 7%    | 4321    | 1234    | "UH WoD Bleed 5"                                                                      |                                                      |

`Crack the Whip: Bleed - performer group other * 500% * 1/1/1 * 2/2/3 rds, Buff - dmg +50% * atk +15% * crit +15% * ignore protection +50% * 2rds`

`Eldritch Strike: Stress - 7/9/10, Bleed - 100/120/140% * 2/3/4 * 3rds, Blight - 100/120/140% * 2/3/4 * 3rds`

`the Hunt Begins: Summon - unclean showcage empty A/B/C * count 1 * rank 12, Set - unclean hybrid D/E/F`

`Unclean Call: Summon - wolf rat mutated A/B/C * count 2 * rank 12`

`Whip of Domination: Bleed - 110/130/150% * 5/6/7 * 3rds`

**SLAVE HUNTER**

> | .id                      | .type   | .atk    | .dmg | .crit | .launch | .target | .effect                                                      | .misc                                                |
> | :----------------------- | :------ | :------ | :--- | :---- | :------ | :------ | :----------------------------------------------------------- | :--------------------------------------------------- |
> | "eldritch_strike"        | "melee" | 92.5%   | 2 3  | 2%    | 4321    | 1234    | "UH ERS Stress 1"<br/>"UH ERS Bleed 1"<br/>"UH ERS Blight 1" | .extra_targets_count 1<br/>.extra_targets_chance 0.5 |
> | "eldritch_strike"        | "melee" | 98.75%  | 3 5  | 6%    | 4321    | 1234    | "UH ERS Stress 3"<br/>"UH ERS Bleed 3"<br/>"UH ERS Blight 3" | .extra_targets_count 1<br/>.extra_targets_chance 0.5 |
> | "eldritch_strike"        | "melee" | 112.5%  | 4 6  | 7%    | 4321    | 1234    | "UH ERS Stress 5"<br/>"UH ERS Bleed 5"<br/>"UH ERS Blight 5" | .extra_targets_count 1<br/>.extra_targets_chance 0.5 |
> | "summon_nofurs_showcage" |         |         |      |       | 4321    |         | "UH Summon Showcage 1"                                       |                                                      |
> | "summon_nofurs_showcage" |         |         |      |       | 4321    |         | "UH Summon Showcage 3"                                       |                                                      |
> | "summon_nofurs_showcage" |         |         |      |       | 4321    |         | "UH Summon Showcage 5"                                       |                                                      |
> | "things_catcher"         | "melee" | INF     |      | N/A   | 4321    | 1234    | "UH TCT Capture"                                             | .ignore_stealth true<br/>.ignore_guard true          |
> | "things_catcher"         | "melee" | INF     |      | N/A   | 4321    | 1234    | "UH TCT Capture"                                             | .ignore_stealth true<br/>.ignore_guard true          |
> | "things_catcher"         | "melee" | INF     |      | N/A   | 4321    | 1234    | "UH TCT Capture"                                             | .ignore_stealth true<br/>.ignore_guard true          |
> | "whip_of_domination"     | "melee" | 102.5%  | 1 1  | 2%    | 4321    | 1234    | "UH WoD Bleed 1"                                             |                                                      |
> | "whip_of_domination"     | "melee" | 108.75% | 1 2  | 6%    | 4321    | 1234    | "UH WoD Bleed 3"                                             |                                                      |
> | "whip_of_domination"     | "melee" | 122.5%  | 2 2  | 7%    | 4321    | 1234    | "UH WoD Bleed 5"                                             |                                                      |

`Eldritch Strike: Stress - 7/9/10, Bleed - 100/120/140% * 2/3/4 * 3rds, Blight - 100/120/140% * 2/3/4 * 3rds`

`Summon No Furs Showcage: Summon - unclean showcage empty A/B/C * count 1 * rank 12`

`Things Catcher: Capture - capture 1 * remove from party * clearguarding * clearguarded`

`Whip of Domination: Bleed - 110/130/150% * 5/6/7 * 3rds`

</details>

<details><summary>AI & ATTRIBUTES</summary>

***PACKMASTER***: Unclean Hybrid start combat with his moulder armies, the mutated wolf rats(2). There are two chance of summon packs of mutated wolf rat of size two.

> | .id                  | .chance                  |
> | :------------------- | :----------------------- |
> | "crack_the_whip"     | 0.5 * # mutated wolf rat |
> | "eldritch_strike"    | 1                        |
> | "the_hunt_begins"    | 65536                    |
> | "unclean_call"       | 4294967295               |
> | "whip_of_domination" | 1                        |

***SHOCK COLLAR***:  Track the whip base chance is 0.5 times the number of wolf rat.

***SLAVE HUNTER***: As skilled master of capturing, he begins hunting man-thing if he's moulder armies all dead(the hunt begins; 65536). He can summon at most two no-furs showcage, then no-furs will be gathered for killing parade or another mutation thing.

> | .id                      | .chance    | cooldown |
> | :----------------------- | :--------- | :------- |
> | things_catcher           | 4294967295 | 3        |
> | "eldritch_strike"        | 3          | N/A      |
> | "summon_nofurs_showcage" | 10         | 1        |
> | "whip_of_domination"     | 2          | N/A      |

***EYE of HUNTER***: Target chance of things catcher to the marked one will be triple of than who doesnt.

---

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/unclean_hybrid),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L746-L761),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L699-L726),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L1096-L1137)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-823557687

### Wolf Rat Mutated

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/wolf_rat_mutated.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, HUSK, BEAST<br/>**INITIATIVE**: 1 per rds

> |            | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 13  | 15%    | 0%   | 8   | 10%      | 60%        | 20%       | 10%        | 10%      |
> | veteran    | 18  | 23.75% | 0%   | 9   | 30%      | 80%        | 40%       | 30%        | 30%      |
> | champion   | 25  | 37.50% | 0%   | 10  | 50%      | 100%       | 60%       | 50%        | 50%      |

</details>

<details> <summary>SKILL</summary>

> | .id              | .type   | .atk    | .dmg | .crit | .launch | .target | .effect                                    | .misc     |
> | :--------------- | :------ | :------ | :--- | :---- | :------ | :------ | :----------------------------------------- | :-------- |
> | "corrupted_claw" | "melee" | 97.5%   | 2 3  | 2%    | 4321    | 1234    | "WRM Claw Bleed 1"<br/>"WRM Claw Blight 1" | .move 0 3 |
> | "corrupted_claw" | "melee" | 103.75% | 3 4  | 6%    | 4321    | 1234    | "WRM Claw Bleed 3"<br/>"WRM Claw Blight 3" | .move 0 3 |
> | "corrupted_claw" | "melee" | 117.5%  | 4 5  | 7%    | 4321    | 1234    | "WRM Claw Bleed 5"<br/>"WRM Claw Blight 5" | .move 0 3 |
> | "corrupted_fang" | "melee" | 97.5%   | 3 7  | 2%    | 4321    | 1234    | "WRM Fang Rabid"                           | .move 0 3 |
> | "corrupted_fang" | "melee" | 103.75% | 5 9  | 6%    | 4321    | 1234    | "WRM Fang Rabid"                           | .move 0 3 |
> | "corrupted_fang" | "melee" | 117.5%  | 7 13 | 7%    | 4321    | 1234    | "WRM Fang Rabid"                           | .move 0 3 |


`Corrupted Claw: Bleed - 100/120/140% * 1/2/3 * 3rds, Blight - 100/120/140% * 1/2/3 * 3rds`

`Corrupted Fang: Disease - 20% * rabies * crit doesnt apply roll`

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id              | .chance |
> | :--------------- | :------ |
> | "corrupted_claw" | 1       |
> | "corrupted_fang" | 1       |

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/wolf_rat_mutated),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L815-L822),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L779-L785),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L1208-L1219)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-823556405

### Unclean Showcage

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/unclean_showcage_empty.png]]

<details><summary>STAT</summary>

>**TYPE**: CAGE<br/>**INITIATIVE**: 0 per rds

**EMPTY**
> |            | hp  | def | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :-- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 17  | 0%  | 0    | 0   | 300%     | 20%        | 300%      | 300%       | 300%     |
> | veteran    | 24  | 0%  | 0    | 1   | 320%     | 40%        | 320%      | 320%       | 320%     |
> | champion   | 31  | 0%  | 0    | 2   | 340%     | 60%        | 340%      | 340%       | 340%     |

**FULL**
> |            | hp  | def | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :-- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 17  | 0%  | 0    | 0   | 300%     | 20%        | 300%      | 300%       | 300%     |
> | veteran    | 24  | 0%  | 0    | 1   | 320%     | 40%        | 320%      | 320%       | 320%     |
> | champion   | 31  | 0%  | 0    | 2   | 340%     | 60%        | 340%      | 340%       | 340%     |

</details>

<details><summary>AI & ATTRIBUTES</summary>

***NO-FURS SHOWCAGE***: Damage received percent -50% when empty. Alway hit. *Empty cage has nowhere to hit.*

---
</details>

**EMPTY**
> **Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/unclean_showcage_empty),
> [Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L767-L770),
> [Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L731),
> [AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L3)

**FULL**
> **Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/unclean_showcage_full),
> [Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L772-L774),
> [Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L731),
> [AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L3)

## Warlock Engineer

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/warlock_engineer.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, UNHOLY<br/>**INITIATIVE**: 1 per rds

> |          | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | veteran  | 33  | 21.50% | 10%  | 9   | 70%      | 60%        | 20%       | 65%        | 50%      |
> | champion | 45  | 33.75% | 25%  | 10  | 90%      | 80%        | 40%       | 85%        | 70%      |

</details>

<details> <summary>SKILL</summary>

> | .id              | .type    | .atk    | .dmg  | .crit | .launch | .target | .effect                                                           | .misc                                                |
> | :--------------- | :------- | :------ | :---- | :---- | :------ | :------ | :---------------------------------------------------------------- | :--------------------------------------------------- |
> | "death_frenzy"   |          |         |       |       | 4321    | ~@1234  | "WE DTF Buff Atk Cri 3"                                           |                                                      |
> | "death_frenzy"   |          |         |       |       | 4321    | ~@1234  | "WE DTF Buff Atk Cri 5"                                           |                                                      |
> | "doom_rocket"    | "ranged" | 218.75% | 20 20 | N/A   | 4321    | ~1234   |                                                                   | .ignore_stealth true                                 |
> | "doom_rocket"    | "ranged" | 232.5%  | 30 30 | N/A   | 4321    | ~1234   |                                                                   | .ignore_stealth true                                 |
> | "to_the_dark"    | "ranged" | 98.75%  |       | N/A   | 43      | 1234    | "WE TTD Mark"<br/>"WE TTD Torch Decrease"<br/>"WE TTD Stress Dot" | .extra_targets_count 1<br/>.extra_targets_chance 0.6 |
> | "to_the_dark"    | "ranged" | 112.5%  |       | N/A   | 43      | 1234    | "WE TTD Mark"<br/>"WE TTD Torch Decrease"<br/>"WE TTD Stress Dot" | .extra_targets_count 1<br/>.extra_targets_chance 0.7 |
> | "warp_lightning" | "ranged" | 98.75%  | 5 11  | 13%   | 43      | 34      | "WE WPL Stun 3"                                                   | .can_be_riposted false                               |
> | "warp_lightning" | "ranged" | 112.5%  | 8 16  | 15%   | 43      | 34      | "WE WPL Stun 5"                                                   | .can_be_riposted false                               |
> | "zzzzap_rating"  | "melee"  | 98.75%  | 3 3   | 5%    | 21      | 12      | "WE ZRT Debuff StressRecv 3"<br/>"WE ZRT Stress"                  | .move 2 0                                            |
> | "zzzzap_rating"  | "melee"  | 112.5%  | 5 5   | 7%    | 21      | 12      | "WE ZRT Debuff StressRecv 5"<br/>"WE ZRT Stress"                  | .move 2 0                                            |

`Death Frenzy: Buff - atk +7/10% * crit +4/7% * 2rds`

`To the Dark: Mark - 2rds, Stress Dot - 3 * 3rds, Torch Decrease - 35`

`Warp Lightning: Stun - 120/140% * 1rds`

`Zzzzap Rating: Debuff - 120/140% * stress received percent +15% * 3rds, Stress - 15`

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id              | .chance    | cooldown |
> | :--------------- | :--------- | :------- |
> | "death_frenzy"   | 1          | 2        |
> | "doom_rocket"    | 4294967295 |          |
> | "to_the_dark"    | 65535      | 4        |
> | "warp_lightning" | 1          |          |
> | "zzzzap_rating"  | 1          |          |

***DOOM ROCKET***: For every (4 + # of stunned)th turns, warlock engineer declares fated doom to heroes.

***Marked Target Preference***: The marked one will get +3 base chances

***SKRYRE INGENUITY***: The most stressed one will be exporsured to the dark +3 chances, and the stuuned one won't be targeted of warp lightning. Moreover, 'To the Dark' will not target an already marked hero.

***Left Alone***: 1/1000 chance to use Death Frenzy if left alone.

---
</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/warlock_engineer),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L776-L789),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L736-L751),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L1140-L1160)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-823557895

## Warpfire Thrower

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/warpfire_thrower.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, *WARP ENGINEERED*<br/>**INITIATIVE**: 1 per rds

> |            | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 14  | 0%     | 10%  | 2   | 50%      | 50%        | 20%       | 10%        | 10%      |
> | veteran    | 20  | 8.75%  | 10%  | 3   | 70%      | 70%        | 40%       | 30%        | 30%      |
> | champion   | 29  | 22.50% | 10%  | 4   | 90%      | 90%        | 60%       | 50%        | 50%      |

</details>

<details> <summary>SKILL</summary>

> | .id                    | .type    | .atk    | .dmg  | .crit | .launch | .target | .effect                                                        | .misc                                           |
> | :--------------------- | :------- | :------ | :---- | :---- | :------ | :------ | :------------------------------------------------------------- | :---------------------------------------------- |
> | "die_die_flame_flame"  | "ranged" | 82.5%   | 5 7   | 6%    | 4321    | 1234    | "WT Blight 1"<br/>"WT Buff DmgVsMarked"<br/>"WT WSA Infection" | .can_be_riposted false                          |
> | "die_die_flame_flame"  | "ranged" | 88.75%  | 7 9  | 11%   | 4321    | 1234    | "WT Blight 3"<br/>"WT Buff DmgVsMarked"<br/>"WT WSA Infection" | .can_be_riposted false                          |
> | "die_die_flame_flame"  | "ranged" | 102.5%  | 8 12  | 12%   | 4321    | 1234    | "WT Blight 5"<br/>"WT Buff DmgVsMarked"<br/>"WT WSA Infection" | .can_be_riposted false                          |
> | "unstable_explosion_1" | "ranged" | 242.5%  | 6 6   | N/A   | 1       | ~123    | "WT Suicide Queued"<br/>"WT PerfGrpOther Damage 1"             | .can_be_riposted false<br/>.ignore_stealth true |
> | "unstable_explosion_1" | "ranged" | 248.75% | 9 9   | N/A   | 1       | ~123    | "WT Suicide Queued"<br/>"WT PerfGrpOther Damage 3"             | .can_be_riposted false<br/>.ignore_stealth true |
> | "unstable_explosion_1" | "ranged" | 262.5%  | 12 12 | N/A   | 1       | ~123    | "WT Suicide Queued"<br/>"WT PerfGrpOther Damage 5"             | .can_be_riposted false<br/>.ignore_stealth true |
> | "unstable_explosion_2" | "ranged" | 242.5%  | 6 6   | N/A   | 2       | ~12     | "WT Suicide Queued"<br/>"WT PerfGrpOther Damage 1"             | .can_be_riposted false<br/>.ignore_stealth true |
> | "unstable_explosion_2" | "ranged" | 248.75% | 9 9   | N/A   | 2       | ~12     | "WT Suicide Queued"<br/>"WT PerfGrpOther Damage 3"             | .can_be_riposted false<br/>.ignore_stealth true |
> | "unstable_explosion_2" | "ranged" | 262.5%  | 12 12 | N/A   | 2       | ~12     | "WT Suicide Queued"<br/>"WT PerfGrpOther Damage 5"             | .can_be_riposted false<br/>.ignore_stealth true |
> | "unstable_explosion_3" | "ranged" | 242.5%  | 6 6   | N/A   | 3       | 1       | "WT Suicide Queued"<br/>"WT PerfGrpOther Damage 1"             | .can_be_riposted false<br/>.ignore_stealth true |
> | "unstable_explosion_3" | "ranged" | 248.75% | 9 9   | N/A   | 3       | 1       | "WT Suicide Queued"<br/>"WT PerfGrpOther Damage 3"             | .can_be_riposted false<br/>.ignore_stealth true |
> | "unstable_explosion_3" | "ranged" | 262.5%  | 12 12 | N/A   | 3       | 1       | "WT Suicide Queued"<br/>"WT PerfGrpOther Damage 5"             | .can_be_riposted false<br/>.ignore_stealth true |
> | "unstable_explosion_4" | "ranged" | 242.5%  |       | N/A   | 4       |         | "WT Suicide Queued"<br/>"WT PerfGrpOther Damage 1"             |                                                 |
> | "unstable_explosion_4" | "ranged" | 248.75% |       | N/A   | 4       |         | "WT Suicide Queued"<br/>"WT PerfGrpOther Damage 3"             |                                                 |
> | "unstable_explosion_4" | "ranged" | 262.5%  |       | N/A   | 4       |         | "WT Suicide Queued"<br/>"WT PerfGrpOther Damage 5"             |                                                 |

`Die Die Flame Flame: - Blight - 100/120/140% * 2/3/4 * 3rds , Buff - dmg +50% * vs Marked, Disease - warp_stone_addiction_exposed * 20%`

`Unstable Explosion: Kill - performer, Health Damage - performer group other * 6/9/12 `

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id                   | .chance | .cond    |
> | :-------------------- | :------ | :------- |
> | "die_die_flame_flame" | 1       | Stable   |
> | "unstable_explosion_1 | 1       | Unstable |
> | "unstable_explosion_2 | 1       | Unstable |
> | "unstable_explosion_3 | 1       | Unstable |
> | "unstable_explosion_4 | 1       | Unstable |

***Unstability***: When poisened with hp under(90%), this unit became unstable in which he explodes himself with damage forward/behind 3 ranks.

---

</details>

**Internal Code & Files**:[Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/warpfire_thrower),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L791-L804),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L756-L764),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L1162-L1193)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-823554766

## Wolf Rat

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/wolf_rat.png]]

<details><summary>STAT</summary>

>**TYPE**: RAT, BEAST<br/>**INITIATIVE**: 1 per rds

> |            | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 11  | 15%    | 0%   | 8   | 10%      | 60%        | 20%       | 10%        | 10%      |
> | veteran    | 16  | 23.75% | 0%   | 9   | 30%      | 80%        | 40%       | 30%        | 30%      |
> | champion   | 22  | 37.50% | 0%   | 10  | 50%      | 100%       | 60%       | 50%        | 50%      |

</details>

<details> <summary>SKILL</summary>

| .id       | .type   | .atk   | .dmg | .crit | .launch | .target | .effect                     | .misc     |
| :-------- | :------ | :----- | :--- | :---- | :------ | :------ | :-------------------------- | :-------- |
| "wr_claw" | "melee" | 82.5%  | 3 7  | 2%    | 1       | 12      | .ignore_protection true     | .move 2 0 |
| "wr_claw" | "melee" | 88.75% | 5 9  | 6%    | 1       | 12      | .ignore_protection true     | .move 2 0 |
| "wr_claw" | "melee" | 102.5% | 7 13 | 7%    | 1       | 12      | .ignore_protection true     | .move 2 0 |
| "wr_fang" | "melee" | 82.5%  | 2 3  | 2%    | 432     | 34      | "WR Fang Bleed 1" "WR Fang Rabid" | .move 0 3 |
| "wr_fang" | "melee" | 88.75% | 3 4  | 6%    | 432     | 34      | "WR Fang Bleed 3" "WR Fang Rabid" | .move 0 3 |
| "wr_fang" | "melee" | 102.5% | 4 5  | 7%    | 432     | 34      | "WR Fang Bleed 5" "WR Fang Rabid" | .move 0 3 |

`Claw: Armor Piercing`

`Fang: Bleed 1/2/3 * 3rds 100/120/140%, Rabies 20%`

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id       | .chance |
> | :-------- | :------ |
> | "wr_fang" | 1       |
> | "wr_claw" | 1       |

</details>

**Internal Code & Files**: [Files](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/tree/dev/0_2_0_Skaven%20Mod%20Alpha/monsters/wolf_rat),
[Audio](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/audio/vermintide.campaign.guid_overrides.json#L806-L813),
[Effect](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/effects/vermintide.effects.darkest#L769-L774),
[AI](https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/0_2_0_Skaven%20Mod%20Alpha/raid/ai/vermintide.monster_brains.json#L1195-L1206)

**Comments & Change Log**: https://github.com/115dkk/darkest_dungeon_skaven_mod_project/issues/31#issuecomment-823556305