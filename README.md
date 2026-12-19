# AetherMind Studio Website

A responsive static website for the AetherMind Studio developer brand.

## Pages
- `index.html` — Home
- `apps.html` — App portfolio
- `about.html` — About the studio
- `contact.html` — Contact details
- `privacy.html` — General privacy policy template

## Before publishing
1. Replace `YOUR_EMAIL@example.com` in `contact.html` and `privacy.html` with a real, monitored support email address.
2. Review `privacy.html` carefully. It is a general template, not a legal guarantee. Update it to match the actual data collection, processing, SDKs, hosting, and retention practices of the website and each app.
3. Update app descriptions and statuses as projects change. Do not imply an app is available until it is published.
4. Test every page on mobile and desktop.
5. If you add analytics, embedded media, forms, advertising, or third-party scripts, update the privacy policy and any required disclosures.

## Free hosting with Cloudflare Pages
1. Create a GitHub repository and upload the contents of this folder to its root.
2. In Cloudflare, open **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Select the repository.
4. Choose **Framework preset: None**. Leave the build command empty. Set the build output directory to `/` (or `.` if the interface requires it).
5. Deploy. Cloudflare will provide a free `*.pages.dev` address.
6. Open the live address and test all pages. You can later use that public URL in your Google Play developer profile where appropriate.

This is a static site; it does not require a backend or paid domain.
