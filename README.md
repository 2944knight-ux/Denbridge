# DENBRIDGE — Agricultural Marketplace

**Tagline:** Connecting Agriculture. Growing Opportunities.

DENBRIDGE is an independent Rwanda-born agricultural marketplace connecting farmers, cooperatives, suppliers, buyers, processors and agricultural service providers. It is a separate project from 2944KNIGHT LTD.

## Current website

The static GitHub Pages website now connects to Supabase using the public publishable key:
- Responsive homepage and eight agricultural categories
- Live product listing feed (only supplier-published listings appear)
- Search and district filters
- Email/password account registration and sign-in
- Supplier workspace to publish products and agricultural services
- Buyer workspace to save private buyer requests
- Direct buyer–seller transactions; DENBRIDGE does not collect or hold payments

## Database foundation

The connected Supabase project contains:
- `profiles` — each account's own profile
- `businesses` — supplier/cooperative/processor/service-provider profiles
- `product_categories` — eight marketplace categories
- `product_listings` — supplier-owned listings
- `buyer_requests` — private requests owned by each buyer
- `todos` — a temporary public-read connection-test record

Row Level Security is enabled on every public table. Public visitors can read categories, active business profiles and published listings. Profiles and buyer requests are restricted to their owners. Sellers can manage only their own listings and business profiles.

A database trigger creates the profile and, for supplier-type accounts, the business profile when a new Auth user is created.

## Publish with GitHub Pages

1. Open **Settings → Pages** in this repository.
2. Choose **Deploy from a branch**.
3. Select branch `main` and folder `/(root)`, then save.
4. Wait for the Pages deployment. GitHub shows the public website URL on the Pages settings screen.

## Supabase Auth configuration

In Supabase Dashboard → Authentication → URL Configuration:
1. Set **Site URL** to the exact GitHub Pages website URL shown in this repository's Pages settings.
2. Add that same URL to **Redirect URLs**. Include the trailing slash if the Pages URL has one.
3. Keep email confirmation enabled for account safety. New users should confirm their email before signing in.

The website uses only the Supabase project URL and publishable key. Never put a Supabase secret key or service-role key in this repository or browser code.

## Current limitations / next stages

- The database and account flow are implemented, but a real end-to-end signup/login test still needs to be completed on the published website.
- No supplier verification workflow or admin moderation dashboard yet. Suppliers can currently publish their own listings; buyers should independently verify products and sellers.
- No image uploads, in-app messaging, quotation chat, mobile app, escrow or payment processing yet.
- Buyer requests are private to the buyer account; supplier responses/quotation workflow is a later stage.
- Before a wider public launch, add privacy policy, terms of use, reporting tools, backup/recovery procedures and stronger operational moderation.
- Test on Android and desktop before inviting real users.

## Brand direction

- Forest green: `#145C3A`
- Leaf green: `#A8D66D`
- Harvest gold: `#EFC66B`
- Soft background: `#F5F7F1`
