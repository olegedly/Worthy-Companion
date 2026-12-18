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
- Noble-born with a newly generated dynasty and house, so there is no lowborn marriage penalty
- Same culture, faith, and rite as the player
- All positive congenital traits: Genius, Herculean/Amazonian, Beautiful, Fecund, and Pure-blooded
- Personality traits: Lustful, Temperate, and Honest
- One randomly selected level-5 education trait

The courtier is created with the player as their employer, so they appear directly in the player's court and are available as a marriage candidate.

The companion is also exclusive to the player who received her:

- She starts with no lover or soulmate relations.
- AI characters cannot seduce or court her.
- Any lover/soulmate relation with anyone other than her human employer is removed immediately.
- The player may still seduce or court her later if they chose not to set a relationship in the popup.

## Design notes

- The hook is `on_game_start_after_lobby`, which is when CK3 knows who the human players are. In multiplayer, every human player gets their own companion.
- Trait IDs are the game's actual IDs (`intellect_good_3`, `physique_good_3`, `beauty_good_3`, `fecund`, `pure_blooded`, plus `lustful`, `temperate`, and `honest`); the display names for Genius, Herculean/Amazonian, and Beautiful differ from the internal IDs.
- Heterosexuality is set with `set_sexuality`, since sexuality is not a standard trait.
- Education is random across all five level-5 education traits.
- `random_traits = no` keeps the companion from also receiving random negative or unwanted traits.
- `dynasty = generate` creates a fresh noble dynasty and house for the companion, avoiding the lowborn marriage prestige penalty.
- A high-priority `character_event` with the `major` flag and the big event window immediately introduces the companion, showing both portraits and naming the character.
- The popup offers three choices: take the companion as a **lover**, make them a **soulmate**, or take **no action**.
- The lover option respects vanilla eligibility checks.
- The soulmate option is available to adult players even if the player already has a soulmate; choosing it replaces the old soulmate bond, since CK3 allows only one soulmate.
- The flavor text is written in CK3's usual second-person courtly style and has separate male and female variants.
- The popup is restricted to the human player who owns the companion variable. This prevents AI characters from receiving it, and avoids relying on a global saved scope that could point at the wrong character.
- Companion relations are guarded by `on_set_relation_lover` and `on_set_relation_soulmate` hooks, so a new unauthorized relation is removed as soon as it is created.
- The companion is blocked from AI seduction via the seduction eligibility trigger, and AI courting is blocked with the `courting_cooldown` flag. The human player can still seduce or court her normally.

## Files

- `descriptor.mod` — mod metadata
- `common/on_action/worthy_companion_on_actions.txt` — game-start hook
- `common/on_action/worthy_companion_relations.txt` — lover/soulmate relation guard
- `common/scripted_effects/worthy_companion_effects.txt` — companion generation logic
- `common/scripted_triggers/worthy_companion_triggers.txt` — exclusivity and seduction rules
- `events/worthy_companion_events.txt` — introduction popup
- `localization/<language>/worthy_companion_l_<language>.yml` — popup text in every CK3 language: English, French, German, Spanish, Russian, Polish, Simplified Chinese, Japanese, and Korean
