# Pykupz Digital | Website

A modern business website for **Pykupz Digital**, rebuilt independently from Squarespace using Next.js, React, TypeScript, and Tailwind CSS.

- **Website:** [pykupz.in](https://pykupz.in) (verify live availability)
- **Developer:** [Leo Varghese](https://github.com/Leo-Varghese)
- **Hosting:** Vercel
- **Project:** Business website

## Overview

The website provides a digital presence for Pykupz Digital, with structured content for company information, services, portfolio entries, blog posts, and business enquiries. Its codebase supports ongoing maintenance and deployment without depending on the original Squarespace implementation.

## Technology stack

| Technology | Use |
| --- | --- |
| Next.js (App Router) | Routing and application framework |
| React | User interface |
| TypeScript | Typed application code and content |
| Tailwind CSS 4 | Styling and responsive layouts |
| Vercel | Deployment and hosting |
| GitHub | Source control |
| Microsoft 365 | Existing business email infrastructure |

## Features and content

- **Services:** Service content maintained in `data/services.ts`.
- **Portfolio:** Project entries maintained in `data/projects.ts`.
- **Blog:** Post entries maintained in `data/posts.ts`.
- **Company details:** Shared site information in `data/site.ts`.
- **Page copy:** Maintained in the corresponding routes and components under `app/`.
- **Contact form:** Validates required fields and opens the visitor's email application with an enquiry addressed to the business mailbox.
- **Custom-domain deployment:** Intended for `pykupz.in` and `www.pykupz.in` through Vercel.

## Contact form and business email

**Enquiry address:** `business.support@pykupz.in`

The contact form uses an **email-client workflow**, not a server-side email service:

1. A visitor completes the form.
2. Required fields are validated in the browser.
3. The website opens the visitor's configured email application with the business address.
4. The visitor must review and send the email from that application.

**Important:** Clicking the website form does **not** guarantee an email was sent or delivered. The project does not currently claim backend email delivery, automated confirmations, a stored enquiry database, or server-side delivery logs. The recipient mailbox is part of the company's existing Microsoft 365 email setup, separate from Vercel hosting.

## Project structure

```text
app/                    # Routes and page content
data/
  site.ts               # Company and site details
  services.ts           # Service information
  projects.ts           # Portfolio entries
  posts.ts              # Blog entries
public/images/
  brand/                # Approved brand assets
  services/             # Service imagery
  projects/             # Portfolio imagery
  blog/                 # Blog imagery
```

## Run locally

**Requirements:** Node.js and npm.

From the repository root:

```bash
npm install
npm run dev
```

Visit `http://localhost:3000`.

### Production checks

```bash
npm run lint
npm run build
npm start
```

Run commands only if the corresponding scripts exist in `package.json`.

## Deploy to Vercel

1. Push the code to a GitHub repository.
2. In Vercel, select **Add New > Project** and import that repository.
3. Use the detected **Next.js** framework settings.
4. Deploy first to the temporary `vercel.app` address and test the site.
5. Only after verification, add `pykupz.in` and `www.pykupz.in` under Vercel domain settings.
6. Apply only the website DNS records that Vercel requests and verify both website and email operation.

The documented email-client contact workflow requires no server-side email API credentials. Check the actual application before assuming that no other environment variables are needed.

## DNS and Microsoft 365 precautions

The website must coexist with existing Microsoft 365 mail services. Do **not** replace nameservers or remove/overwrite existing mail-related MX, SPF/TXT, DKIM, or Autodiscover records merely to deploy the site. Do not commit private DNS exports or credentials. Use the current DNS instructions from the hosting provider for website records only.

## Editing content and assets

| Content | Location |
| --- | --- |
| Company details | `data/site.ts` |
| Services | `data/services.ts` |
| Portfolio | `data/projects.ts` |
| Blog | `data/posts.ts` |
| Page copy | Relevant file under `app/` |

Put approved images in the appropriate `public/images/` folder. The original build used a CSS-based brand mark because the official logo asset was unavailable; replace it with an approved official logo when provided.

## Security and repository hygiene

- Never commit secrets, passwords, tokens, private DNS exports, or Microsoft 365 credentials.
- Keep `.env*`, dependencies, and build output excluded using `.gitignore` as appropriate.
- Check `git status` and review changes before pushing.
- Preserve existing mail DNS settings during website deployments.

## Known limitations

- The contact form relies on the visitor's email client and does not confirm delivery.
- Content changes are made in source files; this README does not claim a CMS or admin dashboard.
- The CSS-based brand mark may need replacement with the official logo.

## Possible future improvements

These are **ideas, not implemented features**:

- Server-side contact delivery with spam protection and confirmation handling.
- A content management interface for non-developers.
- Expanded accessibility, SEO, analytics, and automated tests.
- Screenshots and a short product walkthrough in this README.

## Development credit

Developed as a website project by **[Leo Varghese](https://github.com/Leo-Varghese)**. Review this attribution before publishing to ensure it accurately reflects contributions and ownership.

## License

No license is asserted here. Check for a separate `LICENSE` file before assuming reuse or redistribution rights.