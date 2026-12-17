# Vehicle Change Keys

This file lists every change key that does something on a **vehicle** actor. You can add these keys on the vehicle
sheet's **Changes** tab. They also work on the vehicle's **Modes** (active effects) and on these items, except where a
key says otherwise:

* installed systems and weapon emplacements (uninstalled systems are ignored)
* templates in the Systems tab's Templates list (a template applied to one of the vehicle's items affects only that item)
* the vehicle's traits, including its size trait

Each change has a **Key**, a **Mode**, a **Priority** and a **Value**.

* **Numeric (summed) keys** follow the Mode: `Add` (the default) adds the value, `Override` replaces the total,
  `Multiply` multiplies it, and `Upgrade`/`Downgrade` take the higher/lower value. Priority sets the order
  changes are applied in.
* **Setting keys** (the vehicle summary fields) ignore the Mode. The last matching change wins, and Modes are
  applied after the Changes tab, so a Mode can temporarily replace a Changes-tab value.
* **List keys** (like `skillBonus`) collect every matching change. The Mode is ignored.

---

## Skills

Vehicle skills: `Pilot (Pilot)`, `Initiative (Pilot)`, `Stealth (Pilot)`, `Deception (Pilot)`, `Pilot (Copilot)`,
`Use Computer (Commander)`, `Knowledge (Tactics) (Commander)`, `Mechanics (System Operator)`,
`Use Computer (System Operator)`, `Mechanics (Engineer)`.

Hover over a skill total on the sheet to see which bonuses went into it.

| Key | Type | Value format | Effect |
|---|---|---|---|
| `skillBonus` | list | `<target>:<number>` | Adds the number to every vehicle skill that matches the target. See targets below. |
| `initiativeBonus` | numeric | number | Adds to `Initiative (Pilot)`. Initiative rolls for the vehicle use this skill. |
| `skillAttribute` | list | `<full skill name>:<attribute>` | Lets the skill use another attribute if its modifier is higher. Example: `use computer (commander):dex`. |

### `skillBonus` targets

The target part is not case-sensitive.

| Target | Applies to | Example |
|---|---|---|
| Full skill name, with the station | That one skill | `pilot (pilot):2` changes only Pilot (Pilot) |
| Skill name without the station | That skill at every station | `pilot:2` changes Pilot (Pilot) and Pilot (Copilot)<br>`use computer:3` changes both Use Computer skills<br>`knowledge (tactics):1` |
| Attribute (`str`, `dex`, `int` or the full name) | Every skill that uses that attribute | `dex:1` changes the Pilot, Initiative, Stealth and Deception skills |
| `all` | Every vehicle skill | `all:-2` |

You can append `:implant` (for example `pilot:2:implant`), as on characters. Implant values are added together, and their combined penalty can't go below -5.

Vehicle skills don't use size modifiers. The size trait's `shipSkillModifier` and its scalable stealth `skillBonus` are ignored on vehicle skills.

---

## Ability scores

The vehicle's base Strength, Dexterity and Intelligence come from its base type (the Ability Scores block). These keys add to them:

| Key | Type | Effect |
|---|---|---|
| `strengthBonus` | numeric | Adds to Strength. |
| `dexterityBonus` | numeric | Adds to Dexterity, which affects Reflex Defense and the Dex-based skills. |
| `intelligenceBonus` | numeric | Adds to Intelligence, which affects the Int-based skills and the Vehicle Computer Bonus on weapon attacks. |

Vehicles do not use Constitution, Wisdom or Charisma.

---

## Hit points, shields and damage reduction

| Key | Type | Effect |
|---|---|---|
| `bonusHitPoints` | numeric | Adds to maximum hit points. This works even when a vehicle base type has set the vehicle's hit points. |
| `hitPointEq` | numeric | Adds to maximum hit points **only if** no hit point override is set. A vehicle base type sets an override, so use `bonusHitPoints` for vehicles built from a base type. |
| `healthHardenedMultiplier` | numeric | Multiplies maximum hit points (same override limit as `hitPointEq`). |
| `shieldRating` | numeric | Shield Rating (summed). |
| `advancedShieldRating` | numeric (highest) | Advanced shields. Adds to the Shield Rating, or if the Shield Rating is 0, sets it to value x 2 + 10. |
| `shieldFailureChance` | numeric (highest) | Shield failure chance shown with the shields. |
| `damageReduction` | numeric | Damage Reduction. |

---

## Defenses and damage threshold

| Key | Type | Effect |
|---|---|---|
| `reflexDefenseBonus` | numeric | Miscellaneous bonus to Reflex Defense. |
| `armorReflexDefenseBonus` | numeric | Armor bonus to Reflex Defense. If a pilot is linked, the vehicle uses whichever is higher: this or the pilot's heroic level. |
| `naturalArmorReflexDefenseBonus` | numeric | Natural armor bonus to Reflex Defense. |
| `classReflexDefenseBonus` | numeric (highest) | Class bonus to Reflex Defense. |
| `bonusDodgeReflexDefense` | numeric | Dodge bonus to Reflex Defense. |
| `fortitudeDefenseBonus` | numeric | Miscellaneous bonus to Fortitude Defense. This also raises the Damage Threshold. |
| `classFortitudeDefenseBonus` | numeric (highest) | Class bonus to Fortitude Defense. |
| `damageThresholdBonus` | numeric | Adds to the Damage Threshold. |
| `damageThresholdSizeModifier` | numeric | Size modifier to the Damage Threshold. |
| `damageThresholdEffectiveSize` | numeric | Treats the vehicle as this many size steps larger when working out the size modifier to the Damage Threshold. |
| `damageThresholdHardenedMultiplier` | numeric | Multiplies the Damage Threshold. |
| `immunity` | list | Text listed as an immunity under the defenses. |

---

## Weapons and attacks

These apply to weapon emplacements fired from the vehicle by a crew member or crew quality.

| Key | Type | Effect |
|---|---|---|
| `vehicleAttackBonus` | numeric | Adds to attack rolls made with the vehicle's weapons. |
| `vehicleBonusDamage` | numeric | Adds to damage rolls made with the vehicle's weapons. |

### Weapon modifiers (Battery, Double, Quad, Point-Defense)

Weapon modifiers change the weapons they are installed with. They are not weapons themselves and don't make their own attacks.

To use one, drag the weapon system into a pilot or gunner emplacement first. Then drag the modifier into the same emplacement. A modifier can't go into an empty emplacement, a new gunner position, or Installed Systems.

An item is treated as a weapon modifier if it has an `itemMod` change set to `true`. It's also treated as one if it is a template with subtype Weapon Systems, or if it is named Battery, Battery (2) to Battery (7), Double, Quad, Twin, or Point-Defense.

A modifier affects every weapon in its emplacement:

| Change on the modifier | Effect on the emplacement's weapons |
|---|---|
| `damage` / `damageDie` | Extra dice are added to the weapon's dice, before the multiplier. A 5d10x2 cannon with Double (+1d10) rolls 6d10x2. Quad (+2d10) adds 2 dice. |
| `aidAnotherBonus` | Added to the attack roll. A Battery gives +2 for its gunners aiding the lead gunner. |
| `toHitModifier` | Added to the attack roll. |

The Vehicle Systems compendium has numbered batteries for larger groups of linked weapons:

| Item | Attack bonus |
|---|---|
| Battery | +2 |
| Battery (2) | +4 |
| Battery (3) | +6 |
| Battery (4) | +8 |
| Battery (5) | +10 |
| Battery (6) | +12 |
| Battery (7) | +14 |

The plain Battery comes from your own world compendium. The numbered batteries are in the system's Vehicle Systems compendium. Their source files are in `pack-source/vehicle-systems`.

Battery and Point-Defense also add a note to the attack:

- **Battery:** the weapon deals 1 extra die of damage for every 3 points the attack roll beats the target's Reflex Defense. The GM applies this.
- **Point-Defense:** the weapon takes no penalty when attacking targets smaller than Colossal.

`bonusDamage` changes on a modifier are ignored for vehicle weapons. They repeat the modifier's `damage` change.

Prebuilt vehicles list modifiers on the weapon itself, as in "Medium Turbolaser, Battery". That weapon's damage already includes the modifier's dice, so only the attack bonus and notes are added. Don't also add another Double or Quad to that weapon's emplacement.

---

## Vehicle summary fields

### Setting keys

These keys **set** a summary field on the Summary tab. Like a vehicle base type, they replace the field's value.
While one is active, that field on the sheet is greyed out with the tooltip "Set by the Changes tab".
To edit the field by hand again, delete or disable the change.

These keys are read only from the vehicle's **Changes tab** and **Modes**. Installed items are ignored, because keys
like `cost` on a system describe that system, not the vehicle.

| Key | Sets | Example value |
|---|---|---|
| `vehicleSubType` | Vehicle Type | `Light Freighter` |
| `crew` | Crew (this also sets how many crew stations there are) | `2` |
| `passengers` | Passengers | `6` |
| `cargoCapacity` | Cargo Capacity | `100 Tons` |
| `consumables` | Consumables | `2 Months` |
| `cost` | Cost | `100000` |
| `maximumVelocity` | Maximum Velocity | `1,050` |
| `speedStarshipScale` | Vehicle Speed, starship scale | `4` |
| `speedCharacterScale` | Vehicle Speed, character scale | `12` |
| `vehicleFightingSpace` | Fighting Space, starship scale | `1 square` |
| `characterFightingSpace` | Fighting Space, character scale | `6x6` |

### Bonus keys

These keys add to a speed field and can come from anything on the vehicle, including installed systems.
The speed field is greyed out while one of them is active.

| Key | Effect |
|---|---|
| `speedStarshipScaleBonus` | Adds to the starship scale speed. |
| `speedCharacterScaleBonus` | Adds to the character scale speed. |

### Crew quality

| Key | Effect |
|---|---|
| `crewQuality` | `Untrained`, `Normal`, `Skilled`, `Expert` or `Ace`. This is used only when the Crew Quality dropdown is blank (`-`). Choosing a quality in the dropdown takes precedence. |

---

## Crew stations and cover

| Key | Type | Value format | Effect |
|---|---|---|---|
| `providesSlot` | list | position name, e.g. `Gunner`, `Systems Operator` | Adds an extra crew station of that position. |
| `cover` | list | `<cover>` or `<cover>:<position>` | Default cover for crew stations, e.g. `Total` or `Improved:Gunner`. A cover choice made on the station itself takes precedence. |

---

## Size

| Key | Effect |
|---|---|
| `size` | Sets the size, e.g. `Colossal (Frigate)`. A value that starts with `+` or `-` moves the size up or down by that many steps. |
| `sizeIndex` | Sets the size by its position in the size list. |
| `sizeBonus` | Moves the size up or down by this many steps. |

The size trait also supplies scalable keys for the vehicle's size, such as `vehicleFightingSpace`.

---

## Not set from the Changes tab

* **Hyperdrive** is read from installed and equipped *vehicle system* items that have a `hyperdrive` change. A `hyperdrive` change on the vehicle's Changes tab is ignored.
* **Hit points from the base type**: `hitPointEq`, `baseStrength`, `baseDexterity`, `baseIntelligence`, `cost`, `crew`
  and the other base type keys are copied into the sheet when you drop a vehicle base type. On the vehicle itself, use
  the keys above. For example, use `dexterityBonus` instead of `baseDexterity`.
