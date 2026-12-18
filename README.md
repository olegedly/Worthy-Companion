# Worthy Companion

A small Crusader Kings III mod for starting a eugenics program immediately.

## Installation

1. Clone or download this repository into your CK3 mod folder:

   - Linux: `~/.local/share/Paradox Interactive/Crusader Kings III/mod/Worthy Companion`
   - Windows: `Documents/Paradox Interactive/Crusader Kings III/mod/Worthy Companion`

2. Next to the `Worthy Companion` folder, create a file named `Worthy Companion.mod`:

   ```
   path="<full path to the Worthy Companion folder>"
   name="Worthy Companion"
   tags={
       "Gameplay"
   }
   supported_version="1.20.1.*"
   ```

3. Enable **Worthy Companion** in the CK3 launcher.

Tested with CK3 1.20.1.x.

## What it does

When a new game starts, every human player receives one additional courtier:

- 16 years old
- Opposite sex to the player character
- Heterosexual
- Member of the player's dynasty and house (falling back to a generated dynasty if the player has no house), so there is no lowborn marriage penalty
- Same culture, faith, and rite as the player
- All positive congenital traits: Genius, Herculean/Amazonian, Beautiful, Fecund, and Pure-blooded
- Personality traits: Lustful, Temperate, and Honest
- One randomly selected level-5 education trait
- A hairstyle chosen from a curated set of long/loose styles, avoiding the vanilla "Twist" bun

The courtier is created with the player as their employer, so they appear directly in the player's court and are available as a marriage candidate.

The companion is also exclusive to the player who received her:

- She starts with no lover or soulmate relations.
- AI characters cannot start Romance or Seduce schemes with her.
- She cannot start Romance or Seduce schemes against AI characters.
- The human player can still start Romance or Seduce schemes with her, and she can initiate them against the human player.
- Any AI lover/soulmate relation with her is removed immediately; her owning human player's relationship is preserved.

## Design notes

- The hook is `on_game_start_after_lobby`, which is when CK3 knows who the human players are. In multiplayer, every human player gets their own companion.
- Trait IDs are the game's actual IDs (`intellect_good_3`, `physique_good_3`, `beauty_good_3`, `fecund`, `pure_blooded`, plus `lustful`, `temperate`, and `honest`); the display names for Genius, Herculean/Amazonian, and Beautiful differ from the internal IDs.
- Heterosexuality is set with `set_sexuality`, since sexuality is not a standard trait.
- Education is random across all five level-5 education traits.
- `random_traits = no` keeps the companion from also receiving random negative or unwanted traits.
- `dynasty_house = scope:worthy_companion_player.house` puts the companion in the player's house and dynasty. If the player has no house, `create_character` falls back to its default dynasty generation. This still avoids the lowborn marriage prestige penalty.
- A high-priority `character_event` with the `major` flag and the big event window immediately introduces the companion, showing both portraits and naming the character.
- The popup offers three choices: take the companion as a **lover**, make them a **soulmate**, or take **no action**.
- The lover option respects vanilla eligibility checks.
- The soulmate option is available to adult players even if the player already has a soulmate; choosing it replaces the old soulmate bond, since CK3 allows only one soulmate.
- The flavor text is written in CK3's usual second-person courtly style and has separate male and female variants.
- The popup is restricted to the human player who owns the companion variable. This prevents AI characters from receiving it, and avoids relying on a global saved scope that could point at the wrong character.
- Companion relations are guarded by `on_set_relation_lover` and `on_set_relation_soulmate` hooks, so a new AI-AI relation is removed as soon as it is created. Human-involved relations are left alone.
- The companion's Romance (`courting`) and Seduce (`seduce`) schemes are guarded in both the `allow` and `valid` blocks by `worthy_companion_scheme_allowed_trigger`. A companion may only be the initiator or target of those schemes when the other party is a human player.
- The old `is_below_ai_lover_soft_cap_trigger` override was removed so the companion can still initiate a Seduce scheme against a human player when the AI exception applies. The `courting_cooldown` flag remains as an additional AI-courting precaution.
- The companion's hairstyle is overridden by a portrait modifier on characters recognized as companions by `worthy_companion_is_companion_trigger`. The custom `worthy_companion_female_hairstyles` gene template contains only long/loose female styles and deliberately excludes `female_hair_western_09` ("Twist") and the other bun/updo hairstyles.
- The companion's own flag is `worthy_companion_character`, kept distinct from the player's `worthy_companion` variable. CK3 character flags and variables share the same namespace, so using the same name made the player look like a flagged companion. `worthy_companion_is_companion_trigger` also accepts the old `worthy_companion` flag on AI companions (or any character with the `worthy_companion_owner` variable), so companions created by older saves still work while the human player is never mistaken for one.

## Files

- `descriptor.mod` — mod metadata
- `common/on_action/worthy_companion_on_actions.txt` — game-start hook
- `common/on_action/worthy_companion_relations.txt` — lover/soulmate relation guard
- `common/scripted_effects/worthy_companion_effects.txt` — companion generation logic
- `common/genes/03_genes_special_accessories_hairstyles.txt` — vanilla hair templates plus the companion's custom hairstyle template
- `gfx/portraits/portrait_modifiers/99_worthy_companion_hair.txt` — applies the custom hairstyle to the companion
- `common/scripted_triggers/worthy_companion_triggers.txt` — companion scheme eligibility rules
- `common/schemes/scheme_types/seduce_scheme.txt` — Seduce scheme with the companion guard
- `common/schemes/scheme_types/court_scheme.txt` — Romance (`courting`) scheme with the companion guard
- `events/worthy_companion_events.txt` — introduction popup
- `localization/<language>/worthy_companion_l_<language>.yml` — popup text in every CK3 language: English, French, German, Spanish, Russian, Polish, Simplified Chinese, Japanese, and Korean
