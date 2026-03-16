# OFAC Compliance Checker

OFAC sanctions screening plugin for Cursor. Built for developers working on fintech, payment processing, or KYC applications that need to comply with U.S. Treasury sanctions regulations.

## What It Does

Screen customer names against the OFAC Specially Designated Nationals (SDN) list directly from your IDE. Uses fuzzy matching to catch name variations and returns match scores, entity details, and sanctions program information.

## Tools

| Tool | Description |
|------|-------------|
| `ofac_screen` | Screen a single customer name against the SDN list |
| `ofac_screen_batch` | Screen multiple customer names in one request |

## Skills

- **screen-customer** — Screen a single name and get detailed match results with audit metadata
- **batch-screen** — Screen a list of names and view results in a summary table
- **compliance-check** — Review your codebase for KYC/AML compliance gaps and get integration suggestions

## Rules

- **sanctions-compliance** — Enforces OFAC screening best practices in fintech codebases: mandatory screening before account activation, audit trail requirements, 5-year retention, and re-screening on SDN list updates

## Installation

1. Copy or clone this directory into your Cursor workspace
2. Cursor will detect the `.cursor-plugin/plugin.json` manifest and `.mcp.json` config automatically
3. The MCP server (`@easysolutions906/mcp-ofac`) will be installed on first use via `npx`

## Author

easysolutions906
