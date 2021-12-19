- [Plague Censer Keeper](#plague-censer-keeper)
- [Plague Crawler](#plague-crawler)
- [Plague Monk Maceman](#plague-monk-maceman)
- [Plague Monk Swordsman](#plague-monk-swordsman)
- [Plague Priest](#plague-priest)

## Plague Censer Keeper

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/plague_censer_keeper.png]]

<details><summary>STAT</summary>

> **TYPE**: RAT, UNHOLY<br/>**INITIATIVE**: 1 per rds

> |            | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 12  | 0%     | 20%  | 8   | 50%      | 200%       | 20%       | 50%        | 50%      |
> | veteran    | 17  | 8.75%  | 20%  | 9   | 70%      | 220%       | 40%       | 70%        | 70%      |
> | champion   | 25  | 22.50% | 20%  | 10  | 90%      | 240%       | 60%       | 90%        | 90%      |

</details>

<details> <summary>SKILL</summary>

> | .id                  | .type    | .atk   | .dmg | .crit | .launch | .target | .effect                                      | .misc                                  |
> | :------------------- | :------- | :----- | :--- | :---- | :------ | :------ | :------------------------------------------- | :------------------------------------- |
> | "bless_of_pestilent" |          |        |      |       | 4321    | @1234   | "PCK Debuff Blight Res 1"                    | .heal 4 8<br/>.self_target_valid false |
> | "bless_of_pestilent" |          |        |      |       | 4321    | @1234   | "PCK Debuff Blight Res 3"                    | .heal 6 12<br/>.self_target_valid false |
> | "bless_of_pestilent" |          |        |      |       | 4321    | @1234   | "PCK Debuff Blight Res 5"                    | .heal 8 16<br/>.self_target_valid false |
> | "musk_of_immortal"   | "ranged" | INF    |      |       | 4321    | ~1234   | "PCK Disable Heal"                           |                                        |
> | "musk_of_immortal"   | "ranged" | INF    |      |       | 4321    | ~1234   | "PCK Disable Heal"                           |                                        |
> | "musk_of_immortal"   | "ranged" | INF    |      |       | 4321    | ~1234   | "PCK Disable Heal"                           |                                        |
> | "warpstone_incense"  | "ranged" | 82.5%  |      |       | 4321    | 1234    | "PCK Heal 1"<br/>"PCK Stress"<br/>"PCK Mark" |                                        |
> | "warpstone_incense"  | "ranged" | 88.75% |      |       | 4321    | 1234    | "PCK Heal 3"<br/>"PCK Stress"<br/>"PCK Mark" |                                        |
> | "warpstone_incense"  | "ranged" | 102.5% |      |       | 4321    | 1234    | "PCK Heal 5"<br/>"PCK Stress"<br/>"PCK Mark" |                                        |

`bless of pestilent: Debuff - 500% * poison resist -10/20/30% * 3rds * on miss true`

`musk of immortal: Debuff - 500% * disable heal * 2rds * on miss true`

`warpstone_incense: Heal - 100% * 4/6/9 * on miss true, Stress - 100% * 15, Mark 1 * 3rds`


</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id                  | .chance |
> | :------------------- | :------ |
> | "bless_of_pestilent" | 196608  |
> | "musk_of_immortal"   | 65536   |
> | "warpstone_incense"  | 1       |

***Sacred Ritual***: At first round, this unit bans heal skill of heroes(musk of immortal). It has cooltimes of 3 rounds after skill used round.

***Blgiht Chaser***: Warpstone Incense has more chance(100 times) to target who has *poetid scar* than who does not.

***Care Emergency***: Bless of Pestilent targets the more damaged which used when there are monsters whose health point less than 50%.

---

</details>

## Plague Crawler

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/plague_crawler.png]]

<details><summary>STAT</summary>

> **TYPE**: RAT, UNHOLY<br/>**INITIATIVE**: 1 per rds

> |            | hp  | def | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :-- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 55  | 0%  | 0%   | 5   | 50%      | 10%        | 10%       | 10%        | 50%      |
> | veteran    | 55  | 0%  | 0%   | 6   | 70%      | 30%        | 30%       | 30%        | 70%      |
> | champion   | 55  | 0%  | 0%   | 7   | 90%      | 50%        | 50%       | 50%        | 90%      |

</details>

<details> <summary>SKILL</summary>

> | .id                   | .type    | .atk   | .dmg | .crit | .launch | .target | .effect                                                                     | .misc                |
> | :-------------------- | :------- | :----- | :--- | :---- | :------ | :------ | :-------------------------------------------------------------------------- | :------------------- |
> | "death_march"         | "ranged" | 92.5%  | 1 1  | 2%    | 4321    | 1234    | "PC DM Blight 1"<br/>"PC DM Stress 1"                                       | .move 0 1            |
> | "death_march"         | "ranged" | 98.75% | 1 1  | 6%    | 4321    | 1234    | "PC DM Blight 3"<br/>"PC DM Stress 3"                                       | .move 0 1            |
> | "death_march"         | "ranged" | 112.5% | 1 1  | 7%    | 4321    | 1234    | "PC DM Blight 5"<br/>"PC DM Stress 5"                                       | .move 0 1            |
> | "spilled_out"         | "ranged" | 82.5%  | 1 1  | 2%    | 1       | ~1234   | "PC SO Disease"<br/>"PC SO Blight 1"<br/>"PC SO Stress"<br/>"PC HpDmg Perf" | .ignore_stealth true |
> | "spilled_out"         | "ranged" | 88.75% | 1 1  | 6%    | 1       | ~1234   | "PC SO Disease"<br/>"PC SO Blight 3"<br/>"PC SO Stress"<br/>"PC HpDmg Perf" | .ignore_stealth true |
> | "spilled_out"         | "ranged" | 102.5% | 1 1  | 7%    | 1       | ~1234   | "PC SO Disease"<br/>"PC SO Blight 5"<br/>"PC SO Stress"<br/>"PC HpDmg Perf" | .ignore_stealth true |
> | "danger_as_march_rat" | "melee"  | 82.5%  | 1 1  | 2%    | 4321    | 1234    | "PC DMR Blight Perf 1"<br/>"PC DMR Blight 1"<br/>"PC DMR Stress 1"          |                      |
> | "danger_as_march_rat" | "melee"  | 88.75% | 1 1  | 6%    | 4321    | 1234    | "PC DMR Blight Perf 3"<br/>"PC DMR Blight 3"<br/>"PC DMR Stress 3"          |                      |
> | "danger_as_march_rat" | "melee"  | 102.5% | 1 1  | 7%    | 4321    | 1234    | "PC DMR Blight Perf 5"<br/>"PC DMR Blight 5"<br/>"PC DMR Stress 5"          |                      |

`Death March: Blight - 100/120/140% * 2/3/4 * 3rds, Stress - 100% * 6/7/8`

`Spilled Out: Disease - 33% * any, Blight - 100/120/140% * 2/3/4 * 3rds, Stress - 100% * 15, Health Damage - performer * 100`

`Danger as March Rat(riposte, on spawn): Blight Performer - 300% * 7/5/3 * 3rds, Blight - 100/120/140% * 2/3/4 * 3rds, Stress - 100% * 6/7/8`

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id           | .chance |
> | :------------ | :------ |
> | "death_march" | 1       |
> | "spilled_out" | 65536   |

***Danger As a March Rat***: This unit spawned with riposte which dangers not only attacker, but itself. *The Marching Rat will be much the most interesting, and perhaps as this is May it won't be raving mad – at least not so mad as it was in March.*

***Time Kamikaze***: When this unit arrives in first rank & it has spent 4 initiatives in Veteran or lower / 3 in Champion not counting a stunned turn, this unit will kamikaze! unless stunned.

---

</details>

## Plague Monk Maceman

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/plague_monk_maceman.png]]

<details><summary>STAT</summary>

> **TYPE**: RAT, MAN<br/>**INITIATIVE**: 1 per rds

> |            | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 12  | 0%     | 50%  | 5   | 45%      | 10%        | 10%       | 200%       | 30%      |
> | veteran    | 17  | 8.75%  | 50%  | 6   | 65%      | 30%        | 30%       | 220%       | 50%      |
> | champion   | 25  | 22.50% | 50%  | 7   | 85%      | 50%        | 50%       | 240%       | 70%      |

</details>

<details> <summary>SKILL</summary>

> | .id                 | .type   | .atk   | .dmg | .crit | .launch | .target | .effect                                                      | .misc               |
> | :------------------ | :------ | :----- | :--- | :---- | :------ | :------ | :----------------------------------------------------------- | :------------------ |
> | "hymn_of_vengeance" |         |        |      |       | 4321    |         | "PMM HoV Riposte"                                            | .per_battle_limit 1 |
> | "hymn_of_vengeance" |         |        |      |       | 4321    |         | "PMM HoV Riposte"                                            | .per_battle_limit 1 |
> | "hymn_of_vengeance" |         |        |      |       | 4321    |         | "PMM HoV Riposte"                                            | .per_battle_limit 1 |
> | "rusty_blow"        | "melee" | 82.5%  | 1 1  | 6%    | 4321    | 1234    | "PMM RB Blight 1"<br/>"PMM RB Stun 1"<br/>"PMM RB Actor Dot" |                     |
> | "rusty_blow"        | "melee" | 88.75% | 1 2  | 11%   | 4321    | 1234    | "PMM RB Blight 3"<br/>"PMM RB Stun 3"<br/>"PMM RB Actor Dot" |                     |
> | "rusty_blow"        | "melee" | 102.5% | 1 3  | 12%   | 4321    | 1234    | "PMM RB Blight 5"<br/>"PMM RB Stun 5"<br/>"PMM RB Actor Dot" |                     |
> | "riposte"           | "melee" | 82.5%  | 1 1  | 2%    | 4321    | 1234    | "PMM Riposte Blight 1"                                       |                     |
> | "riposte"           | "melee" | 88.75% | 1 1  | 6%    | 4321    | 1234    | "PMM Riposte Blight 3"                                       |                     |
> | "riposte"           | "melee" | 102.5% | 1 1  | 7%    | 4321    | 1234    | "PMM Riposte Blight 5"                                       |                     |

`Hymn of Vengeance: Riposte - [Blight - 100/120/140% * 4/6/8 * 1rds] * hit chance add 100% * miss chance add 100%`

`Rusty Blow: Blight - 100/120/140% * 2/3/4 * 3rds, Stun - 100/120/140% * 1rds`

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id                 | .chance |
> | :------------------ | :------ |
> | "hymn_of_vengeance" | 1       |
> | "rusty_blow"        | 1       |

***MUSICIAN***: At first round, this unit sings vengenful hymn(Blight - 100/120/140% * 4/6/8 on ripsote).

***Scar Maker***: Rusty Blow leaves scar on target(actor dot - *poetid scar*).

***Contined Hunting***: The least poison resistant and marked target get more targeting chance +3/+3 respectively(1 for random chance).

***Avenger***: On death, he uses Rusty Blow.

---

</details>

## Plague Monk Swordsman

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/plague_monk_swordsman.png]]

<details><summary>STAT</summary>

> **TYPE**: RAT, MAN<br/>**INITIATIVE**: 1 per rds

> |            | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 12  | 0%     | 50%  | 5   | 45%      | 10%        | 10%       | 200%       | 30%      |
> | veteran    | 17  | 8.75%  | 50%  | 6   | 65%      | 30%        | 30%       | 220%       | 50%      |
> | champion   | 25  | 22.50% | 50%  | 7   | 85%      | 50%        | 50%       | 240%       | 70%      |

</details>

<details><summary>SKILL</summary>

> | .id                 | .type   | .atk   | .dmg | .crit | .launch | .target | .effect                                                             | .misc               |
> | :------------------ | :------ | :----- | :--- | :---- | :------ | :------ | :------------------------------------------------------------------ | :------------------ |
> | "hymn_of_vengeance" |         |        |      |       | 4321    |         | "PMS HoV Riposte"                                                   | .per_battle_limit 1 |
> | "hymn_of_vengeance" |         |        |      |       | 4321    |         | "PMS HoV Riposte"                                                   | .per_battle_limit 1 |
> | "hymn_of_vengeance" |         |        |      |       | 4321    |         | "PMS HoV Riposte"                                                   | .per_battle_limit 1 |
> | "rusty_slice"       | "melee" | 82.5%  | 3 5  | 6%    | 4321    | 1234    | "PMS RS Blight 1"<br/>"PMS RS Black Plague"<br/> "PMS RS Actor Dot" |                     |
> | "rusty_slice"       | "melee" | 88.75% | 3 7  | 11%   | 4321    | 1234    | "PMS RS Blight 3"<br/>"PMS RS Black Plague"<br/> "PMS RS Actor Dot" |                     |
> | "rusty_slice"       | "melee" | 102.5% | 5 11 | 12%   | 4321    | 1234    | "PMS RS Blight 5"<br/>"PMS RS Black Plague"<br/> "PMS RS Actor Dot" |                     |
> | "riposte"           | "melee" | 82.5%  | 1 1  | 2%    | 4321    | 1234    | "PMS Riposte Blight 1"                                              |                     |
> | "riposte"           | "melee" | 88.75% | 1 1  | 6%    | 4321    | 1234    | "PMS Riposte Blight 3"                                              |                     |
> | "riposte"           | "melee" | 102.5% | 1 1  | 7%    | 4321    | 1234    | "PMS Riposte Blight 5"                                              |                     |

`Hymn of Vengeance: Riposte - [Blight - 100/120/140% * 4/6/8 * 1rds] * hit chance add 100% * miss chance add 100%`

`Rusty Slice: Blight - 100/120/140% * 2/3/4 * 3rds, Disease - 12% * the black plague, Actor Dot - 1000% * poetid scar`

</details>

<details><summary>AI & ATTRIBUTES</summary>

> | .id                 | .chance |
> | :------------------ | :------ |
> | "hymn_of_vengeance" | 1       |
> | "rusty_slice"       | 1       |

***MUSICIAN***: At first round, this unit sings vengenful hymn(Blight - 100/120/140% * 4/6/8 on ripsote).

***Scar Maker***: Rusty Slice leaves scar on target(actor dot - *poetid scar*).

***Contined Hunting***: The least poison resistant and marked target get more targeting chance +3/+3 respectively(1 for random chance).

***Avenger***: On death, he uses rusty slice.

---

</details>

## Plague Priest

[[https://github.com/115dkk/darkest_dungeon_skaven_mod_project/blob/dev/wiki/image/plague_priest.png]]

<details><summary>STAT</summary>

> **TYPE**: RAT, MAN, UNHOLY<br/>**INITIATIVE**: 2/1 per rds at devoting and sacrifice phase resp.

**DEVOTING**
> |            | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 200 | 0%     | 10%  | 0   | 225%     | 20%        | 20%       | 40%        | 50%      |
> | veteran    | 320 | 8.75%  | 10%  | 1   | 245%     | 40%        | 40%       | 60%        | 70%      |
> | champion   | 400 | 22.50% | 10%  | 2   | 265%     | 60%        | 60%       | 80%        | 90%      |

**SACRIFICE**
> |            | hp  | def    | prot | spd | stun_res | poison_res | bleed_res | debuff_res | move_res |
> | :--------- | :-- | :----- | :--- | :-- | :------- | :--------- | :-------- | :--------- | :------- |
> | apprentice | 100 | 0%     | 0%   | 0   | 245%     | 245%       | 245%      | 40%        | 50%      |
> | veteran    | 160 | 8.75%  | 0%   | 1   | 265%     | 265%       | 265%      | 60%        | 70%      |
> | champion   | 200 | 22.50% | 0%   | 2   | 285%     | 285%       | 285%      | 80%        | 95%      |

</details>

<details><summary>SKILL</summary>

> | .id                  | .type    | .atk    | .dmg  | .crit | .launch | .target | .effect                                                                           | .misc |
> | :------------------- | :------- | :------ | :---- | :---- | :------ | :------ | :-------------------------------------------------------------------------------- | :---- |
> | "book_of_woes"       |          | INF     |       |       | 4321    | ~1234   | "PP BoW Remove Vamp"<br/>"PP BoW Disease YF"<br/>"PP BOW Cure Perf"<br/>"To PP D" |       |
> | "book_of_woes"       |          | INF     |       |       | 4321    | ~1234   | "PP BoW Remove Vamp"<br/>"PP BoW Disease YF"<br/>"PP BOW Cure Perf"<br/>"To PP E" |       |
> | "book_of_woes"       |          | INF     |       |       | 4321    | ~1234   | "PP BoW Remove Vamp"<br/>"PP BoW Disease YF"<br/>"PP BOW Cure Perf"<br/>"To PP F" |       |
> | "corrupting_frail"   | "melee"  | 102.5%  | 6 10  | 6%    | 4321    | 1234    | "PP CF Blight 1"<br/>"PP Debuff DisRes"<br/>"PP CF Stress"<br/>"PP Debuff HEALRECV Self"                        |       |
> | "corrupting_frail"   | "melee"  | 108.75% | 7 13  | 11%   | 4321    | 1234    | "PP CF Blight 3"<br/>"PP Debuff DisRes"<br/>"PP CF Stress"<br/>"PP Debuff HEALRECV Self"                        |       |
> | "corrupting_frail"   | "melee"  | 122.5%  | 10 20 | 12%   | 4321    | 1234    | "PP CF Blight 5"<br/>"PP Debuff DisRes"<br/>"PP CF Stress"                        |       |
> | "pestilent_rallying" |          | 102.5%  |       |       | 4321    | ~1234   | "PP PR Stress 1"<br/>"PP PR Summon 1"                                             |       |
> | "pestilent_rallying" |          | 108.75% |       |       | 4321    | ~1234   | "PP PR Stress 3"<br/>"PP PR Summon 3"                                             |       |
> | "pestilent_rallying" |          | 122.5%  |       |       | 4321    | ~1234   | "PP PR Stress 5"<br/>"PP PR Summon 5"                                             |       |
> | "poisonous_fumes"    | "ranged" | 102.5%  | 3 3   | 6%    | 4321    | ~1234   | "PP PH1 PF Blight 1"<br/>"PP Debuff DisRes"                                       |       |
> | "poisonous_fumes"    | "ranged" | 108.75% | 4 4   | 11%   | 4321    | ~1234   | "PP PH1 PF Blight 3"<br/>"PP Debuff DisRes"                                       |       |
> | "poisonous_fumes"    | "ranged" | 122.5%  | 5 5   | 12%   | 4321    | ~1234   | "PP PH1 PF Blight 5"<br/>"PP Debuff DisRes"                                       |       |

`Book of Woes: Remove Vampire, Disease - vmt yellow skull fever, Cure - performer. Only uses once HP below 75%`

`Corrupting Frail: Poison - 100/120/140% * 3/4/5 * 3rds, Debuff - 500% * disease resistance -10%, Stress 10`

`Pestilent Rallying: Stress 7/9/9, Summon - pestilent monsters`

> |            | Plague Censer Keeper | Plague Crawler | Plague Monk Maceman | Plague Monk Swordsman |
> | :--------- | :------------------- | :------------- | :------------------ | :-------------------- |
> | apprentice | 1                    | 1              | 1                   | 1                     |
> | veteran    | 1                    | 1              | 1                   | 1                     |
> | champion   | 1                    | 1              | 1                   | 1                     |

`Poisonous Fumes: Poison - 100/120/140% * 3/4/5 * 3rds, Debuff - 500% * disease resistance -10%`

> | .id               | .type    | .atk    | .dmg | .crit | .launch | .target | .effect                                          | .misc |
> | :---------------- | :------- | :------ | :--- | :---- | :------ | :------ | :----------------------------------------------- | :---- |
> | "poisonous_fumes" | "ranged" | 102.5%  |      | 6%    | 4321    | ~12     | "PP PH2 PF Blight 1"<br/> "PP PF Debuff HealP 1" |       |
> | "poisonous_fumes" | "ranged" | 108.75% |      | 11%   | 4321    | ~12     | "PP PH2 PF Blight 3"<br/> "PP PF Debuff HealP 3" |       |
> | "poisonous_fumes" | "ranged" | 122.5%  |      | 12%   | 4321    | ~12     | "PP PH2 PF Blight 5"<br/> "PP PF Debuff HealP 5" |       |

`Poisonous Fumes: Poison - 100/120/140% * 1/2/3 * 3rds, Debuff - 500% * heal received percent -20/20/25%`

</details>

<details><summary>AI & ATTRIBUTES</summary>

**DEVOTING**

> | .id                  | .chance | # of amonsters |
> | :------------------- | :------ | :------------- |
> | "corrupting_frail"   | 1       |                |
> | "pestilent_rallying" | 8       |                |
> | "pestilent_rallying" | -7      | 2              |
> | "pestilent_rallying" | -1      | 3              |
> | "poisonous_fumes"    | 1       |                |

***Blessings of the Horned Rat***: While this unit devoting to the great horned one, each hit by heroes will heal this unit 30/45/60. However, due to his disintegrating flesh, he will received -10% healing received debuff per each initiative.

**SACRIFICE**

***Aura of Pestilence***: A malignant magic from the book of woes debuffs heroes dmg by -100/150/150%.

---

</details>
