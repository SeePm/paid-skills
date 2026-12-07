---
name: media-setup-check
description: First-time setup check for a new or empty ad account, before the first campaign spends. Asks the few questions that decide the setup, then checks account settings that cannot be changed later, measurement (pixel or tag, server events, deduplication, which conversion feeds bidding, values), defaults that quietly widen delivery, and what bidding and audiences need to start. Returns ready, fix or missing per item, launch blockers first. Read-only. Use when an account is new, has no spend history, is being rebuilt, or before launching a client (cuenta nueva, primera configuración, antes de lanzar, revisar el píxel, medición, buenas prácticas).
metadata:
  version: 0.1.0
---

# Media setup check

An audit reads results. A new account has none, so the question here is different: when the first campaign spends, will the platform buy the right result, measure it once and correctly, and spend it where it was meant to go?

Mistakes are cheapest now. Some cannot be fixed later without opening a new account (on several platforms, the currency and time zone), and every day of wrong measurement trains bidding on the wrong signal.

## 1. Ask first

Read whatever holds the client's context before asking (a brief, a CRM, meeting notes). If `media-brief` already ran, use it. Then ask only what is missing, one question at a time:

- **The real outcome** and where it lands: an online purchase, a form, a call, a WhatsApp chat, a booking, a sale closed later in a CRM.
- **The sales cycle**: minutes, days or months. It sets the attribution window and whether results must come back from the CRM.
- **Markets and currency**: which countries, which currency the business reports in, which time zone it reads days in.
- **Special categories**: housing, employment, credit or financial products, social issues, elections or politics. They restrict targeting by law and must be declared.
- **What already exists**: the website platform and tag manager, an analytics property, customer lists, an older ad account with history.

## 2. Check, per platform

Read the settings, not results. The platform pages list what each one documents:
- Google Ads: [references/google-ads.md](references/google-ads.md)
- Meta: [references/meta-ads.md](references/meta-ads.md)

For any other network, the same five areas apply. Find each one's equivalent and say where you could not.

**Account.** Currency and time zone match the business, and you know which of them can still change. Billing works and spending limits will not stop delivery on day one. Business and domain verification are done where the platform asks for them. The right people have access, through a business account rather than one person's login.

**Measurement.** This is the area that matters most.
- The tag or pixel is on every page and fires the outcome event. Test it with the platform's own test tool, not by reading the code.
- Server-side events, if any, carry the same event id as the browser ones, so the platform counts each result once.
- The event that feeds bidding is the real outcome or the closest step to it. Page views and add-to-carts only report.
- Purchases send a value and currency. Leads send a value if one lead is worth more than another.
- Results that close offline have a way back, for example a CRM import.
- The counting setting and the attribution window fit the sales cycle.
- Consent is handled where the law requires it, and the platform receives the consent signal.

**Delivery defaults.** List the settings that widen delivery past what someone would choose on purpose, and decide each one deliberately:
- extra networks or placements
- location matching on "interest" instead of presence
- automatically applied recommendations
- audience or placement expansion

**Ready to learn.** Can the bid strategy learn on the planned budget? It needs enough results of the chosen event, per campaign, per week. If it can't, start on the step above in the funnel and say so. Audiences exist to seed and exclude (site visitors, customer lists, current customers). Brand terms are excluded from campaigns where they should not be, and there is a naming convention a report can be grouped by.

**Policy.** Anything in the client's category that needs certification or will be limited: health, finance, alcohol, gambling, the special categories above.

## 3. Report

One table per platform:

| Area | Item | Status | Evidence | Fix |

Status is **ready**, **fix** or **missing**:
- **missing** means you could not check it. Say why.
- Evidence says verified (you read the setting or saw the test event), inferred, or said by someone.

Order the items:
1. **Launch blockers**: anything that measures the wrong thing or counts it twice, plus settings that cannot be changed later.
2. Settings that waste the first weeks of budget.
3. Everything else.

End with the three fixes to make before the first campaign goes live. Every fix is a proposal: show exactly what would change and let the person decide.

## With tools

Connected to a live account (SeePM, a platform's own MCP, or a reporting connector), read the settings directly and use the platform's test-event tools where they are exposed. Without a connection, ask for screenshots of these pages: account settings, billing, conversion or event setup, the tag's test view, and one campaign's settings.

Once the account has spent for a few weeks, `media-audit` takes over.
