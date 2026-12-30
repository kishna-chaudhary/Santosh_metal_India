# Santosh Metal India

Responsive B2B steel and metal product portfolio with product inquiries via WhatsApp and EmailJS.

## Deployment

Production site: https://santosh-metal-india.vercel.app/

Deploy updates from the repository root with `vercel deploy --prod --yes --project santosh-metal-india`. The Vercel project is currently deployed from local source; automatic deployments on GitHub pushes require connecting the GitHub repository in Vercel.

## Email inquiries

The inquiry forms send email directly from the page through the EmailJS REST API; they do not open Gmail or another email app. EmailJS settings are in the `EMAILJS` configuration object in `index.html`.

Configure the EmailJS template (`template_fc3r05a`) with:

- **To Email:** the fixed business address from `BUSINESS.EMAIL` in `index.html`. Keep this recipient fixed; do not use visitor-provided input as the recipient.
- **Subject:** `{{subject}}`
- **Reply To:** `{{reply_to}}`
- **Message body:** `{{message}}`

The message includes the product, grade, dimensions, quantity, customer name and phone, optional email, and delivery notes. Keep the EmailJS Public Key in the page configuration (it is intended for browser use); never add an email password or private API key. Restrict allowed origins in EmailJS to `https://santosh-metal-india.vercel.app` and any future custom domain.
