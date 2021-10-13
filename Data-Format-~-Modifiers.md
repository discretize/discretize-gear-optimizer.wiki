# Overview

The data located in `/src/assets/modifierdata` specifies what effect each trait, passive-buffing skill, rune, sigil, food, utility, and buff has on your character.

You can run `yarn testModifiers` in a clone of the repository to run the testModifiers.js script, which will check every YAML file in this folder for most possible mistakes or omissions. (Contributors, feel free to pull request additions/corrections without running this if you don't want to install Node.js and Yarn; maintainers, be sure to run this before merging!)

> todo: potentially run this automatically

# Format

### Organization:

Buffs, food, utility, sigils, and runes are split into sections for organization within the user interface.

Each class has a section for skills and a section for each traitline's traits. Note that there can be more than one item per individual trait, which you should do if a trait has more than one effect which the user might want to individually enable/disable (i.e. a trait with both a flat buff and an effect when using a greatsword).

### Example

```yaml
    - id: example
      text: Example Item
      subText: with hammer
      minor: true
      amountData:
        label: '% uptime'
        default: 50
        quantityEntered: 100
      modifiers:
        damage:
          Strike Damage: [10%, mult]
          All Damage: [20%, add]
          Critical Damage: [20%, unknown]
          Burning Damage: [33%, unknown]
        attributes:
          Ferocity: [100, converted]
          Healing Power: [30, buff]
          Condition Damage: [60, converted]
          Critical Chance: 20%
          Quickness Duration: 10%
          Torment Duration: 25%
          Outgoing Healing: 5%
        conversion:
          Power: {Precision: 3%, Ferocity: 6%}
          Expertise: {Toughness: 3%}
          Outgoing Healing: {Healing Power: 0.006%}
      gw2id: 1234
      type: CommonEffect # gw2-ui component type (only used in buffs)
      defaultEnabled: true
```

(Of course you would never have all of these keys at once.)
