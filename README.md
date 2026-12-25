# Tumbas Nasi

A web-based rice-ordering dashboard for a dorm, built with HTML, CSS, JavaScript, Google Sheets, and Google Apps Script.

**Live page:** https://tumbas-nasi.netlify.app/

## Features

- Order form for morning (`Isuk`), afternoon (`Awan`) and evening (`Sore`) meals across the week
- Order summary and total price to confirm before sending
- Today's orders per meal time, with names and the staff on duty
- Weekly payment recap with portions and totals per person
- Price per portion and rice details loaded from the sheet settings
- WhatsApp links to cancel an order or confirm a payment
- Monthly recap (planned)

## Project goal

To help my dorm improve meal order management, reduce daily coordination confusion and keep a structured weekly record, without a separate backend server.

1. A user picks meals in the order form on the page.
2. The page sends the order to a Google Apps Script Web App.
3. The data is kept in Google Sheets.
4. The Web App returns JSON, and the page renders the dashboard.

## Setup

```bash
git clone https://github.com/rachelliacs/tumbasnasi.git
cd tumbasnasi
```

There is nothing to install. This repository does not include the Apps Script code or the Google Sheet. To use your own, change `REPORT_URL` in `index.html` to your Web App URL.

## Usage

Open `index.html` in a browser. It connects to the Web App set in `REPORT_URL`, so submitted orders are sent there, including test orders.

## Deployment

The live page is hosted on Netlify. The repository also has a GitHub Actions workflow that deploys every push to `main` to GitHub Pages.

## Project files

| File                           | Purpose                                |
| ------------------------------ | -------------------------------------- |
| `index.html`                   | Page layout, styles and scripts        |
| `.github/workflows/static.yml` | Deploys the site to GitHub Pages       |
| `README.md`                    | Project documentation                  |
