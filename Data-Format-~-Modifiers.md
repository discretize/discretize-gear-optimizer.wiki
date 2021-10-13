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

(Of course you would never have all of these keys at once unless Arenanet runs out of expansion ideas and decides to go nuts.)



### Modifiers Section

#### damage

#### attributes

#### conversion

### Amount Section

#### label

#### default

#### quantityEntered

### Metadata

#### id

This string should uniquely identify the effect, as it's used throughout the codebase. Avoid special characters.

#### text

Usually unused (the optimizer just simulates the ingame UI using the gw2-UI library), but currently used in food items to show both regular and ascended variants.

> todo: possibly deprecate or remove this

#### subText (optional)

Clarification text used to specify under what conditions this effect is being simulated and/or what sub-effect this is if there's more than one item for a trait.

#### minor (optional, traits)

Specifies if this is a minor trait (it will be displayed if its parent traitline is selected).

Minor traits without subtext or amount data are assumed to be always-on; if this minor trait effect should have a checkbox, add subtext indicating what condition its effect depends on.

#### gw2id (optional)

Numerical GW2 id of this effect. To find this, hover your mouse over the chatcode in the box on the right side of the GW2 wiki or file search in the files in `src/utils/mapping`. Make sure your item is described in `subText` if not specifying a GW2 id to display.

#### type (optional, buffs)

> source: src/components/sections/buffs/Buffs.jsx

`Boon`, `Skill`, `Trait`, `CommonEffect`, `Condition`, or `Text`; used to specify what kind of component to use to render buffs.

(Food, utilities, runes, and sigils are always items; skills are always skills; traits are always traits. This can be changed if needed.)

#### defaultEnabled (optional, traits)

Specifies if this effect's checkbox should be checked when the user selects the corresponding trait for the first time. Often true. This is a judgement call; just try and make reasonable assumptions about the most likely setup with this trait selected.