# Matrix-Inspired Captive Portal

A customizable public Wi-Fi captive portal concept for cafés, parks, hotels, and other venues. The project pairs a Matrix-inspired interface with a safe, interactive preview and a service offer covering template customization, pfSense installation, and support.

> **Preview only:** the browser demo does not authenticate users or provide internet access. Never enter real credentials.

## Live demo

The public Vercel deployment is the customer-facing preview. It demonstrates the portal flow without connecting to a captive network. The **Get your portal** and **Package & Setup** links lead to the creator's LinkedIn profile:

[Open the live demo](https://matrix-captive-portal-demo.vercel.app/)

[Discuss a project on LinkedIn](https://www.linkedin.com/in/thecreatoralph/)

## Screenshots

These screenshots show the portal interface and example connection states. Payment and account details are redacted from the blocked-page image.

<table>
  <tr>
    <td width="50%"><img src="screenshots/login.png" alt="Matrix captive portal login preview"></td>
    <td width="50%"><img src="screenshots/faq.png" alt="Matrix captive portal FAQ"></td>
  </tr>
  <tr>
    <td width="50%"><img src="screenshots/blocked.png" alt="Blocked connection page with payment details redacted"></td>
    <td width="50%"><img src="screenshots/success.png" alt="Successful connection page"></td>
  </tr>
</table>

## What the service includes

- A portal template customized to a venue's brand and access flow
- Installation guidance for pfSense Captive Portal
- Support during setup and launch

Rates, authentication options, and final scope are agreed per project.

## Preview features

- Matrix-style animated background and opening transition
- Postpaid and prepaid views for exploring the portal layout
- FAQ and package details
- A form submission notice that confirms no credentials were sent
- Vercel routing that sends visitor paths to the preview instead of legacy template pages

## Run locally

From the project directory:

```powershell
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000). The root page opens the preview. Audio playback begins after the first pointer or keyboard interaction because browsers commonly block autoplay.

## Deploy the preview on Vercel

1. Import this private GitHub repository into Vercel.
2. Select the **Other** framework preset.
3. Leave the build command and output directory empty.
4. Deploy and use the generated Vercel URL as the public demo link.

`vercel.json` serves the demo login and audio directly and redirects other visitor paths to the preview. The static preview is not a substitute for configuring a real pfSense portal.

## pfSense source templates

The repository also contains the original pfSense-oriented templates and assets. The login template uses pfSense placeholders such as `$PORTAL_ACTION$`, `$PORTAL_REDIRURL$`, and `$PORTAL_ZONE$`; a static host does not replace these values or provide captive-portal authentication.

For an actual installation, configure the Captive Portal zone, authentication or voucher behavior, and custom pages in pfSense. Back up existing settings first and test with a client on the configured network. Page names and available upload/redirect settings depend on the pfSense zone configuration.

## Repository and reuse

This repository is private because it contains full template source and legacy sample content, including customer branding, contact information, and a payment QR code. Vercel redirects other page paths to the demo, but a static demo cannot conceal its client-side source, and a public GitHub repository exposes every committed file. Before launching a sales demo, keep the full template repository private and deploy only a reviewed demo build; replace or remove customer-specific branding and payment/contact details before publishing any template.

No license is included. Do not redistribute or reuse the templates without written permission.
