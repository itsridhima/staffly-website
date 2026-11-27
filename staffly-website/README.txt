Staffly website
===============

OPEN IT
Double-click index.html. It opens in your browser. Nothing to install.
Fonts load from Google Fonts, so use an internet connection for the exact look.

PUT IT ONLINE
Upload index.html to any static host: Netlify Drop, Vercel, GitHub Pages or Hostinger.

FORMS
The "Request a worker" form and the "I'm looking for work" form do not send anything yet.
To connect them: open index.html, find  const LEAD_ENDPOINT = "";  near the top of the
<script> section, and put your form service URL between the quotes
(for example a Formspree or Google Apps Script URL).
Both forms send JSON with "type": "outlet" or "type": "worker".
