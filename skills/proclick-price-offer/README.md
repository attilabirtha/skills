# ProClick Price Offer Skill

Reusable AI-agent skill for generating ProClick-style commercial offer PDFs: recurring PPC engagements, standalone audits, fixed-scope implementations or migrations, and contract appendices.

## Quick Start

Install dependencies:

```bash
python3 -m pip install -r requirements.txt
```

Generate a local sample PDF:

```bash
python3 scripts/generate_offer.py --output outputs/proclick_offer.pdf
```

For real client offers, the agent follows [the quotation procedure](references/odoo-quotation.md) to update company Odoo and link the quotation to the matching CRM opportunity and attach the reviewed PDF to both records. The standalone renderer only writes a local file.

## Files

- `SKILL.md` - Codex-compatible skill instructions
- `AGENTS.md` - generic instructions for OpenClaw, Claude Code, Cursor, and other AI coding agents
- `scripts/generate_offer.py` - ReportLab generator for the branded PDF
- `assets/` - ProClick logo and cover background assets

## Install For Codex

Install from GitHub:

```bash
gh skill install attilabirtha/skills proclick-price-offer --agent codex --scope user
```

Then ask:

```text
Use $proclick-price-offer to create a branded ProClick commercial offer PDF.
```
