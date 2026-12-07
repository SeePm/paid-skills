# Meta: what to check before the first campaign

Facts Meta documents publicly. Check the current Business Help Center when something looks off; Meta renames objectives and defaults often.

## Account
- Set the ad account's **currency and time zone** right when it is created; changing either later closes the account and creates a new one, and ads on the old account stop running. [Meta Help](https://www.facebook.com/business/help/291404291014138)
- Keep the ad account, Page, Instagram profile and pixel (dataset) in one **business portfolio**, and add people to the portfolio with the assets assigned to them. [Meta Help](https://www.facebook.com/business/help/1710077379203657)
- **Verify the website's domain** in the business portfolio; it controls who can edit links and content pointing to the site. [Meta Help](https://www.facebook.com/business/help/286768115176155)
- Ads need a payment method; when the account spending limit is reached, ads pause until it is changed, reset or removed. [Meta Help](https://www.facebook.com/business/help/2135167003399680)

## Measurement
- Install the **Meta pixel** and, where possible, the **Conversions API**. When both send the same event, they must share an **event id** (and event name) so Meta deduplicates them; without it, results double. [Meta Developers](https://developers.facebook.com/docs/marketing-api/conversions-api/deduplicate-pixel-and-server-events)
- Use **standard events** (Purchase, Lead, CompleteRegistration…) for the outcomes; Purchase requires a **value and currency**. [Meta Help](https://www.facebook.com/business/help/402791146561655) [Meta Developers](https://developers.facebook.com/docs/meta-pixel/reference)
- **Event Match Quality** in Events Manager shows how well the customer information parameters sent with server events match them to Meta accounts; better parameters raise it. [Meta Help](https://www.facebook.com/business/help/765081237991954)
- Check events with **Test Events** in Events Manager before launch. [Meta Help](https://www.facebook.com/business/help/2040882565969969)
- Lead campaigns on instant forms get leads inside Meta; sending lead stages from a CRM back to Meta (Conversions API for CRM, with the conversion leads goal) lets delivery learn which leads convert. [Meta Developers](https://developers.facebook.com/docs/marketing-api/conversions-api/conversion-leads-integration)

## Delivery defaults
- **Advantage+ placements** deliver across all available placements, and **Advantage+ audience** reaches people beyond the audience someone defined. Decide on purpose which are on. [Meta Help](https://www.facebook.com/business/help/965529646866485) [Meta Help](https://www.facebook.com/business/help/273363992030035)
- The **attribution model and setting** are chosen per ad set, and results are not comparable across ad sets with different models; keep one across ad sets you plan to compare. [Meta Help](https://www.facebook.com/business/help/460276478298895)
- **Special ad categories** (financial products and services, employment, housing, social issues, elections or politics) must be declared on the campaign; they limit audience options, and political ads also need authorization. [Meta Help](https://www.facebook.com/business/help/298000447747885)

## Ready to learn
- An ad set usually leaves the learning phase after about **50 results in the week** after its last significant edit. An infrequent optimization event keeps it learning limited; with a rare event at the bottom of the funnel, start on a more frequent step. [Meta Help](https://www.facebook.com/business/help/112167992830700) [Meta Help](https://www.facebook.com/business/help/269269737396981)
- Create the custom audiences to use or exclude before launch: website visitors, customer lists, people who engaged with your content. [Meta Help](https://www.facebook.com/business/help/744354708981227)
