Русский: [README.md](README.md)

# gwd_mugging — "Mugging"

A GlobalWar addon: a squad of robbers (bandits and renegades by default) spots the player in the Zone, walks up and
demands **money and things**. You can give, refuse (a fight) or haggle. Lua, strings and a config only — no base files
are replaced.

## Features

- **Choosing a squad.** First the nearest free squad of robbers on the level (60–300 m; not a task squad, not a
  companion, not a service squad, not on the squad cooldown). None — the option "Create new squads" spawns a new one at
  a smart 80–300 m away. The factions are in `configs\gwd_mugging\gwd_mugging.ltx`, `[settings] factions`
  (`bandit, renegade`; custom `faction_1..10` work too). A friend of the player's faction never robs him.
- **Approach.** The squad walks to the player (`addons.squads.send_to_actor`). While the mugging runs the robbers are
  not enemies of the player: a temporary personal truce, the old relation is saved in the save file and given back
  afterwards. At 12 m the commander starts the talk himself.
- **Dialog.** "Hand over the money and the good gear" → **Give** / **Refuse** (a fight) / **Haggle** (once per talk:
  a success — the demand x0.6, a failure — a fight). The amounts are shown as news.
- **What is taken** (`[money]`, `[items]` of the ltx + options): a share of the money (40 % by default, not less than
  300 and never more than you have) and a few of the dearest things (up to 3 pieces and 35 % of the price of all that
  may be taken). Never: quest items (`quest_item`, `gw_task_item`), the worn equipment and the belt (an option allows
  it), the class `D_PDA`, the sections of `never_sections`. The money and things go to the robber commander: kill him
  and you get them back.
- **After the robbery** the squad returns to the simulation and walks away; the truce lasts until it is 70 m away (or
  150 s), then the relations come back.
- **Conditions** (`gwd_mugging_rules.can_mug`): the addon is on; the player is alive; no surge / psi storm; not a
  laboratory or a level of `safe_levels`; not within the safe radius (150 m by default) of a base or a trader; no open
  window / talk; companions not above the limit; a cooldown (24 game hours after any outcome, 48 per squad); the player
  has something to lose; night only by an option; a chance (8 % per check every 20 game minutes).
- **Console (debug):** `gwd_mugging_start` — a mugging now (the chance and the cooldown are skipped, the protective
  conditions are not), `gwd_mugging_reset` — stop it and give the relations back.

## Options (tab "Mugging")

On/off, chance, check period, pause after a mugging, minimum money, share of money, take things, take worn items, safe
radius, max companions, new squads, night only.

## Install and compatibility

The addon folder is `gwd_mugging` (the id equals the name). The state lives in `addons.state` (block `gwd_mugging`);
loading a save in the middle of a mugging resets the state, releases the squad and gives the relations back. The addon
can be turned off at any time: a robber that cannot be reached right now gets his old relation when he goes online.
Balance is tuned by a DLTX patch `mod_gwd_mugging_<name>.ltx` to `gwd_mugging\gwd_mugging.ltx`.
