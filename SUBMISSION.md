# Nexez Buyer publication draft

This file contains the copy and reviewer instructions for the 0.2 release candidate. It is not a claim that either marketplace has approved or published the plugin.

## Public listing

- Name: Nexez Buyer
- Short description: Find public Nexez offers and validate current requirements.
- Category: Business & Operations
- Website: https://nexez.ai/agents
- Support: https://nexez.ai/support
- Contact email: support@nexez.ai
- Privacy policy: https://nexez.ai/privacy
- Terms: https://nexez.ai/terms
- ChatGPT MCP server: https://nexez.app/mcp/chatgpt
- Claude MCP server: https://nexez.app/mcp
- Authentication: Optional. Every public tool works signed out. Sign-in is OAuth through the settings in `openai/mcp.json.txt` and only unlocks `nexez_account_status`.
- Transport: Streamable HTTP

### Long description

Nexez Buyer helps people discover public products and services published by Nexez merchants. Search by need, location, category, budget, readiness, trust, verification, or negotiation support. Inspect structured listing details and compare candidates using current published facts.

When a buyer chooses an exact offer, the plugin can dry-run offer or proposed-term validation to surface the current price, requirements, readiness, and seller rules. Discovery and validation results never return a purchase, booking, seller-contact, approval, or submission route. The dedicated commerce-preparation tool returns only a first-party hosted buyer-review URL. The ChatGPT surface never charges, creates an order, reserves inventory, submits negotiation terms, or contacts a seller. Every validation clearly states that nothing was charged or submitted.

## Starter prompts

- Find a highly rated photographer near Austin for under $500.
- Show me negotiable professional services near Chicago.
- Compare agent-ready website design offers for price and delivery time.
- Validate this exact offer before I continue to checkout.
- Check whether my budget and timeline fit this seller's negotiation rules.

## Tool annotations

All seven ChatGPT tools are non-destructive and open-world: they retrieve public marketplace data or perform a forced dry run against a public Nexez service.

| Tool | Annotation justification |
| --- | --- |
| `nexez_search` | Retrieves public matching listing and offer facts. The ChatGPT surface removes purchase, contact, and action routes. |
| `nexez_directory` | Retrieves the public Nexez directory. The ChatGPT surface removes purchase, contact, and action routes. |
| `nexez_prepare_commerce` | Inspects an exact offer, checks standard checkout readiness in a forced non-reserving dry run when requested, and generates a first-party review URL. The tool itself never submits or pays; the buyer approves on the page. |
| `nexez_compare_offers` | Reads 2-5 exact published offers with per-candidate errors; never runs checkout or reserves inventory. ChatGPT output is sanitized. |
| `nexez_get_page` | Retrieves one public structured listing by slug. The ChatGPT surface removes URLs, contact details, approval credentials, and executable actions. |
| `nexez_validate_checkout` | Forces `dryRun: true` server-side. The ChatGPT surface returns readiness facts without a checkout route, approval token, or handoff. |
| `nexez_validate_negotiation` | Forces `dryRun: true` server-side. The ChatGPT surface returns rule evaluation without a contact route, approval token, or submission handoff. |

One tool needs a note for reviewers: `nexez_prepare_commerce` writes nothing itself, but it returns a link to a first-party Nexez page where the buyer can complete a checkout or send a proposal. It is the only tool that returns a transactional link.

The three appointment tools on the platform server are not part of the ChatGPT surface and are not submitted here.

## Reviewer setup

No account, credentials, MFA, private network, or special configuration is required for the seven public tools. An eighth tool, `nexez_account_status`, appears when account sign-in is on for the server and only reports whether the buyer has connected a Nexez account; a reviewer who wants to test it needs a Nexez buyer account. For ChatGPT, connect `https://nexez.app/mcp/chatgpt` and scan the seven tools. The public fixture data currently includes the listings `PAWRA PET CARES` and `Kismet Pros`.

Upload the four ChatGPT-specific skills from `openai-skills/`. They instruct the model not to reconstruct intentionally omitted links, contact details, credentials, or actions through another tool.

Run all cases in `evals/cases.json`, including mixed-currency comparisons, partial failures, and the resource no-hold boundary. Record actual model-run results separately from automated unit-test results.

## Release notes

Nexez Buyer 0.2.0 release candidate adds bounded exact-offer comparison and blocks inventory-hold fallback on the ChatGPT surface. The plugin combines four buyer workflows with a public, no-auth MCP server. It searches and reads published Nexez offers and performs offer or proposed-term checks only as forced dry runs. The ChatGPT surface strips purchase, booking, seller-contact, approval, and submission routes from discovery and validation results. Only the dedicated preparation tool returns a first-party buyer-review URL. No ChatGPT tool directly charges, creates an order, reserves inventory, submits terms, or contacts a seller. The buyer can complete actual checkout or negotiation through the hosted review page after explicit approval. Resource checks requiring a hold return an explicit read-only limitation.

## Availability decision

Initial ChatGPT availability: United States. Expand only after Nexez support and legal readiness are confirmed for additional countries.

## Publication state

- ChatGPT and Codex: version 0.2.0 was approved by OpenAI and published from the OpenAI Platform on 2026-11-27. It replaced the published 0.1.0.
- Not uploaded: the no-match rule in both `find-offers` skills (say Nexez has no match, do not substitute sellers from web search or another marketplace). It was added after 0.2.0 was published, so the package in ChatGPT does not carry it. The next upload needs a new version number and another review. Until then the ChatGPT server covers the same case from its side: an empty `nexez_search` or `nexez_directory` result carries `nexez_policy.no_match`.
- Reviewer and test listings (`merchant-nexez-demo-studio`, `merchant-nexez-wallet-checkout-test`) have `exclude_from_catalog` set in production since 2026-11-28. They stay published and reachable by slug, and no longer appear in search or the directory.
- Claude: private connection tested and public plugin submitted for review.

### Commerce review notes

Test standard checkout and negotiation review, cancellation, edits, repeated clicks, expired validation, and uncertain network results with mocks or test fixtures only. Never complete a live purchase or send a real seller proposal to test the plugin. Resources, staged-settlement, recurring, and original-provider checkout are not supported by the new preparation tool. Publication requires actual ChatGPT connection refresh and marketplace review; this source change does not update the installed plugin automatically.

## OpenAI upload package

The ZIP uploaded to the OpenAI Platform is assembled from this folder, not uploaded as is:

- `.codex-plugin/plugin.json`, with `mcpServers` pointed at `./mcp.json`, the `apps` key removed (the uploader rejects a package that carries `.app.json`), and the `interface` keys and `extensions` block from `openai/review.json` merged in.
- `openai/mcp.json.txt` placed at the package root as `mcp.json`.
- `openai-skills/` placed at the package root as `skills/`.
- `assets/` and `LICENSE`.

The two checkout test cases name the listing `nexez-agent-negotiation-lab` by its slug, on purpose. A checkout page is only prepared for a seller whose payment setup is complete, and that listing is one of the few that is. It is not in marketplace search, so a test case that searched for it by name would fail. The search, read and compare cases use pet care, which search does return.

`openai/review.json` holds what the Platform reads from the package for review: the five test cases, the three negative cases, the commerce statement, release notes and the countries. The subtitle (`shortDescription`) must be 30 characters or fewer. Reviewer sign-in details and the demo recording are entered on the Platform's review form and never go in the package.
