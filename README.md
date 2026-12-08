# Nexez Buyer plugin

Nexez Buyer helps ChatGPT, Codex, and Claude find published Nexez offers, compare candidates, and validate one exact checkout or negotiation before a buyer chooses a next step.

This is version `0.2.0`. Its ChatGPT tools do not move money, create orders, reserve inventory, submit terms, or contact sellers. The commerce-preparation workflow opens a real buyer-reviewed checkout or negotiation page, where the buyer explicitly approves any action.

## The beginner mental model

A useful AI plugin has two layers:

1. Skills teach the assistant how to reason through a task, which tools to use, and where to stop.
2. MCP gives the assistant controlled access to live Nexez data and dry-run validation.

ChatGPT uses the four ChatGPT skills in `openai-skills/` with `https://nexez.app/mcp/chatgpt`. Codex and Claude use `skills/` with the platform endpoint in `.mcp.json`. Do not substitute the platform endpoint for the ChatGPT endpoint: their output policies differ.

## What is included

| Component | Purpose |
| --- | --- |
| `.codex-plugin/plugin.json` | ChatGPT and Codex package metadata |
| `.claude-plugin/plugin.json` | Claude Code package metadata |
| `.mcp.json` | Connection to the public Nexez MCP endpoint |
| `openai-skills/` | ChatGPT discovery, validation, and explicitly buyer-reviewed commerce workflows |
| `skills/find-offers` | Search and directory browsing workflow |
| `skills/compare-offers` | Evidence-based comparison workflow |
| `skills/complete-commerce` | Hosted buyer-review preparation for actual checkout or negotiation |
| `skills/book-appointment` | Open times and a booking dry run for sellers who book on Nexez (platform server only) |
| `skills/validate-purchase` | Checkout and negotiation dry-run workflow |
| `evals/cases.json` | Stable scenarios for checking routing and safety |

The ChatGPT MCP server is `https://nexez.app/mcp/chatgpt`; the platform server for Codex and Claude is `https://nexez.app/mcp`. Version 0.2 adds exact-offer comparison and hosted commerce preparation to the existing tools:

- `nexez_search`
- `nexez_directory`
- `nexez_get_page`
- `nexez_compare_offers`
- `nexez_prepare_commerce`
- `nexez_validate_checkout`
- `nexez_validate_negotiation`

No API key is required for these public tools.

The endpoint supports the stateless MCP `2026-07-28` protocol and the 2025-era handshake used by clients that have not opted into the new protocol yet. The seven tools above are served on both endpoints. The platform endpoint adds three appointment tools (see Appointments below). Every tool publishes explicit read-only, non-destructive annotations: none of them writes anything, though `nexez_prepare_commerce` returns a link to a page where the buyer can.

## Safety boundary

The ChatGPT discovery surface exposes published reads and non-reserving dry runs. Discovery and validation results strip purchase, contact, approval, and submission routes. The dedicated `nexez_prepare_commerce` tool may return only its validated first-party buyer-review URL. Resource checks that require an inventory hold are reported as unavailable read-only rather than executed. Checkout validation never charges, and negotiation validation never submits.

The separate platform endpoint may return handoff information, and resource validation there can acquire a temporary inventory hold. It is not interchangeable with the ChatGPT surface.

After a validation dry run, the assistant must say: `This was a dry run. Nothing was charged or submitted.`

## Try it with Claude Code

With Claude Code installed, start a local development session from the repository root:

```bash
claude --plugin-dir ./plugins/nexez-buyer
```

Then try:

```text
Find a photographer near Austin on Nexez.
```

Validate the package before distributing it:

```bash
claude plugin validate ./plugins/nexez-buyer
```

The `.mcp.json` file is discovered automatically by Claude Code.

## Try it with ChatGPT

The package already contains the registered development connection used for testing. To test it in another ChatGPT account or workspace:

1. Enable developer mode in ChatGPT.
2. Create an app or connector that points to `https://nexez.app/mcp/chatgpt`.
3. Test the seven tools and their schemas, and upload the four ChatGPT-specific skills from `openai-skills/`.
4. Record the account-generated connection ID, which starts with `plugin_asdk_app`.
5. Replace the development connection ID in `.app.json` with the ID for that account or workspace.

The upload package for the OpenAI Platform takes its server and sign-in settings from `openai/mcp.json.txt`, placed at the package root as `mcp.json`. The file keeps a `.txt` name in this repository because the Claude plugin directory refuses a sign-in MCP config from organizations that are not Verified; rename it when building the upload package. The Platform reads sign-in settings from the package only. `docs/nexxi-authentication.md` in the Nexez repository records what was tested.

Public publication uses the OpenAI plugin submission portal. Submit `https://nexez.app/mcp/chatgpt` directly as a new MCP-backed plugin. Do not submit the development connection ID as the public integration.

## Data and privacy

The plugin sends only the arguments required for the selected tool to the selected public MCP endpoint (`/mcp/chatgpt` for ChatGPT, `/mcp` for Codex and Claude). Search text, filters, listing slugs, offer keys, and buyer-provided validation details can be processed by Nexez to return public offer data or a dry-run result. Buyer email, references, contact details, and requested terms are optional and must be sent only when the buyer supplied them for that validation.

Nexez records limited service telemetry for security, rate limiting, reliability, and aggregate agent analytics. Public listing content can be returned to the assistant. The ChatGPT surface does not itself charge a payment method, create an order, reserve inventory, submit negotiation terms, or contact a seller. Actual checkout and negotiation require buyer approval on the hosted page. The separate platform resource validation may acquire a temporary inventory hold.

Read the [Nexez Privacy Policy](https://nexez.ai/privacy) and [Terms of Service](https://nexez.ai/terms). For help, use [Nexez Support](https://nexez.ai/support).

## License

This plugin bundle is available under the [MIT License](./LICENSE). The license applies only to the files in this plugin repository. The Nexez platform, services, trademarks, and other source code are not relicensed by this file.

## Example prompts

- Find an agent-ready web designer for a five-page site.
- Show me negotiable professional services near Chicago.
- Compare these offers for price, timing, and checkout readiness.
- Validate this exact offer before I continue to checkout.
- Check whether my budget and timeline fit the seller's negotiation rules.

## Release checklist

1. Validate both plugin manifests and both sets of four skills.
2. Confirm both endpoint variants initialize and lists exactly the expected public tools.
3. Run the automated package and MCP tests, then execute the model scenarios in `evals/cases.json` and preserve the results. These scenarios are not automatically run by the unit tests.
4. Test locally with Claude Code.
5. Register and test the MCP connection in ChatGPT developer mode.
6. Confirm the development ChatGPT connection ID without changing the safety boundary.
7. Review the public privacy policy, terms, support path, and store listing copy.
8. Submit to each marketplace only after the owner approves the final listing.

## Exact-offer comparison

`nexez_compare_offers` accepts `offers`, an array of 2-5 distinct `{slug, offer}` pairs resolved from discovery results. It reads published manifests, never checkout, and returns one comparison result per requested candidate. A failed or removed candidate remains an explicit error while successful candidates remain usable. Repeated listing reads are deduplicated.

Prices remain in their published currency and pricing model. Missing facts remain unknown. The tool does not convert currencies, calculate an all-in quote, guarantee availability, or declare a universal winner. Older server versions can fall back to individual `nexez_get_page` inspections.

## Upgrade rollout

This source bundle is a release candidate, not proof of a deployed server or updated marketplace installation. Deploy and verify the backend first, then refresh the ChatGPT connection tool catalog and upload the matching `openai-skills/` files. Publishing to the separate public plugin repository and submitting a marketplace update are separate release steps. Keep existing connection IDs until the account owner verifies the intended connection.

## Actual checkout and negotiation

`nexez_prepare_commerce` takes an exact `slug`, `offer`, and `intent` (`checkout` or `negotiation`). It checks the published offer, verifies standard checkout readiness with a forced dry run, and prepares a first-party hosted review URL. On the page, the buyer reviews current details, enters any required information, and explicitly approves checkout or a proposal. A negotiation check never evaluates the proposed price, so it cannot be used to find a seller's minimum. A proposal within seller rules may be accepted automatically. Payment details stay with the payment provider.

This is actual hosted commerce, not autonomous in-chat execution: generating the link does not submit, pay, reserve, or prove success. Private negotiation status and payment status are not available through this anonymous plugin. Resource-hold, staged-settlement, recurring, and original-provider checkout are outside this release's supported preparation flow. Proposed terms and buyer details are entered on the page, not encoded into the review URL.

## Native product integration

Compatible with native pickup, local-delivery, and digital product offers from PR #405. Comparison preserves public fulfillment and product metadata. ChatGPT validation accepts quantity, exact variant, and buyer-provided delivery ZIP. Checkout preparation validates these optional selections but deliberately does not encode them in the review URL; the buyer must re-enter and review them on the hosted page.

Standard product dry runs return before stock acquisition. Confirmed checkout may acquire a temporary tracked-stock hold, disclosed in review. Radius-only local delivery fails closed until the seller configures eligible ZIP codes. ACP/UCP tracked-stock completion is blocked until those protocols have an atomic hold lifecycle; hosted checkout remains the supported tracked-stock path. Stripe test-mode paid/expiry lifecycle and database integration still require end-to-end verification before release.

## What this release does not include

These were drafted alongside the plugin work but are separate commerce changes and are not part of this release:

- A database guard against stale editor saves overwriting newer product stock.
- Blocking tracked-stock and daily-capped products on the ACP and UCP checkout protocols.
- Refusing radius-only local delivery until a seller lists eligible ZIP codes.

Until they ship, do not describe any of them as present. Hosted checkout checks daily order counts but does not reserve daily capacity atomically, so commerce preparation fails closed for daily-capped product offers.

## Appointments

The platform server (`https://nexez.app/mcp`, used by Claude and Codex) also lists three appointment tools for sellers whose services book for a time on Nexez:

- `nexez_booking_options`: the services that book on Nexez and, for one service, its open times.
- `nexez_validate_booking`: a dry run of one booking, with an approval card of everything that would be sent.
- `nexez_validate_booking_note`: a dry run of attaching a note.

None of them creates a booking, a hold or a payment. The buyer confirms on the seller's booking page. The `skills/book-appointment` skill covers the workflow.

The ChatGPT server does not list these tools. OpenAI's plugin rules at the time of writing limit commerce to physical goods, so booking a service is left off that surface until that is settled with OpenAI.

## After a purchase or booking

Order status, negotiation status, and moving or cancelling an appointment all work from private links that Nexez sends to the buyer. This anonymous plugin has no access to them and does not ask for those links.
