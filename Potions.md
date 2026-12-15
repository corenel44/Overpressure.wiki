**Language:** **English** | [Русский](Зелья)

Yes, potions also got their own difficulty tweaks. Three mechanics that make life harder were added to the mod, tied to regular potions and healing potions.

## All Potions

Potion poisoning (overdose) was added on **Overdose**. Drinking a certain number of potions kills the character instantly.

| Difficulty | Amount |
|---|---|
| Overdose | 5 |
| Spike | ∞ |
| Dose | ∞ |

---

## List of potions with the overdose mechanic

| Potion | ItemID |
|---|---|
| Obsidian Skin Potion | ItemID.ObsidianSkinPotion |
| Regeneration Potion | ItemID.RegenerationPotion |
| Swiftness Potion | ItemID.SwiftnessPotion |
| Gills Potion | ItemID.GillsPotion |
| Ironskin Potion | ItemID.IronskinPotion |
| Mana Regeneration Potion | ItemID.ManaRegenerationPotion |
| Magic Power Potion | ItemID.MagicPowerPotion |
| Featherfall Potion | ItemID.FeatherfallPotion |
| Spelunker Potion | ItemID.SpelunkerPotion |
| Invisibility Potion | ItemID.InvisibilityPotion |
| Shine Potion | ItemID.ShinePotion |
| Night Owl Potion | ItemID.NightOwlPotion |
| Battle Potion | ItemID.BattlePotion |
| Thorns Potion | ItemID.ThornsPotion |
| Water Walking Potion | ItemID.WaterWalkingPotion |
| Archery Potion | ItemID.ArcheryPotion |
| Hunter Potion | ItemID.HunterPotion |
| Gravitation Potion | ItemID.GravitationPotion |
| Mining Potion | ItemID.MiningPotion |
| Heartreach Potion | ItemID.HeartreachPotion |
| Calm Potion | ItemID.CalmPotion |
| Builder Potion | ItemID.BuilderPotion |
| Titan Potion | ItemID.TitanPotion |
| Flipper Potion | ItemID.FlipperPotion |
| Summoning Potion | ItemID.SummoningPotion |
| Dangersense Potion | ItemID.TrapsightPotion |
| Ammo Reservation Potion | ItemID.AmmoReservationPotion |
| Lifeforce Potion | ItemID.LifeforcePotion |
| Endurance Potion | ItemID.EndurancePotion |
| Rage Potion | ItemID.RagePotion |
| Inferno Potion | ItemID.InfernoPotion |
| Wrath Potion | ItemID.WrathPotion |
| Fishing Potion | ItemID.FishingPotion |
| Sonar Potion | ItemID.SonarPotion |
| Crate Potion | ItemID.CratePotion |
| Warmth Potion | ItemID.WarmthPotion |
| Biome Sight Potion | ItemID.BiomeSightPotion |

## Healing Potions

1. The healing multiplier is reduced while a boss is alive depending on the difficulty. Without a boss, values return to normal.

| Difficulty | Multiplier |
|---|---|
| Overdose | 0.55f |
| Spike | 0.70f |
| Dose | 0.85f |

---

2. While a boss is alive, extra time is added to the base duration of Potion Sickness depending on the difficulty.

| Difficulty | Extra Time (in ticks) |
|---|---|
| Overdose | 1800(30s) |
| Spike | 900(15s) |
| Dose | 0 |

---

Together, these penalties make healing potions **unusable** during combat, forcing you to look for other ways to survive without the Nurse.
