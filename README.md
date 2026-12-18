# RARELY — website prototype

This is a responsive, static front-end prototype for RARELYSHOP.COM.

## Run locally
Open `index.html` in a modern browser. No build step is required.

## Included
- Responsive luxury dark/pink storefront
- Category filters and sample listings
- Item detail modal
- Demo seller listing form (new listings appear automatically in the prototype)
- Auction / Buy It Now presentation

## Important prototype limitations
- Listings are stored only in browser memory and disappear on refresh.
- No real user accounts, age/identity verification, database, checkout, bidding engine, shipping, seller payouts, or moderation backend.
- Buttons that would initiate real transactions are deliberately demo-only.
- The sample listings are fictional and sample photos are externally hosted.
- Before accepting real listings, establish and enforce category-specific policies, seller verification, item ownership/consent, privacy and safety controls. Obtain written payment-provider approval for every intended category, especially used personal-care goods and intimate apparel.

## Suggested production architecture
- Frontend: Next.js
- Database/auth/storage: Supabase or equivalent
- Hosting: Vercel
- Marketplace payments: provider that has explicitly approved the exact inventory categories and multi-seller payout model
- Age and identity verification: specialist provider integrated server-side
- Auctions: server-authoritative bidding, bid history, anti-sniping rules, payment authorization, and audit logs

Do not collect identity documents or payment details in this static prototype.
