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
- `contractor_license_check`: Is this contractor licensed, active and insured? Live state records for Texas (TDLR electrical, A/C, sign, appliance contractors), Washington (L&I registration + liabilit
- `usdot_carrier_check`: Trucking carrier check by USDOT number, live from FMCSA: active or not, for-hire, MC number, trucks (power units), drivers, city/state, the liability insurer on file, cov
- `email_safety_check`: Can someone fake this company's email? Passive DNS check (3-9 s): SPF with the 10-lookup count, DKIM keys and size, DMARC policy, MTA-STS, BIMI, mail provider, a grade an
- `store_check`: Is this online store real and active? Checks a store URL (Shopify, Etsy, WooCommerce, Squarespace, Wix, BigCommerce or any site): platform, live products, price range, ne
- `site_check`: Is this website live and in good shape? HTTP status, valid HTTPS, redirect chain, mobile viewport, page title and description, platform/CMS (WordPress, Shopify, Wix, Squa
- `business_lookup`: Look up a local business in Texas (968k places from Foursquare Open Source Places): best matches (up to 5) with address, city, state, ZIP, phone, categories, website (or 
- `email_check`: Email deliverability check for an address or domain, from DNS only (under 1 s): can it receive mail, mail provider (Google Workspace, Microsoft 365, Zoho...), MX, SPF (al
- `ai_visibility_check`: AI visibility check for any public web page: reads robots.txt and says whether GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-SearchBot, PerplexityBot, Google-Ext
- `shopify_products`: Catalog and pricing snapshot of any Shopify store (1-3 s): products and collections count, price min / median / max and buckets, products on sale, in stock, top vendors, 
- `domain_report`: Is this domain established and safe to trust? One call: registry age, registrar, expiry and status (RDAP), TLS certificate (issuer, days left, hostname match), DNS (A, NS
- `web_presence`: How well does a local business show up online? From its website and DNS in one call (1-4 s): site live, HTTPS, mobile, speed, click-to-call, contact form, online booking 

## Example prompts
1. Is Eco Star C G Construction LLC in Washington licensed and insured? When does its liability policy expire?
2. Check USDOT 1758904: is the carrier active, who insures it, and when does the policy renew?
3. Can someone spoof email from wacotitle.com? List the registered look-alike domains that can receive email.

Data: state contractor boards (TX TDLR, WA L&I, OR CCB), FMCSA, public DNS, Foursquare Open Source Places (Apache 2.0) for the
Texas business lookup. No person names, home addresses, carrier phones or emails are returned.
Contact: matthew@glowewebsites.com
