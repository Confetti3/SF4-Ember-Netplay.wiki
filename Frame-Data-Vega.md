![Vega frame data](images/banner-Frame-Data-Vega.svg)

Frames at 60 per second, against a standing opponent at point blank. **°** also measured in the game · **KD** knocks down · Total, Hitstun and Blockstun (counted from the first active frame) are at the right end.

<details><summary>Key: every mark and note</summary>

| Mark | Meaning |
|---|---|
| ° | also measured in the game |
| KD | on hit: knocks down |
| `2(6)2` | active: 2 frames, a 6-frame gap, 2 frames |
| `2(6)×4 2` | active: 2 frames and a 6-frame gap, four times, then 2 frames |
| N hits ⁽ᵗ⁾ | active: too long for the table; the full timing is under the table |
| **Proj** | projectile; recovery counts from the throw |
| **Air** | air move; on hit and on block depend on the height, so mostly none given; Recovery is the landing recovery |
| **Whiffs cr.** | misses a crouching opponent; on block is against standing guard |
| **No hit** | did not hit a standing opponent up close, so no hit numbers |
| **No block** | never blocked in our runs, so no block numbers |
| **Cinematic** | cinematic not simulated yet; only startup and invincibility |
| **Inv** | invincible on these frames |
| **Land** | landing recovery frames |

</details>

## Normals

| Move | Startup | Active | Recovery | On hit | On block | Notes | Total | Hitstun | Blockstun |
|---|---:|---:|---:|---:|---:|---|---:|---:|---:|
| Close LP<br>`cl.LP` | 4 | 2 | 10 | +2° | -1° |  | 15 | 14 | 11 |
| Far LP<br>`far.LP` | 4 | 2 | 10 | +2° | -1 | Whiffs cr. | 15 | 14 | 11 |
| Close LK<br>`cl.LK` | 4 | 2 | 10 | +2° | -1° |  | 15 | 14 | 11 |
| Far LK<br>`far.LK` | 5 | 2 | 7 | +5° | +2° |  | 13 | 14 | 11 |
| Close MP<br>`cl.MP` | 7 | 2 | 13 | +2° | -1° |  | 21 | 17 | 14 |
| Far MP<br>`far.MP` | 7 | 2 | 14 | +1° | -2 | Whiffs cr. | 22 | 17 | 14 |
| Close MK<br>`cl.MK` | 5 | 2 | 10 | +5° | +2° |  | 16 | 17 | 14 |
| Far MK<br>`far.MK` | 8 | 2 | 15 | 0° | -3° |  | 24 | 17 | 14 |
| Close HP<br>`cl.HP` | 9 | 3(7)3 | 14 | +5° | +1° |  | 35 | 22 | 18 |
| Far HP<br>`far.HP` | 8 | 3 | 23 | -4° | -8° |  | 33 | 22 | 18 |
| Close HK<br>`cl.HK` | 4 | 4 | 23 | -2° | -7 | Whiffs cr. | 30 | 23 | 18 |
| Far HK<br>`far.HK` | 4 | 4 | 23 | -2° | -7 | Whiffs cr. | 30 | 23 | 18 |
| Crouch LP<br>`cr.LP` | 4 | 2 | 8 | +4° | +1° |  | 13 | 14 | 11 |
| Crouch LK<br>`cr.LK` | 4 | 2 | 9 | +3° | 0° |  | 14 | 14 | 11 |
| Crouch MP<br>`cr.MP` | 4 | 2 | 16 | -1° | -4° |  | 21 | 17 | 14 |
| Crouch MK<br>`cr.MK` | 6 | 3 | 9 | +5° | +2° |  | 17 | 17 | 14 |
| Crouch HP<br>`cr.HP` | 5 | 4 | 25 | -6° | -11 | Whiffs cr. | 33 | 23 | 18 |
| Crouch HK<br>`cr.HK` | 8 | 13 | 17 | KD | -12° |  | 37 | - | 18 |
| Neutral Jump LP<br>`nj.LP` | 6 | 5 | 5 | - | - | Air · No hit | - | - | - |
| Neutral Jump LK<br>`nj.LK` | 6 | 9 | 5 | - | - | Air · No hit | - | - | - |
| Neutral Jump MP<br>`nj.MP` | 5 | 3 | 5 | - | - | Air · No hit | - | - | - |
| Neutral Jump MK<br>`nj.MK` | 6 | 7 | 5 | - | - | Air · No hit | - | - | - |
| Neutral Jump HP<br>`nj.HP` | 6 | 2 | 5 | - | - | Air · No hit | - | - | - |
| Neutral Jump HK<br>`nj.HK` | 4 | 5 | 5 | -16 | -19 | Air · Whiffs cr. | - | 19 | 16 |
| Angled Jump LP<br>`j.LP` | 5 | 5 | 5 | - | - | Air · No hit | - | - | - |
| Angled Jump LK<br>`j.LK` | 6 | 7 | 5 | - | - | Air · No hit | - | - | - |
| Angled Jump MP<br>`j.MP` | 5 | 5 | 5 | - | - | Air · No hit | - | - | - |
| Angled Jump MK<br>`j.MK` | 6 | 6 | 5 | - | - | Air · No hit | - | - | - |
| Angled Jump HP<br>`j.HP` | 5 | 4 | 5 | -15 | -18 | Air · Whiffs cr. | - | 19 | 16 |
| Angled Jump HK<br>`j.HK` | 6 | 6 | 6 | - | - | Air · No hit | - | - | - |

## Command normals

| Move | Startup | Active | Recovery | On hit | On block | Notes | Total | Hitstun | Blockstun |
|---|---:|---:|---:|---:|---:|---|---:|---:|---:|
| Piece of Mercury<br>`3+MK` | 20 | 3 | 13 | 0° | -4 | Whiffs cr. | 35 | 16 | 12 |
| Cosmic Heel<br>`3+HK` | 14 | 5 | 14 | KD | -3° |  | 32 | - | 16 |
| Back Slash<br>`5+PPP` | - | - | - | - | - | No hit · Inv 1-57 full | 65 | - | - |
| Short Back Slash<br>`5+KKK` | - | - | - | - | - | No hit · Inv 1-32 full | 42 | - | - |

## Throws

| Move | Startup | Active | Recovery | On hit | On block | Notes | Total | Hitstun | Blockstun |
|---|---:|---:|---:|---:|---:|---|---:|---:|---:|
| Rainbow Suplex<br>`5+LP+LK` | 3 | 2 | 20 | - | - |  | 24 | - | - |
| Crescent Line<br>`4+LP+LK` | 3 | 2 | 20 | - | - |  | 24 | - | - |

## Specials

| Move | Startup | Active | Recovery | On hit | On block | Notes | Total | Hitstun | Blockstun |
|---|---:|---:|---:|---:|---:|---|---:|---:|---:|
| Remove Claw<br>`623+P` | - | - | - | - | - | No hit | 40 | - | - |
| EX Remove Claw<br>`623+PP` | - | - | - | - | - | No hit | 40 | - | - |
| Rolling Crystal Flash LP<br>`[4]6+LP` | 9 | 9(7)4 | 22 | +2 | -2 |  | 50 | 28 | 24 |
| Rolling Crystal Flash MP<br>`[4]6+MP` | 16 | 9(5)8(5)8(6)4 | 22 | +2 | -2 |  | 82 | 28 | 24 |
| Rolling Crystal Flash HP<br>`[4]6+HP` | 20 | 5 hits ⁽ᵗ⁾ | 22 | +2 | -2 |  | 100 | 28 | 24 |
| EX Rolling Crystal Flash<br>`[4]6+PP` | 20 | 5 hits ⁽ᵗ⁾ | 20 | +4 | 0 | Inv 1-78 projectile | 98 | 28 | 24 |
| Scarlet Terror LK<br>`[1]6+LK` | 7 | 10 | 23 | KD | -12 | Whiffs cr. · Inv 1-16 throw | 39 | - | 21 |
| Scarlet Terror MK<br>`[1]6+MK` | 7 | 10 | 23 | KD | -12 | Whiffs cr. · Inv 1-16 throw · Land 13 | 39 | - | 21 |
| Scarlet Terror HK<br>`[1]6+HK` | 4 | 13 | 23 | KD | -15 | Inv 1-16 throw · Land 10 | 39 | - | 21 |
| EX Scarlet Terror<br>`[1]6+KK` | 4 | 13 | 23 | KD | -15 | Inv 1-4 throw+projectile · Land 10 | 39 | - | 21 |
| Sky High Claw LP<br>`[2]8+LP` | - | - | - | - | - | No hit | - | - | - |
| Sky High Claw MP<br>`[2]8+MP` | - | - | - | - | - | No hit | - | - | - |
| Sky High Claw HP<br>`[2]8+HP` | - | - | - | - | - | No hit | - | - | - |
| EX Sky High Claw<br>`[2]8+PP` | - | - | - | - | - | No hit | - | - | - |
| Sky High Claw LK<br>`[2]8+LK` | - | - | - | - | - | No hit | - | - | - |
| Sky High Claw MK<br>`[2]8+MK` | - | - | - | - | - | No hit | - | - | - |
| Sky High Claw HK<br>`[2]8+HK` | - | - | - | - | - | No hit | - | - | - |
| EX Flying Barcelona Attack<br>`[2]8+KK` | 9 | 181 | - | - | - | No hit | - | - | - |

Full active timing ⁽ᵗ⁾:

- Rolling Crystal Flash HP `[4]6+HP`: `9(5)8(5)9(5)8(6)4`
- EX Rolling Crystal Flash `[4]6+PP`: `9(5)8(5)9(5)8(6)4`

## Super

| Move | Startup | Active | Recovery | On hit | On block | Notes | Total | Hitstun | Blockstun |
|---|---:|---:|---:|---:|---:|---|---:|---:|---:|
| Flying Barcelona Special<br>`[1]319+LK` | 9 | 179 | - | - | - | No hit | - | - | - |
| Flying Barcelona Special<br>`[1]319+MK` | 9 | 179 | - | - | - | No hit | - | - | - |
| Flying Barcelona Special<br>`[1]319+HK` | 9 | 179 | - | - | - | No hit | - | - | - |

## Ultra 1

| Move | Startup | Active | Recovery | On hit | On block | Notes | Total | Hitstun | Blockstun |
|---|---:|---:|---:|---:|---:|---|---:|---:|---:|
| Bloody High Claw<br>`[1]319+KKK` | 8 | 1 | - | - | - | No hit · Cinematic · Inv 1-187 throw+projectile | - | - | - |

## Ultra 2

| Move | Startup | Active | Recovery | On hit | On block | Notes | Total | Hitstun | Blockstun |
|---|---:|---:|---:|---:|---:|---|---:|---:|---:|
| Splendid Claw<br>`[1]646+KKK` | 0+7 | 15 | 39 | - | -36° | No hit · Cinematic · Inv 1-12 full | 60 | - | 18 |

## Other

| Move | Startup | Active | Recovery | On hit | On block | Notes | Total | Hitstun | Blockstun |
|---|---:|---:|---:|---:|---:|---|---:|---:|---:|
| Focus Attack (held)<br>`5+MP+MK` | 21 | 2 | 35 | -21 | -21 |  | 57 | 16 | 16 |
| Focus Attack (released early)<br>`5]MP+MK[` | 11 | 2 | 35 | -21 | -21 |  | 47 | 16 | 16 |
| Taunt<br>`5+HP+HK` | - | - | - | - | - |  | 45 | - | - |

## Where SuperCombo differs

<details><summary>Ember vs SuperCombo wiki: 8 different</summary>

Our number comes from the game files and was checked in the game where marked above.

| Move | Field | Ember | SuperCombo |
|---|---|---:|---:|
| Rolling Crystal Flash LP | On hit | +2 | 6 |
| Rolling Crystal Flash LP | On block | -2 | 3 |
| Rolling Crystal Flash MP | On hit | +2 | 8 |
| Rolling Crystal Flash MP | On block | -2 | 5 |
| Rolling Crystal Flash HP | On hit | +2 | 8 |
| Rolling Crystal Flash HP | On block | -2 | 5 |
| EX Rolling Crystal Flash | On hit | +4 | 8 |
| EX Rolling Crystal Flash | On block | 0 | 5 |

</details>

---
Generated 2026-10-21 from the game's own files by Ember's battle simulator (build 7fb87b073a73). Do not edit this page: it is rebuilt from the data.
