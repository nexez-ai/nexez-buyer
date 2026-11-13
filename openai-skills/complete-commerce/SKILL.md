---
name: complete-commerce
description: >
  Prepare an exact Nexez offer for actual checkout or negotiation through
  a buyer-reviewed hosted page when the user asks to buy or propose terms.
metadata:
  version: "0.2.0"
---

# Complete buyer-reviewed commerce

Use `nexez_prepare_commerce` only after the buyer selects an exact published listing slug and offer key and asks to buy or negotiate. Supply `intent` as `checkout` or `negotiation`.

The tool prepares a first-party review link. It does not purchase, reserve, send a proposal, or authorize a payment. If the connected server does not list this tool, explain that commerce preparation is not available in that version. Do not invent a link or call an alternate endpoint.

## Workflow

1. Inspect the exact offer with `nexez_get_page` and resolve ambiguity before continuing.
2. Explain the seller, offer, published price and currency, and any unknown fees or requirements. A published price is not a final quote.
3. Call `nexez_prepare_commerce` for the requested intent. Do not send buyer contact details, payment details, or proposed terms to this tool.
4. Share only the tool-generated first-party `reviewUrl`, identifying it as a review page. Tell the buyer to review current terms and complete the approval there. The page may hand off to the seller's payment provider; payment details belong on that provider, never in chat.
5. For negotiation, the buyer enters the exact scope, price, timing, and contact details on the page. A proposal can be accepted automatically under seller rules, so the buyer must review and approve it before sending.
6. Do not claim a purchase or proposal succeeded from a prepared link. Only report completion when reliable action status is available. The current plugin does not read private negotiation or payment status.

## Boundaries

- Preserve the discovery tools' removal of arbitrary purchase, contact, and action routes. The only permitted commerce link is the first-party review URL returned by this dedicated tool.
- Never reconstruct routes from slugs, expose approval/status tokens, submit raw API requests, or bypass the hosted buyer review.
- Do not automate the buyer's approval or execute a real transaction as a test.
- If an offer is unsupported, unavailable, or requires a reservation hold, report the exact tool limitation rather than substitute an offer or create a hold.
- Preparation is not an immutable price quote or a preapproved proposal. The buyer must review the current offer and enter terms on the hosted page.

## Native product selections

For pickup, local delivery, or digital products, inspect published fulfillment and product facts. Use the exact variant id and buyer-requested quantity. When a delivery ZIP is required, ask for it and explain it will be sent to Nexez to check delivery eligibility. Never infer a postal code or choose a variant silently.

Checkout preparation accepts optional `quantity`, `variant`, and `deliveryPostalCode` for its forced dry run. These values are not embedded in the review URL: tell the buyer to select them again on the hosted page and review its current total. Preparation is not a saved cart.

A confirmed product checkout may temporarily reserve tracked stock until payment or expiry. Preparation and dry-run checks do not reserve stock. Availability can change. Do not claim that a listed delivery radius proves an address is eligible: only the checkout check decides. US shipped goods require published shipping rates and an eligible buyer-provided US address.

## US shipping and sales tax

For a shipped offer, explain that Nexez needs the buyer's name, street address, city, state and ZIP to validate shipping. Use `shippingAddress` only when the buyer has supplied or explicitly approved those details for Nexez. Never infer an address from other connected sources. Only the declared address fields are accepted; do not include phone numbers, email, payment details or credentials.

Preparation may validate that address but does not save a cart or put it in the review link. The buyer must re-enter and confirm the address on the hosted page. A dry-run total can exclude sales tax calculated later by Stripe. State that shipping/tax are final only on the payment provider's confirmation page. If tax settings or readiness cannot be verified, stop instead of describing tax as disabled.
