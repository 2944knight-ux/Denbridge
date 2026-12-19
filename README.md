# DENBRIDGE — Agricultural Marketplace

**Tagline:** Connecting Agriculture. Growing Opportunities.

DENBRIDGE is an independent Rwanda-born agricultural marketplace concept connecting farmers, cooperatives, suppliers, buyers, processors and agricultural service providers. It is a separate project from 2944KNIGHT LTD.

## Website prototype

The current static website includes:
- Responsive homepage and brand introduction
- Eight agricultural categories
- Search and location filters
- Clearly labelled illustrative sample listings
- Supplier and buyer registration preview modal
- Direct buyer–seller transaction model (DENBRIDGE does not collect or hold payments)

## Run locally
Open `index.html` in a modern browser. No build tools are required.

## Publish with GitHub Pages
1. Open this repository's **Settings**.
2. Select **Pages**.
3. Under Build and deployment, choose **Deploy from a branch**.
4. Select branch `main` and folder `/(root)`, then save.
5. Wait for GitHub Pages to publish. The public URL will appear in Settings → Pages.

## Prototype limitations
- Registration forms are demonstrations only; they do not transmit or save personal data.
- Product cards are illustrative examples, not real offers or verified suppliers.
- Authentication, database, messaging, uploads and admin permissions are not connected yet.
- Before production, connect Supabase Auth and PostgreSQL, add and test Row Level Security policies, and validate all user input.
- Never put a Supabase service-role key in browser code. Use the publishable/anon key only with correctly configured RLS.
- Supplier verification must be evidence-based and must not be represented as a guarantee of product quality or delivery.

## Next development stages
1. Confirm company identity and public contact details.
2. Connect a separate Supabase project and database schema.
3. Implement secure supplier/buyer accounts and business profiles.
4. Implement listings, buyer requests and quotation workflow.
5. Add admin review tools, privacy notice, terms and reporting.
6. Test on Android and desktop before public launch.

## Brand direction
- Forest green: `#145C3A`
- Leaf green: `#A8D66D`
- Harvest gold: `#EFC66B`
- Soft background: `#F5F7F1`
