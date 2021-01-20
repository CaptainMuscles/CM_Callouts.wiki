# Adding custom callouts for personal use or to existing mods:

(Skip to step 2 or 3 if you are adding to an existing mod)
## 1. Create a folder for your mod
Locate your Rimworld installation folder
 - C:\Program Files (x86)\Steam\steamapps\common\RimWorld    -    for many/most of you on windows
    
In Rimworld\Mods add a folder for your mod.
 - C:\Program Files (x86)\Steam\steamapps\common\RimWorld\Mods\YourModFolder
    
## 2. Create folder structure inside your mod folder
Inside your mod folder add the following folder
 - YourModFolder\Patches

## 3. Add a patch xml file in YourModFolder\Patches with a unique name ex: YourModCallouts.xml
Put the following inside it and replace the added lines with your own. These must start with `<li>rule->` and end with `</li>`

```xml
<?xml version="1.0" encoding="utf-8" ?>
<Patch>

  <Operation Class="PatchOperationFindMod">
    <mods>
      <li>Callouts</li>
    </mods>
    <match Class="PatchOperationSequence">
      <success>Always</success>
        <operations>

          <li Class="PatchOperationAdd">
            <xpath>/Defs/RulePackDef[defName="CM_Callouts_RulePack_Ranged_Attack"]/rulePack/rulesStrings</xpath>
            <value>
              <li>rule->I'll hit you right in your [PersonalCharacteristic]!</li>
            </value>
          </li>

          <li Class="PatchOperationAdd">
            <xpath>/Defs/RulePackDef[defName="CM_Callouts_RulePack_Melee_Attack"]/rulePack/rulesStrings</xpath>
            <value>
              <li>rule->i'll destroy your [BodyPart]!</li>
	      <li>rule->taste my [AdjectiveBadass] [INITIATOR_WEAPON_label]!</li>
            </value>
          </li>

        </operations>
      </match>
    </Operation>
	
</Patch>
```

The above example adds entries for ranged and melee attack callouts. You can add or remove more "PatchOperationAdd" entries for each callout type you want to add/remove.

Replace "CM_Callouts_RulePack_Melee_Attack" or "CM_Callouts_RulePack_Ranged_Attack " with the defName of the callout you want to replace. Here is a list of callout defNames currently supported:

```
CM_Callouts_RulePack_Melee_Attack - melee attack attempt
CM_Callouts_RulePack_Ranged_Attack - ranged attack attempt
CM_Callouts_RulePack_Drafted - being drafted
```

The new callout entries can contain keywords that will be replaced by either a random entry from a text file or specific data from the current in-game situation.

For random entries, you can use any keyword defined in GlobalUtility->rulesFiles in the following base game file:
`...\RimWorld\Data\Core\Defs\RulePackDefs\RulePacks_Global.xml`

the example xml code above uses the
```
[AdjectiveBadass]
[BodyPart]
[PersonalCharacteristic]
```
entries from that file.

## Special Keywords provided by the Callouts mod
**If an entry below is referenced by a callout, but is not available in a given situation (ex: INITIATOR_WEAPON_quality for a club) that entire callout entry will be ignored.**

For the pawn calling out:
```
[INITIATOR_nameFull]
[INITIATOR_label]
[INITIATOR_definite]
[INITIATOR_nameDef]
[INITIATOR_indefinite]
[INITIATOR_nameIndef]
[INITIATOR_pronoun]
[INITIATOR_possessive]
[INITIATOR_objective]
[INITIATOR_factionName]
[INITIATOR_kind]
[INITIATOR_title]
[INITIATOR_titleIndef]
[INITIATOR_titleDef]

[INITIATOR_royalTitleX]           - these four entries repeat for every royal title the pawn has, with X replaced by the (0-based) count
[INITIATOR_royalTitleXIndef]
[INITIATOR_royalTitleXDef]
[INITIATOR_royalTitleFactionXDef]

[INITIATOR_bestRoyalTitle]        - these four entries have the same info but only for the best of the royal titles found above
[INITIATOR_bestRoyalTitleIndef]
[INITIATOR_bestRoyalTitleDef]
[INITIATOR_bestRoyalTitleDef]

[INITIATOR_age]
[INITIATOR_chronologicalAge]
[INITIATOR_relationInfo]
[INITIATOR_alienRace]             - (available if you have Humanoid Alien Races installed)
```

For the target/recipient of the interaction:
```
[RECIPIENT_nameFull]
etc.
```

For the currently equipped weapon of the pawn calling out:
```
[INITIATOR_WEAPON_label]
[INITIATOR_WEAPON_labelPlural]
[INITIATOR_WEAPON_description]
[INITIATOR_WEAPON_definite]
[INITIATOR_WEAPON_indefinite]
[INITIATOR_WEAPON_possessive]
[INITIATOR_WEAPON_stuffLabel]
[INITIATOR_WEAPON_title]       - the title of the weapon, if it is considered a work of art (masterwork or legendary)
[INITIATOR_WEAPON_quality]

[INITIATOR_WEAPON_projectile_label]       - same as above but for the attacks projectile, ex: 'rifle bullet'
[INITIATOR_WEAPON_projectile_labelPlural]
[INITIATOR_WEAPON_projectile_description]
[INITIATOR_WEAPON_projectile_definite]
[INITIATOR_WEAPON_projectile_indefinite]
[INITIATOR_WEAPON_projectile_possessive]
```

For the currently equipped weapon of the recipient/target pawn:
```
[RECIPIENT_WEAPON_label]
etc.
```

(the recipient's projectile info is not currently referenced)

If the requested keyword doesn't make sense for a situation, such as [WEAPON_stuffLabel] for an unstuffed weapon, or [WEAPON_title] for a low-quality item, then that callout entry will simply be ignored during callout creation.

## 4. More examples/info
There is a lot more you can do than what this guide shows so far. When my hands recover from typing this, I'll add some more ;). Until then you can find some more examples of what is possible in the current version of the RulePacks_Callouts.xml file in this repository:

https://github.com/CaptainMuscles/CM_Callouts/blob/main/Defs/RulePackDefs/RulePacks_Callouts.xml