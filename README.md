# Santosh Metal India

Responsive B2B steel and metal product portfolio with product inquiries via WhatsApp and EmailJS.

## Deployment

The workflow in `.github/workflows/deploy-pages.yml` deploys the static site to GitHub Pages whenever changes are pushed to `main`. Set the repository's Pages source to **GitHub Actions**. The project site URL is `https://kishna-chaudhary.github.io/Santosh_metal_India/`.

## Email inquiries

The inquiry forms send email directly from the page through the EmailJS REST API; they do not open Gmail or another email app. EmailJS settings are in the `EMAILJS` configuration object in `index.html`.

Configure the EmailJS template (`template_fc3r05a`) with:

- **To Email:** the fixed business address from `BUSINESS.EMAIL` in `index.html`. Keep this recipient fixed; do not use visitor-provided input as the recipient.
- **Subject:** `{{subject}}`
- **Reply To:** `{{reply_to}}`
- **Message body:** `{{message}}`

The message includes the product, grade, dimensions, quantity, customer name and phone, optional email, and delivery notes. Keep the EmailJS Public Key in the page configuration (it is intended for browser use); never add an email password or private API key. Restrict allowed origins in EmailJS to the deployed site domain.
