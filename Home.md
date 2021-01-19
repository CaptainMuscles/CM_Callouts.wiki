Adding custom callouts for personal use or to existing mods:

(Skip to step 2 or 3 if you are adding to an existing mod)
[h2]1. Create a folder for your mod[/h2]
    [u]Locate your Rimworld installation folder[/u]
        C:\Program Files (x86)\Steam\steamapps\common\RimWorld    - for many/most of you on windows
    
[u]In Rimworld\Mods add a folder for your mod.[/u]
        C:\Program Files (x86)\Steam\steamapps\common\RimWorld\Mods\YourModFolder
    
[h2]2. Create folder structure inside your mod folder[/h2]
[u]Inside your mod folder add the following folder[/u]
        YourModFolder\Patches

[h2]4. Add a patch xml file in YourModFolder\Patches with a unique name ex: YourModCallouts.xml[/h2]
Put the following inside it and replace the added lines with your own. These must start with "<li>rule->" and end with "</li>"
    [code]<?xml version="1.0" encoding="utf-8" ?>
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
              <li>rule->look at me punch your [BodyPart]!</li>
	      <li>rule->behold the [AdjectiveBadass] power of [ConceptBadass]!</li>
            </value>
          </li>

        </operations>
      </match>
    </Operation>
	
</Patch>[/code]

The above example adds entries for ranged and melee attack callouts. You can add or remove more "PatchOperationAdd" entries for each callout type you want to add/remove.

Replace "CM_Callouts_RulePack_Melee_Attack" or "CM_Callouts_RulePack_Ranged_Attack " with the defName of the callout you want to replace. Here is a list of callout defNames currently supported:
[code]CM_Callouts_RulePack_Melee_Attack - melee attack attempt
CM_Callouts_RulePack_Ranged_Attack - ranged attack attempt
CM_Callouts_RulePack_Drafted - being drafted[/code]

The new callout entries can contain keywords that will be replaced by either a random entry from a text file or specific data from the current in-game situation.

For random entries, you can use any keyword defined in GlobalUtility->rulesFiles in the following base game file: [code]...\RimWorld\Data\Core\Defs\RulePackDefs\RulePacks_Global.xml[/code]