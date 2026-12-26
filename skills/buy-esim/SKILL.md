---
name: buy-esim
description: Help the user choose and buy a SimplySIM travel data eSIM for a trip, ending with a secure Stripe payment link. Use when the user wants mobile data abroad, a travel eSIM, a roaming alternative, or asks about SimplySIM plans, prices or coverage for a country or region.
---

# Buy a SimplySIM travel eSIM

Use the `simplysim` MCP tools. Never guess plan ids, prices or answers; read them from the tools or ask the user.

## Already a customer?

These tools sell new eSIMs only. If the user already has a SimplySIM eSIM and wants more data or more days, do not sell them a second one by default. Tell them to sign in to their SimplySIM account on the website or in the app and open that eSIM:

- **Top up:** most plans can have more data added to the same eSIM.
- **Extend:** unlimited plans can have 3 or 7 more days added.
- **Auto top-up:** can add data when the eSIM runs low, and can be turned off at any time.

The account shows which of these their eSIM supports. Offer a new eSIM if theirs cannot be topped up or extended, or if they are going somewhere it does not cover.

## Flow

1. **Phone.** Ask which phone they will use and call `check_device` before recommending a plan. Confirm the matching model with them, read out any note, and remind them the phone must be eSIM-capable and network-unlocked.
2. **Destination.** Ask where they are travelling if not stated, then call `search_destinations`. For multi-country trips, consider regional plans (for example Europe).
3. **Plans.** Call `get_plans` with the destination slug and currency (GBP or EUR). Ask how long the trip is and roughly how much data they use, then recommend two or three plans with price, data, validity and coverage. Mention that plans are data-only (no calls or SMS) and that hotspot sharing is allowed. Use the data guide below if they are unsure.
4. **Basket.** Call `create_basket`, then `add_to_basket` with the chosen `plan_id`. Keep the `basket_token` private and reuse it for every basket call.
5. **Codes.** If the user has a promo or referral code, call `apply_code`. Do not try codes the user did not give you.
6. **Checkout questions.** Ask the user, and wait for real answers:
   - Is the trip for **leisure or business**?
   - What **date** do they need the eSIM from?
   - Is the **phone** still the one checked in step 1, and is it network-unlocked? If it has changed, call `check_device` again.
7. **Payment link.** Call `get_checkout_link` with the answers and `device_compatible: true` once the user has confirmed. Give the user the `checkout_url`. They pay on Stripe in their own browser and enter their own email there; the eSIM and a setup guide are emailed to them.
8. **Follow up.** If asked, call `get_order_status` with the same `basket_token`.

## Data guide

Rough estimates only. Say so, and suggest the next size up if the user is between two.

| Use | What it covers | Data per day |
|---|---|---|
| Light | Maps, messages, email | about 0.3GB |
| Medium | Social media, browsing, some calls over apps | about 1GB |
| Heavy | Video, hotspot, working away | 2GB or more, or an unlimited plan |

## When a plan starts

The plan's days begin when the eSIM first connects at the destination, not on the day it is bought. The user has 180 days from purchase to start using it, so buying ahead is fine for trips inside that time. If the trip is further away, suggest buying nearer the date.

## Rules

- Show prices exactly as returned, including currency. Prices include VAT; any code discount is confirmed on the Stripe page.
- Never ask for or handle card details. Payment only happens on the Stripe page.
- Never invent device compatibility. If `check_device` finds no match, tell the user and ask them to check their phone's settings for an eSIM option before continuing.
- If a tool returns an error, explain it plainly and offer the next step.
