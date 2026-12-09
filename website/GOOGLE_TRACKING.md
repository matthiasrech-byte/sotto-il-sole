# Google tracking / SOTTO IL SOLE

The Astro website and Shopify checkout are two separate systems.

## Astro storefront
- The public GA4 ID is configured in the Astro layout: `G-V28JFQXH9Q`.
- To override the GA4 ID without another code edit, set `PUBLIC_GA4_MEASUREMENT_ID=G-...` in Netlify.
- The public Google Ads tag ID for **ALLE VÖGEL FLIEGEN HOCH** is configured in Astro: `AW-17860949390`.
- To override that ID, set `PUBLIC_GOOGLE_ADS_ID=AW-...` in Netlify. Ensure the value is correct; an existing Netlify variable overrides the code default.
- Changes to the Astro layout or Netlify environment variables require a redeploy.
- No Google Tag Manager (GTM-) container is installed through this integration. Do not add an overlapping `gtm.js` snippet.
- Cookiebot is the CMP. The Google Consent Mode v2 **default is denied**
  before Cookiebot loads. The Google tag is loaded only if the relevant
  Cookiebot category is granted (statistics for GA4, marketing for Ads).
- The Astro site sends GA4 `page_view` via Google tag configuration and
  the existing `view_item` and `add_to_cart` events through
  `sottoTrackingEvents`. No purchase event is sent here.
- Never add a second GA4/GTM tag for the same ID without checking for duplicates.

## Shopify checkout
- In Shopify, use the official **Google & YouTube** sales channel to connect
  the same GA4 property and Google Ads account and measure `purchase`
  after checkout. Configure Shopify consent/customer privacy separately.
- Verify campaign attribution across `sottoilsole.de` and the Shopify-hosted
  checkout, including cross-domain measurement/linker and click IDs.
- Mark exactly one Purchase conversion action as primary in Google Ads.
  Verify value, currency, transaction ID, and no duplicated purchase events
  using a controlled test order.
- Do not treat a successful past Meta/Shopify test order as proof that Google
  purchase measurement is working.

## Validation before advertising
1. With no Cookiebot consent: no Google tag request, no GA4/Ads events.
2. Statistics accepted: GA4 page_view + view_item on a product page.
3. Marketing accepted: Ads tag loads; Consent Mode ad_storage,
   ad_user_data and ad_personalization become granted.
4. Add a product to cart: GA4 add_to_cart fires once after success.
5. Start checkout and place a test order: Shopify produces only one Purchase
   conversion with correct value and currency in the intended Google account.
6. Validate using Google Tag Assistant, GA4 DebugView, and Google Ads conversion diagnostics.
7. Draft disclosures for Google Analytics are included in BOTH German and Italian privacy notices;
   review the wording with your legal/privacy adviser before activation.
   Consent-gated Google Ads marketing disclosures are now included in both notices.
   Review both notices for legal completeness before or during activation.

## Google Ads tag verification (Dec 2026)
- Marketing consent is required on the Astro website before Google Ads tag
  `AW-17860949390` is configured. With consent denied, the Ads tag will not
  be discoverable by a scanner that does not accept marketing cookies.
- The existing `/sotto-google-bridge.js` loads **one** gtag.js script for GA4
  and Ads where permitted, and calls `gtag('config', adsId)` once. Do not copy
  the external AW snippet into the layout or install it again via GTM.
- Check the published `data-ads-id` attribute in the footer script; if it is
  blank or differs, inspect Netlify `PUBLIC_GOOGLE_ADS_ID` and redeploy.
- In a clean browser, accept Statistics + Marketing, then use Google Tag
  Assistant (`https://tagassistant.google.com/`) to look for both
  `G-V28JFQXH9Q` and `AW-17860949390`.
- Checkout purchase tracking remains managed by Shopify's Google & YouTube
  integration. No separate AW purchase event was added on the Astro site.
- An Ads campaign not serving is not *necessarily* caused solely by a tag
  warning; check ad policy, budgets/bids, and campaign eligibility separately.

## Basic Consent Mode: early tag initialization (Dec 2026)
- The Google bridge is now initialized in the HTML `<head>`, immediately
  after the Consent Mode v2 default-denied command and Cookiebot script.
  This improves the likelihood of timely detection on the campaign landing
  page. It does NOT turn on the advanced consent mode.
- The bridge still loads `gtag.js` only with the corresponding Cookiebot
  consent (statistics for GA4; marketing for Ads), so no Google measurement
  request is made before opt-in. The layout must contain this bridge exactly
  once; do not insert Elias' separate `gtag.js` snippet or GTM container.
- Check the published document's `<head>` and verify the tag is absent with
  marketing/statistics refused; test accepted categories with Tag Assistant.
- A Google Ads 'untagged landing page' warning can be stale or caused by
  consent-restricted crawling. An early Basic Mode tag does not guarantee
  Google's crawler will detect it without consent.
- **Advanced Consent Mode was assessed but not enabled**: Google's Advanced
  setup transfers cookieless pings even with consent denied. Any switch
  requires a legal/privacy review and updated disclosures before activation.

## Sanity content redeploy (2026-12-09)
A new production build was requested after publishing text updates in Sanity.
This documentation-only change intentionally triggers Netlify's Git-linked
build; it does not change application code or tracking configuration.
