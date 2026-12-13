# Redux Series: Form Spells — 1.1.0

Full release requested by the author. Content unchanged from beta.3; version and release URLs updated. Offline validation passed; live Foundry testing remains outstanding. Minimum declared Foundry 14.371 and PF2e 8.7.2 are not live-verified. Back up worlds before updating. The previous 1.0.1 release remains available.


Rules baseline: text recovered directly from Form Spell Reduxpub.afpub (embedded errata ends at 1.4). Existing module baseline: 1.0.1. PF2e reference: supplied 8.7.2 archive; Foundry 14.371 minimum declared to match that system. Not live tested.

## Beta.3 update

- Corrects the Beta.2 description scope: each of the 21 Avatar deity effects starts with Armored Form, includes every shared ability through Deistic Presence (including action glyphs and outcomes), and retains the deity-specific text. Introductory text and base statistics above Armored Form are omitted from effects and remain on the Avatar spell.
- Only effect descriptions changed; all other item fields, IDs, automation, spell text and other packs are unchanged. The final link points to Avatar for base statistics.
- Shared text checked against the recovered Publisher text; offline database readback passed. Live Foundry verification remains outstanding.

## Beta.2 update (description scope superseded)

- All 21 Avatar deity effects now include the shared Avatar introduction and statistics through Armored Form (inclusive), followed by the existing deity-specific rules. The remaining shared abilities stay on the linked Avatar spell.
- Only the 21 effect descriptions changed; all automation, IDs, deity-specific information and other packs are unchanged. Nethys retains its manual-resolution note.
- The effects database was rebuilt with the same offline LevelDB writer and every record was read back and compared with the source. Live Foundry verification remains outstanding.

## Static build checks

| Pack | Original records | Updated records | Changed or added |
|---|---:|---:|---:|
| effects | 82 | 103 | 94 |
| form-spells | 14 | 14 | 6 |
| untamed-druid | 26 | 26 | 3 |

- All records read back exactly from clean LevelDB write-ahead logs using an offline parser.
- The original module ID, existing pack names, and all original document IDs are retained.
- Module-local Item UUID references unresolved: 0.
- Unresolved native PF2e 8.7.2 Item UUID references: 0.
- No runtime JavaScript, macros, hooks or system modifications.
- Uses offline LevelDB packaging, not official Foundry compiler. Foundry must open and recover the logs in a disposable world before release.

## Changes

- Nature Incarnate: AC = 24 + your level → AC = 23 + your level
- Sacred Form: Speed 40 feet. → Speed 40 feet, fly 40 feet.
- Sacred Form: 4d6 spirit damage → 4d8 spirit damage
- Plant Form: you gain the plant trait. → you gain the plant trait (for flytrap or shambler) or the plant and wood traits (for arboreal).
- Dragon Form: attack modifier +29 → attack modifier +30
- Dragon Form: Athletics +29 → Athletics +30
- Spell Effect: Plant Form (Shambler) (Huge): Restore Wild-trait spellcasting wording
- Spell Effect: Plant Form (Shambler): Restore Wild-trait spellcasting wording
- Spell Effect: Plant Form (Shambler) (Gargantuan): Restore Wild-trait spellcasting wording
- Spell Effect: Plant Form (Flytrap) (Huge): Restore Wild-trait spellcasting wording
- Spell Effect: Plant Form (Arboreal) (Huge): Restore Wild-trait spellcasting wording
- Spell Effect: Plant Form (Arboreal) (Gargantuan): Restore Wild-trait spellcasting wording
- Spell Effect: Plant Form (Flytrap) (Gargantuan): Restore Wild-trait spellcasting wording
- Spell Effect: Plant Form (Flytrap): Restore Wild-trait spellcasting wording
- Spell Effect: Monstrosity Form (Phoenix): Restore Wild-trait spellcasting wording
- Spell Effect: Plant Form (Arboreal): Restore Wild-trait spellcasting wording
- Spell Effect: Sacred Form: Restore Wild-trait spellcasting wording
- Spell Effect: Nature Incarnate (Aspect of Creation): Restore Wild-trait spellcasting wording
- Sacred Form: Restore Wild-trait spellcasting wording
- Elemental Form: Restore Wild-trait spellcasting wording
- Spell Effect: Aerial Form (Bat): Flapping Disruption synchronized to source
- Spell Effect: Aquatic Form (Dolphin): Torpedo Sprint synchronized to source
- Spell Effect: Dragon Form (Conspirator): Smoke Breath synchronized to source
- Spell Effect: Dinosaur Form (Stegosaurus): Dorsal Deflection synchronized to source
- Spell Effect: Monstrosity Form (Hydra): Regeneration equal synchronized to source
- Spell Effect: Monstrosity Form (Phoenix): Regeneration equal synchronized to source
- Spell Effect: Nature Incarnate (Aspect of Creation): Weakness to axes synchronized to source
- Spell Effect: Aquatic Form (Shark): You gain the aquatic trait synchronized to source
- Spell Effect: Dragon Form (Mirage): Captivating Display once per casting
- Spell Effect: Monstrosity Form (Phoenix): Rise from the Flames trigger: gaining dying, not death
- Spell Effect: Nature Incarnate (Aspect of Creation): Embed duration until thorn removed
- Spell Effect: Animal Form (Serpent): Restore Stealth Predator
- Spell Effect: Monstrosity Form (Hydra): Native regeneration rule
- Spell Effect: Monstrosity Form (Phoenix): Native regeneration rule
- Spell Effect: Nature Incarnate (Engine of Destruction): Native regeneration rule
- Spell Effect: Nature Incarnate (Aspect of Creation): AC 23 + level
- Spell Effect: Nature Incarnate (Engine of Destruction): AC 23 + level
- Spell Effect: Nature Incarnate (Engine of Destruction): Restore horn Strike, claw reach, scent and unique slug
- Spell Effect: Sacred Form: Fly 40; preserve original size; resistance equal to rank; 4d8 armament
- Spell Effect: Aerial Form (Bat): Adjacent attack penalty aura (no saving throw)
- Spell Effect: Insect Form (Spider): Remove broken world-actor link (retain rules text)
- Spell Effect: Avatar (Abadar): New native deity effect
- Spell Effect: Avatar (Achaekek): New native deity effect
- Spell Effect: Avatar (Asmodeus): New native deity effect
- Spell Effect: Avatar (Calistria): New native deity effect
- Spell Effect: Avatar (Cayden Cailean): New native deity effect
- Spell Effect: Avatar (Desna): New native deity effect
- Spell Effect: Avatar (Erastil): New native deity effect
- Spell Effect: Avatar (Gorum): New native deity effect
- Spell Effect: Avatar (Gozreh): New native deity effect
- Spell Effect: Avatar (Iomedae): New native deity effect
- Spell Effect: Avatar (Irori): New native deity effect
- Spell Effect: Avatar (Lamashtu): New native deity effect
- Spell Effect: Avatar (Nethys): New native deity effect (Nethys manual where undefined)
- Spell Effect: Avatar (Norgorber): New native deity effect
- Spell Effect: Avatar (Pharasma): New native deity effect
- Spell Effect: Avatar (Rovagug): New native deity effect
- Spell Effect: Avatar (Sarenrae): New native deity effect
- Spell Effect: Avatar (Shelyn): New native deity effect
- Spell Effect: Avatar (Torag): New native deity effect
- Spell Effect: Avatar (Urgathoa): New native deity effect
- Spell Effect: Avatar (Zon-Kuthon): New native deity effect
- Avatar: Replace original Avatar with Redux shared abilities and all 21 deity options
- Untamed Order Redux: Include source polymorph and Wild-trait rules reference
- Spell Effect: Plant Form (Shambler) (Huge): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Elemental Form (Wood) (Huge): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Elemental Form (Air): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Insect Form (Centipede): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Elemental Form (Earth) (Gargantuan): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Elemental Form (Wood): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Insect Form (Scorpion): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Insect Form (Spider): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Dinosaur Form (Ankylosaurus): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Animal Form (Amphibian): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Elemental Form (Earth): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Plant Form (Shambler): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Plant Form (Shambler) (Gargantuan): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Elemental Form (Air) (Huge): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Elemental Form (Wood) (Gargantuan): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Insect Form (Ant): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Dragon Form (Mirage): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Dragon Form (Horned): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Aerial Form (Wasp): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Dragon Form (Conspirator): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Dragon Form (Fortune): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Aquatic Form (Crocodilia): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Dragon Form (Diabolic): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Dragon Form (Omen): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Aquatic Form (Dolphin): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Dinosaur Form (Tyrannosaurus): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Dinosaur Form (Deinonychus): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Aquatic Form (Crustacean): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Monstrosity Form (Cave Worm): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Aerial Form (Bird): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Animal Form (Canine): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Monstrosity Form (Phoenix): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Animal Form (Serpent): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Aquatic Form (Whale): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Animal Form (Ape): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Dragon Form (Adamantine): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Elemental Form (Earth) (Huge): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Elemental Form (Air) (Gargantuan): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Nature Incarnate (Aspect of Creation): Update renamed PF2e 8.7.2 compendium references
- Spell Effect: Nature Incarnate (Engine of Destruction): Update renamed PF2e 8.7.2 compendium references
- Dragon Form: Update renamed PF2e 8.7.2 compendium references
- Anthropomorphic Shape: Update renamed PF2e 8.7.2 compendium references
- True Shapeshifter: Update renamed PF2e 8.7.2 compendium references

## Known limitations / live tests required

- Not all special abilities are natively automated. In particular, condition timing, recharge, subordinate actions, unusual damage, the Wild spell trait exceptions, daily shape-feat casting, deity domain spells and summon restrictions remain manual unless already covered by a pre-existing rule.
- Avatar: Nethys Raw Magic does not state a base damage type; its effect is rules text and shared modifiers only; manually apply the battle form until a rules decision is made. Truevision, sanctification-specific spirit resistance, shields, silver, recovery timing and special Strike riders need manual resolution or a further native automation pass.
- Existing effects remain on character sheets until replaced or reimported; do not delete player data.
- Validate native schemas and legacy system UUIDs, choice grants, roll-option predicates, effect durations, and every form in Foundry V14 / PF2e 8.7.2. Older versions have not been verified.
- Source extraction recovered embedded text but did not render the native Publisher document. Some action glyphs are separate text frames. Avatar’s three-action cast and 10-minute duration were cross-checked against page 25 of the supplied v1.4 PDF.
- The beta branch uses a version-specific manifest and ZIP URL. The stable main branch and existing release remain unchanged.

## Install

Beta manifest for Foundry (Install Module → Manifest URL):

`https://raw.githubusercontent.com/Davidomcg/redux-series-form-spells/beta-1.1.0-beta.3/module.json`

For testing in a disposable world only. This package uses offline LevelDB packaging, not the official Foundry compiler.

Back up the old module directory and world; extract the install ZIP into a temporary directory, then place the contained redux-series-form-spells folder in Foundry Data/modules. Replace the old folder rather than merging database files. Restart Foundry, enable the module in a disposable world and open each pack. Keep a backup for rollback. Do not publish until live testing passes.
