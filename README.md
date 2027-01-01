# I AM ANUBHAV'S PLAYGROUND

## Included
- Dark neon responsive playground and seven Love Calculator modes.
- Result share and download features.
- Supabase insert integration: each generated result is sent to `love_calculations`.
- Private Admin screen with Supabase email/password login and latest-record viewer.

## Supabase setup required
1. The app contains your Supabase Project URL and publishable key. A publishable key is designed for browser use; never put a secret/service-role key in this file.
2. In Supabase SQL Editor, open `supabase-policies.sql` and replace `admin@example.com` with the exact email address you will use for admin login. Run the SQL.
3. In Supabase Dashboard → Authentication → Users, create/invite your admin user using that same email. Do not enable public sign-ups for this project.
4. Confirm the `public.love_calculations` table has these columns: `id uuid`, `created_at timestamptz`, `mode text`, `person1_name text`, `person2_name text`, `person1_dob date`, `person2_dob date`, `score int2`, `result_label text`.
5. RLS must remain enabled. The SQL allows anonymous INSERT only; admin SELECT is restricted to the configured authenticated email.
6. Upload `index.html` to the root of your GitHub Pages repository. Keep `supabase-policies.sql` private if desired; it contains no secret but includes your admin email after customization.

## Important
- The website displays a notice that names and DOB for DOB Match are saved.
- This is a static GitHub Pages app. The public insert endpoint is protected by RLS, but public visitors can still submit fabricated rows or spam requests. Before scaling up, add an Edge Function with rate limiting / bot protection and server-side validation.
- The Admin link is not the security boundary. Supabase Auth + RLS is. Do not add a service-role key to the website.


## Cloud connection fix
The REST insert request sends the Supabase publishable key in the `apikey` header only. It does not send the publishable key as a Bearer user access token.


## Admin dashboard features
- Statistics are calculated from the latest 500 records fetched by the admin page, not all-time totals if the table exceeds 500 rows.
- Search, mode/date filters, 25-row pagination, and CSV export of currently filtered records are included.
- Visitor counts are not included; unique names are not unique visitors.
