PRO GAMING — Netlify starter files

FILES
- index.html: the complete gaming website and 10 playable games
- _headers: security headers for Netlify
- robots.txt: crawler instructions
- sitemap.xml: sitemap for Google

PUBLISH
1. Keep all four files together in one folder.
2. In robots.txt and sitemap.xml, replace YOUR-SITE-NAME with the exact Netlify subdomain you receive.
   Example: if your URL is https://pro-gaming-abc123.netlify.app, use that full URL.
3. Open https://app.netlify.com/drop and drag the folder onto the page.
4. Test the published site on desktop and mobile.

GOOGLE
1. Open https://search.google.com/search-console
2. Add your exact Netlify URL as a URL-prefix property.
3. Verify ownership using the method Google provides.
4. Submit sitemap.xml.
5. Use URL Inspection to request indexing.

SECURITY NOTES
- This is a static client-side site. It has no login, database, payment form, or server-side secrets.
- The CSP permits inline CSS and JavaScript because the site is a single self-contained HTML file. A stricter CSP would require moving CSS and JS into separate files and removing unsafe-inline.
- Security headers reduce some browser risks but cannot guarantee that a site is impossible to hack.
- Use a strong unique password and two-factor authentication on your Netlify account.
- Only upload files you trust. Keep a local backup.
- HSTS is included for Netlify HTTPS hosting. Do not use this header on a non-HTTPS custom host.
