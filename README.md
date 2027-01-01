# Hazardry

*A lean roleplaying game for the table, and for any AI in the Custodian’s chair.*

> *Now wol I yow deffenden hasardrye.*\
> — the Pardoner, preaching against dicing, in Chaucer’s *Canterbury Tales*

*Hazardry* is an old word for playing at dice and chancing your luck. The game began life under the working title *Sinew & Steel*; links to the old repository address still redirect here.

---

## Why another ruleset?

Most tabletop RPGs ask you to learn three hundred pages of subsystems before anyone lights a torch or opens a tavern door. *Hazardry* runs the other way round:

* **Two dice, five attributes, one engine.** Everything runs on a roll-under d20, with a d6 reserved for small oracle and crisis tables. Five attributes, a spendable Luck pool, Stamina, Wealth, and a rising Pressure fuse cover almost any situation at the table.
* **Choices with real cost.** Spend Luck tokens to rescue a close roll, push weapon damage past armour with high margin, and decide how far to press on before the Pressure track tips into crisis.
* **Genre-ready through skins.** The core rules play straight out of the box with no skin at all. Layer on one of ten short setting skins to move from Ice-Age Europe to a 1142 Benedictine abbey, a corporate dome on Mars, a torchlit dungeon, or a rimward tramp freighter.
* **Built for humans, friendly to AI.** The entire engine fits comfortably inside a chat model’s working memory, leaving an AI Custodian free to focus on scenes, clues, and pacing instead of table-flipping. For terminal coding agents, this repository also provides deterministic tools that keep the dice fair, the campaign state consistent, and hidden notes separate.

**Status:** version 0.4.0. The core rules, ten setting skins, starter scenario, and deterministic AI harness are built and tested; final prose polish and print/PDF book layout are now underway. Everything here is free and openly licensed (see [License](#license)).

---

## The rules in 60 seconds

| Pillar | One-line summary |
|---|---|
| **Roll-under d20** | Roll at or under your attribute score to succeed; **margin** = `attribute - roll`. Natural 1 always succeeds (and in combat bypasses soak for +1 damage); natural 20 always fails. Advantage/Disadvantage rolls 2d20 and keeps the lower/higher die. |
| **Scores & tags** | Attributes start at **10** (range 6–16 for life) and Stamina at **5** (range 3–9 for life). Standard play gives **6 build points** (grim 0, pulp 12, heroic 16): +1 above baseline costs 2 points, +1 below costs 1, lowering scores refunds up to 8 points in all, and a **tag** (Advantage in one named niche) costs 2. |
| **Luck = tokens** | Your Luck score sets your token pool. Spend tokens after seeing the roll to nudge a die 1 point per token (in an opposed test, the attacker declares any spend first and the defender answers once). When sheer chance decides, roll under the tokens you have left. |
| **Combat & Stamina** | Attacks are opposed tests (ties and double failures favour the defender). Winning hits deal `1 + weapon edge + 1 per full 5 points of margin - armour soak` (minimum 1). At 0 Stamina you collapse. |
| **Gear & Wealth** | Carry up to **6 substantial items** without penalty. Track money abstractly from **0 (Broke)** to **4 (Rich)**, starting at 2; meet a purchase’s cost tier or test Luck if short. |
| **Pressure track** | A 0–5 fuse, shared by the party in every skin except *Mournful Shores* (where Insanity is personal). Each skin gives it its own name, escalating effects, and d6 crisis table; at 5 a crisis strikes and the track resets to 0. |

That is the whole chassis. Skins rename the five attributes, Player, and Custodian to fit the genre, and add only the few procedures that setting calls for.

---

## Ten setting skins

| Skin | Setting & pitch |
|---|---|
| [Clanfire](skins/clanfire.md) | Ice-Age Neanderthal survival. Totem marks, tamed beasts, and the Shadow track. The book’s exemplar skin. |
| [Iron & Ruin](skins/iron_and_ruin.md) | Pulp sword-and-sorcery. Doom, brazen Heroic Acts, and four-tier sorcery that always collects its due. |
| [Time Odyssey](skins/time_odyssey.md) | Victorian scientific romance across deep time. Ingenuity cogs, Anomaly crises, and epoch timelines. |
| [Briar & Benedictine](skins/briar_benedictine.md) | Medieval cloister mystery in 1142 Wales. Providence beads, Sin and penance, and three-lead investigations. |
| [Rust & Domes](skins/rust_and_domes.md) | Red-dust noir under corporate Martian domes. Heat track, M-field psionics, and dirty salvage runs. |
| [Torchlit Dungeons](skins/candlelight_dungeons.md) | Classic 1980s dungeon crawling. Fatigue hourglass, spell backlash, Knacks, plus the optional [Torchlit Delvekit](skins/candlelight_delvekit.md) for strict procedural exploration. |
| [Service Duct Blues](skins/service_duct_blues.md) | Lower-decks starship drama. Resourcefulness chits, Stress track, scanner rules, and system rescues under deadline. |
| [Mournful Shores](skins/whispers_in_the_fog.md) | 1924 New England weird horror. Personal Insanity tracks, failing lantern light, and forbidden rites. |
| [Free Traders of the Drift Marches](skins/free_traders_of_the_drift_marches.md) | Tramp-freighter space adventure. Ship Shares, Fuel/Hull/Debt clocks, jump legs, and speculative cargo runs. |
| [Twilight of the Northlands](skins/twilight_of_the_northlands.md) | Road-worn northern saga fantasy. Hope, Companionship, Dread, road Fatigue, and optional combat stances. |

Skins are entirely optional: the core rules play well on their own. To write your own setting overlay in an afternoon, start with [`templates/skin_template.md`](templates/skin_template.md) and [`rules/book/customisation.md`](rules/book/customisation.md).

---

## Three ways to play

### 1. At the table

1. Start with the two-page [`rules/quickstart.md`](rules/quickstart.md), then dip into the [`Adventurer’s Manual`](rules/core/adventurers_manual.md), [`Custodian’s Almanac`](rules/core/custodians_almanac.md) (which includes NPC tiers, conversion notes for OSR/5E/d100/2d6 games, and an optional d6 Oracle), and [`Custodian Craft`](rules/book/custodian_craft.md) as you need them.
2. Pick a skin from [`skins/`](skins/), or run the core rules unskinned. *Clanfire* paired with the *Emberfall* starter scenario ([`rules/scenarios/clanfire_emberfall.md`](rules/scenarios/clanfire_emberfall.md)) is the easiest first session.
3. Hand the Quickstart or Manual to the players; keep the Almanac and scenario notes behind your screen.
4. Roll dice, spend your Luck carefully, and follow the story where it goes.

To compile print or screen PDFs of the full book or Quickstart, see [`docs/pdf_building.md`](docs/pdf_building.md).

### 2. With an AI in chat

Any capable chat model can take the Custodian’s chair; [`rules/book/ai_as_custodian.md`](rules/book/ai_as_custodian.md) and [`rules/appendices/ai_play.md`](rules/appendices/ai_play.md) cover how to get strong play out of one. Generate a self-contained prompt and paste it straight into a fresh chat:

```bash
uv run python tools/build_prompt.py --skin clanfire --mode chat --out /tmp/chat_prompt.md
```

Chat prompts include both complete core manuals by default, since a chat window cannot inspect this repository. Pass `--profile compact` for a shorter prompt built from the Quickstart and chosen skin (it instructs the model to ask for missing edge-case rules rather than improvising them). Do not paste [`prompts/chat/starter_prompt.md`](prompts/chat/starter_prompt.md) raw: it is a template with `{{...}}` placeholders.

For a solo scenario with concealed prep notes, [`prompts/chat/hidden_scenario_prompt.md`](prompts/chat/hidden_scenario_prompt.md) asks the model to keep its GM notes in Chinese (see [`prompts/chat/how_to_use_chinese_room.md`](prompts/chat/how_to_use_chinese_room.md)). This only prevents accidental glance spoilers; anyone reading the chat transcript can still translate it.

### 3. With an AI agent in this repository

When a coding agent (such as Claude Code, Codex CLI, or Antigravity) runs the game from a local checkout, the repository’s Python tools handle every die roll, Luck spend, Pressure step, and state write deterministically.

1. **Install dependencies** (see [Setup](#setup)).
2. **List available skins:**
   ```bash
   uv run python tools/build_prompt.py --list-skins
   ```
3. **Create a campaign and starting character:**
   ```bash
   uv run python tools/campaign_init.py --title "Scratch Demo" --skin clanfire --tone standard --random-character "Grak"
   ```
   The campaign slug (`scratch_demo` here) derives from the title; pick your own title for a real game.
4. **Build the agent prompt:**
   ```bash
   uv run python tools/build_prompt.py --campaign scratch_demo --mode agent
   ```
   PDF-only artwork tags are stripped automatically to keep the context lean (`--keep-art` preserves them).
5. **Play** using `campaigns/scratch_demo/prompt.md`. The agent resolves checks, combat, and Pressure through `tools/play.py`.

See [`docs/ai_play_harness.md`](docs/ai_play_harness.md) for the complete walkthrough, [`skills/agent_dm_handbook.md`](skills/agent_dm_handbook.md) for the agent’s GM handbook, and [`AGENTS.md`](AGENTS.md) for its operating rules.

**Resuming in a fresh context.** Any recorded play action, checkpoint, or advancement marks the saved prompt stale on purpose, so rebuild it first (keeping the same `--mode`, `--full`, and `--hidden` flags), then load the resume pack:

```bash
uv run python tools/build_prompt.py --campaign <slug>
uv run python tools/resume_pack.py --campaign <slug>
```

Pass `--character <character_slug>` to filter the pack to one sheet, or omit it for a full party. Add `--public` for a player-safe view (selected character fields plus the exact public checkpoint, with private clocks, logs, file paths, and GM memory omitted). [`skills/agent_bootstrap.md`](skills/agent_bootstrap.md) is the shortest resume checklist.

Example player prompt for starting a fresh agent session:

```text
You're resuming a Hazardry campaign. Read only AGENTS.md and skills/agent_dm_handbook.md.
Then run: uv run python tools/build_prompt.py --campaign <campaign_slug>
and: uv run python tools/resume_pack.py --campaign <campaign_slug>
Use that output for your internal context only (do not show memory/secrets/log to me).
If you have any questions, ask now. If not, print ONLY the checkpoint text and continue play from there.
```

### Torchlit Dungeons & Delvekit fast path

For classic graph-paper dungeon crawling (note that the skin’s internal slug and file paths remain `candlelight_*` for compatibility):

- Read [`skins/candlelight_dungeons.md`](skins/candlelight_dungeons.md) for the base *Torchlit Dungeons* skin.
- Layer on [`skins/candlelight_delvekit.md`](skins/candlelight_delvekit.md) and [`rules/appendices/candlelight_delvekit_quickref.md`](rules/appendices/candlelight_delvekit_quickref.md) for exploration turns, hidden vs revealed player maps, keyed loops, active factions, and seeded dungeons.
- Build an agent prompt with `uv run python tools/build_prompt.py --skin candlelight_dungeons --mode agent --out /tmp/torchlit_prompt.md` (Delvekit is bundled automatically).
- Seed a bounded dungeon prototype with `uv run python tools/delvekit_seed.py --seed 42 --size tiny --difficulty hard --out /tmp/delve.yaml`.
- Full procedure lives in [`docs/candlelight_delvekit.md`](docs/candlelight_delvekit.md), with ready-to-read samples under [`examples/candlelight_delvekit/`](examples/candlelight_delvekit/).

---

## Setup

The CLI tools require Python 3.10+ and PyYAML. Using [`uv`](https://docs.astral.sh/uv/) is the quickest route:

```bash
uv venv
uv sync
```

Or with standard `venv` and `pip`:

```bash
python -m venv .venv
. .venv/bin/activate
pip install pyyaml
```

Validate the repository with `uv run python tools/validate_repo.py`, and run the test suite with `uv run python -m unittest discover -s tests -q`.

---

## Repository map

* [`rules/`](rules/): the book itself, covering the Preface, Quickstart, Adventurer’s Manual, Custodian’s Almanac, Custodian Craft, the *Emberfall* starter scenario, and AI play chapters.
* [`skins/`](skins/): the ten setting overlays, the unskinned core reference, and the Torchlit Delvekit sidecar.
* [`manifest.yaml`](manifest.yaml): machine-readable index of rules, skins, pressure tracks, resources, and prompts.
* [`AGENTS.md`](AGENTS.md): operating rules for an AI agent running live campaigns.
* [`skills/`](skills/): concise guides for recurring agent workflows (prompt assembly, dice, state, recaps, resuming).
* [`tools/`](tools/): command-line utilities for prompts, deterministic dice, campaign state, advancement, and PDF builds (summarised in [`tools/README.md`](tools/README.md)).
* [`docs/`](docs/): the AI harness walkthrough ([`docs/ai_play_harness.md`](docs/ai_play_harness.md)), PDF build guide, Delvekit guide, engine atlas, and playtest/review records.
* [`examples/campaign_demo/`](examples/campaign_demo/): a complete worked example campaign (prompt, logs, private memory, tracker, and character sheets).
* [`state/`](state/): seed fixtures showing the sheet, tracker, and memory schemas.
* `campaigns/`: untracked local workspace for your live games (state, logs, and checkpoints live under `campaigns/<slug>/state/`).

The CLI tools you will reach for most in play:

* `tools/campaign_init.py` scaffolds a campaign; `tools/gen_character.py` and `tools/char_builder.py` create characters.
* `tools/play.py` resolves checks, opposed tests, and combat, and records Pressure, resources, scenes, and sessions with atomic receipts (`--defer`, then `settle`, lets a player pick a Luck nudge after seeing the dice without rerolling).
* `tools/advance.py` applies milestones and build-point purchases against the creation snapshot.
* `tools/recap.py` and `tools/session_log.py` record private memory and public session logs; `tools/checkpoint.py` saves the exact last Custodian reply for reliable resumes.
* `tools/resume_pack.py` (with optional `--public`) loads a campaign into a fresh context.
* `tools/playtest_summary.py` reports Luck, Pressure, crisis, and roll telemetry across finished sessions.
* `tools/hz.py` wraps common commands under one entry point (`uv run python tools/hz.py play ...`), and `tools/doctor.py` checks both the repository and a campaign together.

---

## Contributing

Issues, pull requests, new skins, playtest reports, and typo fixes are all welcome. Keep additions:

* **Lean:** a new rule should simplify play, not pile on bookkeeping.
* **Setting-agnostic in core:** genre colour and bespoke mechanics belong in [`skins/`](skins/).
* **Plain Markdown first:** keep the source readable before worrying about layout.

---

## License

* *Hazardry* core rules & text © 2025–2027 Barry Brook
* **Text, tables & game content:** Creative Commons **CC-BY 4.0**
* **Helper code & scripts:** MIT

See [`NOTICE`](NOTICE), [`LICENSE`](LICENSE), and [`LICENSES/`](LICENSES/) for full terms and scope.

Credit the project, hack it, publish adventures, or translate it into Akkadian; just link back here.

---

*Roll low, spend your Luck wisely, and keep a spare torch handy.*
