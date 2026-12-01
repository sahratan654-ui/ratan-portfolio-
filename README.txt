SAKSHAM KARN PORTFOLIO - STATIC SITE
Upload this whole folder to GitHub Pages, Netlify, Vercel or Cloudflare Pages.
  index.html                       the website
  assets/saksham-karn.jpg          your photo
  assets/Saksham_Karn_Resume.pdf   your resume
  assets/og-image.png              social share preview image
FILL IN AFTER DEPLOYING
This archive includes a responsive layout polish and reduced background animation intensity. Test on desktop and mobile before sharing.
1. Social preview: in index.html replace YOUR-SITE-URL in og:image and twitter:image with your deployed domain (include https://). Do not use the placeholder in production.
2. Contact form: create a free form at formspree.io, then paste its URL into FORM_ENDPOINT (search "OWNER CONFIG" in index.html)
3. Wazuh screenshots: put images in assets/ and list them in SHOTS, e.g. ['assets/wazuh-1.png']. Sanitise first: remove IPs, usernames, hostnames.
4. Sample report: put a sanitised PDF in assets/ and set REPORT_URL.
5. Certificate links: add { 'Certified in Ethical Hacking Assessments': 'https://...' } to CERT_LINKS.
6. Recommendations: add real ones to RECS as {name, role, text}, with the person's permission.
7. Analytics (optional): add the snippet from a privacy-friendly tool such as Plausible or GoatCounter before </head>.
Anything left empty is simply hidden, so nothing shows up broken.
