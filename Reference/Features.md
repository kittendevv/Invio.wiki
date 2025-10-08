# Features

A concise list of what Invio does today.

Invoices
- Create, edit, delete, duplicate
- Draft → Sent/Published → Paid flow
- Public share link per invoice (no login for recipients)
- Overdue status derives automatically from due date (unless Paid)
- Per-line items with notes; discount as amount or percentage; tax as per‑line or invoice‑level
- Currency per invoice (default from Settings)

Rendering & Export
- HTML and PDF generation share the same templates
- PDF via browser‑grade rendering (Puppeteer/Chromium) with pdf‑lib fallback
- XML exports: UBL 2.1 (PEPPOL BIS Billing 3.0) and Factur‑X/ZUGFeRD 2.2
- Optional embed XML inside the generated PDF as an attachment

Templates
- Built‑in: Professional Modern, Minimalist Clean
- Install additional templates from a remote manifest (YAML/JSON)
- Update installed templates using stored manifest URL; built‑ins protected from delete

Customers
- Create, view, edit, delete customers
- Country code, city, postal code fields supported

Settings
- Company details, currency, country code, tax ID, logo
- Branding (default template, highlight color)
- Payments (methods, bank account, terms, default notes)
- Tax defaults (rate, prices include tax, rounding mode)
- Advanced invoice numbering pattern and toggle
- XML export defaults (profile, embed in PDF/HTML)
- Export & backup tooling

Demo Mode
- Writable sandbox that auto‑resets from a pristine DB on a schedule

API + Auth
- Admin API behind Basic Auth
- Public routes for shared invoices and XML profiles
- Login endpoint issues a JWT for the frontend’s secure cookie

Admin UI (Fresh)
- Invoices list with filter/search, view, edit, publish, duplicate, download
- Customers list + CRUD
- Settings with sections (Company, Branding, Appearance, Templates, Payments, Tax, Numbering, XML, Export)
- Public invoice view with download buttons
