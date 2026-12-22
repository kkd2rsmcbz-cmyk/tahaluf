# Tahaluf | تحالف

Arabic RTL static marketplace frontend connected to Supabase.

## Features
- Email/password authentication.
- Browse active service/equipment listings, search, and filters.
- Submit a listing for moderation (pending by default).
- Request a service from a specific listing.
- Post a customer request-for-quote to all active providers in its category.
- Providers with active matching listings can see matching customer requests and submit one quote per request.
- Customers can compare quotes, call the provider using the listing contact number, and accept an offer.

## Backend
Supabase project ID: `iucwyslpkktirtarxpge` (ap-south-1).
The browser uses a Supabase publishable key only. Never expose a service-role/secret key in frontend code.

## Render
Deploy as a Render Static Site. Publish directory: `.`. Build command: empty.

## Limitations before public launch
- Provider requests appear in the in-app request center when opened; there are no push, email, or SMS notifications yet.
- Listings remain pending until manually approved in Supabase; an admin moderation dashboard is not included.
- Image upload UI and full end-to-end browser testing with two real accounts are still required.
