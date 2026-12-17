# Amitek Speciality Coating Academy: Team Tools

Tools and documents for the Amitek applicator training event, 31 January to 3 February 2027, Jaipur.

Live site: https://drsourrabhbairwa.github.io/Amitek-Specialty-Coating-Academy/

## What is on the site

| Page | Folder | What it does |
|---|---|---|
| Home | `index.html` | Links to the three tools below. |
| Documents to Share | `documents/` | Brochures (English and Hindi), A3 posters, Instagram posts, stories and carousel, and ready WhatsApp messages. Each file has a Share button and a Download button. |
| Certificate Maker | `certificates/` | Type or paste the participant names and make an A4 landscape certificate for each person. Download one PDF, one PDF with all certificates, a ZIP of separate PDFs, or share on WhatsApp. |
| Invoice Studio | `invoice/` | GST tax invoices, proforma invoices and fee receipts as PDF files. Works fully offline. |

The shareable files themselves are in `files/`. The small preview pictures are in `thumbs/`.

## Notes

- Every page is a single HTML file with no server and no sign-in. Names, invoices and settings are kept only in the browser of the person who uses the tool.
- The Invoice Studio link moved from the site root to `/invoice/` when the home page was added. Saved invoices are kept, because the data stays in the same browser.
- The signature lines on the certificates are left empty on purpose, so they can be signed by hand after printing.
- The certificate number format (`AAC-2027-0001`) and the default date of issue (3 February 2027) can be changed on the Certificate Maker page.
- To update a brochure or poster, replace the file in `files/` with the same name. Keep the names unchanged so the links keep working.
