**Language:** **English** | [Русский](Мобы)

> [!NOTE]
> This page is a work in progress - details and tables will be expanded in future updates.

## Speed

Mob speed depends on the selected difficulty and does not change during gameplay.

| Difficulty | Speed |
| :--- | ---: |
| Dose | `x1.0(Vanilla)` |
| Spike | `x1.5` |
| Overdose | `x2` |

## Damage

Incoming damage is determined by whether an encounter matching the mod's boss condition is currently active:

| Combat State | Condition | Incoming Damage Multiplier (Overdose) | Purpose |
| :--- | :--- | :---: | ---: |
| **Exploration / regular combat** | `IsBossAlive() == false` | `2.0x` | Punishes everyday mistakes and chip damage outside of boss fights. |
| **Active boss fight** | `IsBossAlive() == true` | `1.3x` | Keeps multi-phase fights clearable without trivializing contact damage and projectiles. |

| Tier | Incoming Damage Outside Bosses | Incoming Damage From Bosses |
| :--- | :---: | ---: |
| **Dose** | `1.35x` | `1.15x` |
| **Spike** | `1.5x` | `1.2x` |
| **Overdose** | `2.0x` | `1.3x` |

* State switching happens dynamically on the exact tick a matching NPC becomes active or when the last matching NPC dies or despawns.

## Health

At the moment, regular mob health remains vanilla. Only boss health is modified.

| Difficulty | Multiplier |
| :--- | ---: |
| Dose | `x1.25` |
| Spike | `x1.5` |
| Overdose | `x1.8` |

## Projectiles

### Projectile velocity
| Difficulty | Multiplier |
| :--- | ---: |
| Dose | `x1.0(Vanilla)` |
| Spike | `1.2` |
| Overdose | `x1.35` |

## AI

There is a minor change to mob AI behavior.

| Difficulty | AI | Purpose |
| :--- | :---: | ---: |
| Dose | `Vanilla` | Default AI |
| Spike | `Vanilla` | Default AI |
| Overdose | `Overpressure` | Improved AI, dashes, and hit accuracy |
