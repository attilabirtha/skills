# Skills

Reusable AI-agent skills maintained by Attila Birtha.

This repository is structured as a multi-skill catalog. Each skill lives in its own folder under `skills/` and can be copied, installed, or referenced independently by Codex, OpenClaw, Claude Code, Cursor, or other coding agents.

## Available Skills

### `proclick-price-offer`

Generate ProClick-style commercial offer PDFs using the look and feel of the ProClick agency presentation.

Path:

```bash
skills/proclick-price-offer
```

Run directly:

```bash
cd skills/proclick-price-offer
python3 scripts/generate_offer.py --output outputs/proclick_offer.pdf
```

Install for Codex:

```bash
gh skill install attilabirtha/skills proclick-price-offer --agent codex --scope user
```

Then invoke:

```text
Use $proclick-price-offer to create a branded ProClick commercial offer PDF.
```

### `proclick-servers`

Connect to Proclick's servers (`services-proclick`, `agents-proclick`)
and the `birtha` home server over SSH via the `ssh-mcp` toolset.

Path:

```bash
skills/proclick-servers
```

Requirements: the `ssh-mcp` MCP server configured with
`~/.config/ssh-mcp/config.toml`, access to the headscale tailnet, and
SSH key / password credentials (see the skill's `README.md`).

Then invoke:

```text
Use $proclick-servers to check the servers / run a command / transfer files.
```

### `proclick-presentation`

Create proClick-branded presentations, ecommerce use-case decks, and implementation plans. Includes the base brand book, design tokens, official logos and photography, and slide layout guidance.

Install for Codex:

```bash
gh skill install attilabirtha/skills proclick-presentation --agent codex --scope user
```

Then invoke:

```text
Use $proclick-presentation to create a branded presentation from my brief.
```

The skill provides brand and composition guidance; use the host’s presentation authoring tools to generate the deck. Standalone commercial offer PDFs remain covered by `proclick-price-offer`.

### `proclick-branding`

Use the shared proClick identity, brand tokens, and official assets across collateral.

### `birtha-writing-style`

Draft email and WhatsApp messages in Attila’s voice using the channel-specific references.

## Maintaining a skill in Codex

From this checkout, link each skill you edit into the user discovery directory. Reconcile and move aside any existing installation of the same name first.

```bash
mkdir -p ~/.agents/skills
ln -s "$PWD/skills/proclick-price-offer" ~/.agents/skills/proclick-price-offer
```

Codex reads the checked-out branch through the link. Commit and push changes to share them. Colleagues using the GitHub CLI install can check for updates with `gh skill update proclick-price-offer --dry-run`.

## Repository Layout

```text
skills/
  birtha-writing-style/
  proclick-branding/
  proclick-presentation/
    SKILL.md
    AGENTS.md
    agents/openai.yaml
    assets/
    references/brand-book.md
    references/slide-layouts.md
    references/sources.json
  proclick-price-offer/
    SKILL.md
    AGENTS.md
    agents/openai.yaml
    assets/
    scripts/
    requirements.txt
  proclick-servers/
    SKILL.md
    AGENTS.md
    README.md
```

## Adding A New Skill

Create a new folder under `skills/<skill-name>/` with:

- `SKILL.md` for Codex-compatible instructions
- `AGENTS.md` for generic AI-agent usage
- optional `agents/openai.yaml`
- optional `assets/`, `scripts/`, `references/`
- optional `requirements.txt` for Python dependencies

Keep each skill self-contained so agents can copy or use only the folder they need.
