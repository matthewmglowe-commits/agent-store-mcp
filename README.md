# Glowe Agent Store (remote MCP server)

Public-records and website checks for agents: contractor license + insurer (TX/WA/OR), USDOT carrier insurance + renewal (FMCSA), email spoofing + registered look-alike domains, store, site, Texas business, email and domain checks. Read-only. Free key 25 calls/day; $19/mo for 5,000.

- Endpoint (streamable HTTP): `https://api.glowewebsites.com/mcp`
- Auth: `Authorization: Bearer <API key>` (also `X-API-Key`). Free key, 25 calls/day: https://api.glowewebsites.com/agent/keys . Paid: $19/month for 5,000 calls.
- `initialize` and `tools/list` need no key; every tool call does. All tools are read-only (public records or one public page load).

Claude Code:
```
claude mcp add --transport http glowe https://api.glowewebsites.com/mcp --header "Authorization: Bearer YOUR_KEY"
```

## Tools
- `contractor_license_check`: Is this contractor licensed, active and insured? Live state records for Texas (TDLR electrical, A/C, sign, appliance contractors), Washington (L&I registration + liability insurer, agency, policy expiry, bond) and Oregon (CCB license + insurer, coverage, expiry, bond).
- `usdot_carrier_check`: Trucking carrier check by USDOT number, live from FMCSA: active or not, for-hire, MC number, trucks (power units), drivers, city/state, the liability insurer on file, coverage, filing date and the next renewal (the filing's anniversary), cancellation notice if any.
- `email_safety_check`: Can someone fake this company's email? Passive DNS check (3-9 s): SPF with the 10-lookup count, DKIM keys and size, DMARC policy, MTA-STS, BIMI, mail provider, a grade and fixes, plus which look-alike domains (typos, swapped or look-alike letters, other endings) are REGISTERED and can take email: the wire-fraud and invoice-scam setup.
- `store_check`: Is this online store real and active? Checks a store URL (Shopify, Etsy, WooCommerce, Squarespace, Wix, BigCommerce or any site): platform, live products, price range, newest product date, contact and policy pages, and a verdict (active / looks inactive / not a store / unreachable).
- `site_check`: Is this website live and in good shape? HTTP status, valid HTTPS, redirect chain, mobile viewport, page title and description, platform/CMS (WordPress, Shopify, Wix, Squarespace, Webflow, GoDaddy...), load time, and a short verdict.
- `business_lookup`: Look up a local business in Texas (968k places from Foursquare Open Source Places): best matches (up to 5) with address, city, state, ZIP, phone, categories, website (or none), lat/lon and a chain flag.
- `email_check`: Email deliverability check for an address or domain, from DNS only (under 1 s): can it receive mail, mail provider (Google Workspace, Microsoft 365, Zoho...), MX, SPF (all-qualifier, lookups), DMARC policy, DKIM on 28 common selectors, MTA-STS, BIMI, disposable / free / role-address flags, an A-F grade and the fixes.
- `ai_visibility_check`: AI visibility check for any public web page: reads robots.txt and says whether GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-SearchBot, PerplexityBot, Google-Extended, Googlebot, Applebot-Extended, CCBot and more may fetch it.
- `shopify_products`: Catalog and pricing snapshot of any Shopify store (1-3 s): products and collections count, price min / median / max and buckets, products on sale, in stock, top vendors, product types and tags, and the 10 newest products with price and link.
- `domain_report`: Is this domain established and safe to trust? One call: registry age, registrar, expiry and status (RDAP), TLS certificate (issuer, days left, hostname match), DNS (A, NS, MX, CAA), DNS and mail host, and risk flags (newly registered, expiring, on hold, no HTTPS).
- `web_presence`: How well does a local business show up online? From its website and DNS in one call (1-4 s): site live, HTTPS, mobile, speed, click-to-call, contact form, online booking / ordering, analytics, ad pixels, chat, reviews, social and Google / Yelp profiles linked, LocalBusiness schema, email authentication, a 0-100 score and the gaps worth fixing.

## Example prompts
1. Is Eco Star C G Construction LLC in Washington licensed and insured? When does its liability policy expire?
2. Check USDOT 1758904: is the carrier active, who insures it, and when does the policy renew?
3. Can someone spoof email from wacotitle.com? List the registered look-alike domains that can receive email.

Data: state contractor boards (TX TDLR, WA L&I, OR CCB), FMCSA, public DNS, Foursquare Open Source Places (Apache 2.0) for the
Texas business lookup. No person names, home addresses, carrier phones or emails are returned.
Contact: matthew@glowewebsites.com
