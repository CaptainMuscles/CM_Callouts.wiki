## 1. Create a fork of this github repository
https://docs.github.com/en/github/getting-started-with-github/fork-a-repo

## 2. Create a translation file
Inside the local copy of your Github fork create the following folder, replacing "LANGUAGE_NAME" with the name of your language:

`Languages\LANGUAGE_NAME\DefInjected\RulePackDefs`

Inside the new folder, add an xml file named `RulePacks_Callouts.xml` with translation data inside.

There should be an entry for every `RulePackDef` you want to translate, containing a list of the rules used for your language:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LanguageData>

  <CM_Callouts_RulePack_Attack_Common.rulePack.rulesStrings>
	<li>rule->Common attack callout 1 - [Animal]</li>
	<li>rule->Common attack callout 2 - [ConceptBadass]</li>
	<li>rule->Common attack callout 3 - [ConceptPositive]</li>
  </CM_Callouts_RulePack_Attack_Common.rulePack.rulesStrings>
  
  <CM_Callouts_RulePack_Ranged_Attack.rulePack.rulesStrings>
	<li>rule->Ranged attack callout 1 - [INITIATOR_WEAPON_label]</li>
	<li>rule->Ranged attack callout 2 - [INITIATOR_WEAPON_quality]</li>
	<li>rule->Ranged attack callout 3 - [INITIATOR_WEAPON_projectile_labelPlural]</li>
  </CM_Callouts_RulePack_Ranged_Attack.rulePack.rulesStrings>
  
  <CM_Callouts_RulePack_Melee_Attack.rulePack.rulesStrings>
	<li>rule->Melee attack callout 1 - [INITIATOR_WEAPON_label]</li>
	<li>rule->Melee attack callout 2 - [INITIATOR_WEAPON_quality]</li>
	<li>rule->Melee attack callout 3 - [INITIATOR_WEAPON_labelPlural]</li>
  </CM_Callouts_RulePack_Melee_Attack.rulePack.rulesStrings>

</LanguageData>
```

## 3. Submit a pull request to have your translation added to the main *Callouts!* repo
https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests