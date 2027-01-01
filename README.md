# I AM ANUBHAV'S PLAYGROUND

A static, mobile-friendly entertainment website designed for free hosting with **GitHub Pages**.

## Included
- Dark + neon dashboard
- Love Calculator with seven modes
- WhatsApp greeting, copy greeting, native share and downloadable result image
- Optional consent checkbox UI
- No build step and no npm dependencies

## Publish free with GitHub Pages
1. Sign in to GitHub and create a **public repository** named `iam-anubhavs-playground` (or any name you prefer).
2. Upload all files from this folder to the repository's root. Keep `index.html` at the root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to finish publishing. GitHub will show the live URL in the Pages section.

If the repository is named `<username>.github.io`, the site URL will be `https://<username>.github.io/`. Otherwise it will usually be `https://<username>.github.io/iam-anubhavs-playground/`.

## Important: what this version does and does not do
This is a **front-end MVP**. The calculators, UI, and sharing buttons work in the browser. GitHub Pages is static hosting, so this build does **not** provide a secure database, real visitor analytics, or a private admin dashboard. The consent checkbox is currently a placeholder and does not save or transmit data.

To add real tracking and admin features later, connect a backend such as Supabase. Use server-side authorization and Row Level Security for admin records. Never place a Supabase service-role key or admin password in `index.html` or any public GitHub repository.

## Privacy
The current GitHub Pages build does not send entered names or dates of birth to a server. The calculator runs locally in the visitor's browser. Scores are for entertainment, not scientific predictions.
