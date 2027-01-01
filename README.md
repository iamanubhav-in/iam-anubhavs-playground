# I AM ANUBHAV'S PLAYGROUND — starter prototype

## What is included
- Dark + neon responsive dashboard
- Love Calculator UI with 7 modes:
  - Name Match
  - DOB Match
  - Question Match
  - Love Language
  - Friendship
  - Marriage Match
  - Crush Detector
- Fun score and verdict
- WhatsApp greeting, copy greeting/link, native share and downloadable result card
- No consent checkbox; names/DOB are used locally for the result only

## Run locally
Open `index.html` in a modern browser. For best clipboard/share behaviour, serve it over localhost:
- Python: `python -m http.server 8000`
- Visit `http://localhost:8000`

## Important current limitation
This is a front-end prototype. It does NOT yet send visitor records to a backend, provide real visitor counts, or implement a secure admin login. Names and DOB are not sent to a server or stored by this prototype. They are used in the browser to calculate and display the result only. Removing the checkbox does not add database storage or admin visibility.

## Backend setup next
1. Create a Supabase project.
2. Run `supabase-schema.sql` in the Supabase SQL Editor.
3. Add a server-side/Edge Function for consented result submissions and admin-only analytics.
4. Configure Supabase Auth for the admin account and enforce admin authorization server-side.
5. Add the Supabase project URL and anon key to the app. Never expose the service-role key in frontend code.
6. Deploy the static site to Vercel or another static host.

## Privacy and security
- Anonymous event analytics should avoid names, DOB, message contents and precise location.
- If identified result storage is added later, clearly tell visitors what is collected and why before collecting it.
- DOB is not included in the identified-results table; if DOB-based analytics is later needed, store a derived non-reversible compatibility bucket instead of raw DOB.
- Admin access must be enforced by Supabase RLS/Edge Functions, not by hiding an `/admin` URL or checking a password in JavaScript.
- Add a privacy notice and a deletion route before collecting identified records.
