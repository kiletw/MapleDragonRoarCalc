# MapleDragonRoarCalc

A web-based calculator for MapleStory's Dragon Roar skill damage and mob kill probability.

## Features
- Input character stats: Strength, Agility, Weapon AD, Equipment AD, Snow/Dragon Soul AD
- Select monsters from mob.json or search by name
- Auto-fill monster defense and HP
- Calculates:
  - Gun/Spear panel max/min damage
  - Dragon Roar max/min damage
  - Probability of killing a mob in 1, 2, or 3 hits
- Responsive design (Bootstrap)
- Monster data source: [Artale楓之谷掉落物查詢工具](https://a2983456456.github.io/artale-drop/)

## Calculation Formulas
- **Gun Max Damage:** `(Strength × 5.1 + Agility) × (WeaponAD + EquipAD + SoulAD) ÷ 100`
- **Gun Min Damage:** `(Strength × 3.6 × 0.6 × 0.9 + Agility) × (WeaponAD + EquipAD + SoulAD) ÷ 100`
- **Spear Max Damage:** `(Strength × 5.2 + Agility) × (WeaponAD + EquipAD + SoulAD) ÷ 100`
- **Spear Min Damage:** `(Strength × 3.5 × 0.6 × 0.9 + Agility) × (WeaponAD + EquipAD + SoulAD) ÷ 100`
- **Dragon Roar Max Damage:** `((Strength × 4 + Agility) × (WeaponAD + EquipAD + SoulAD) ÷ 100 - MonsterDef × 0.55) × 2.4`
- **Dragon Roar Min Damage:** `((Strength × 4 × 0.6 × 0.9 + Agility) × (WeaponAD + EquipAD + SoulAD) ÷ 100 - MonsterDef × 0.55) × 2.4`
- **1-hit kill probability:** `Dragon Roar Min Damage ≥ Monster HP → 100%, else 0%`
- **2-hit kill probability:** `((Dragon Roar Max Damage - Monster HP/2 + 1) ÷ (Dragon Roar Max Damage - Dragon Roar Min Damage + 1)) × 100%`
- **3-hit kill probability:** `((Dragon Roar Max Damage - Monster HP/3 + 1) ÷ (Dragon Roar Max Damage - Dragon Roar Min Damage + 1)) × 100%`

## Usage
1. Clone this repo
2. Place your `mob.json` monster data file in the project folder
3. Open `index.html` in your browser
4. Input your stats, select a monster, and view results

## License
MIT
