# PULS — launch landing page

A static, responsive launch page for **openpuls.app**.

## Principles
- No stock photography, fabricated product screenshots, invented user counts, testimonials or launch dates.
- Editorial typography and a restrained palette: ink, warm off-white and PULS pink `#ff3d6e`.
- No third-party analytics, tracking pixels, external form services or backend dependencies.
- The current CTA is intentionally informational; no email addresses are collected until a real, privacy-conscious waitlist endpoint is configured.

## Deploy to Cloudflare Pages
1. Create a separate GitHub repository, e.g. `openpuls-website`.
2. Upload the contents of this folder to its root.
3. In Cloudflare: Workers & Pages → Create → Pages → Connect to Git.
4. Select `openpuls-website`.
5. Framework preset: **None**. Build command: leave empty. Build output directory: `/` (or `.` if prompted).
6. After the first deployment, add `openpuls.app` as a custom domain in the Pages project.
7. Follow the DNS instructions Cloudflare displays. Do not change records for other services.

This is a static site: no build step and no hosting server required.
