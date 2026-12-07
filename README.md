# Receipt Scanner

Snap or upload receipts on your phone, let AI read them, and export everything to Excel, so nobody has to type up receipts for expense claims again.

Built for a small business that was copying paper receipts into spreadsheets by hand every month.

## Features
- **Upload or take a photo** of one or more receipts (mobile-friendly, with a button to save the photo to your album)
- **AI extraction** with Google Gemini 2.5 Flash: store name, date, every line item (qty × unit price), subtotal, tax, total, payment method
- **Review and edit** results in a card/table view before exporting
- **Export to Excel** (.xlsx) in one click
- Images are **compressed in the browser** before upload to stay under API size limits

## How it works
```
Browser (UploadZone) ── compress image ──► /api/scan (Next.js route)
                                              │
                                              ▼
                                   Gemini vision → structured JSON
                                              │
                                              ▼
                     ReceiptTable / ReceiptCard ──► ExportButton → xlsx
```
The Gemini API key stays on the server (route handler); the browser never sees it.

## Tech stack
Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 · Google Gemini API · SheetJS (xlsx)

## Run locally
```bash
npm install
echo "GEMINI_API_KEY=your_key_here" > .env.local
npm run dev
```
Open http://localhost:3000.

## Project structure
```
src/
  app/api/scan/route.ts   # server endpoint: receives image, calls Gemini
  components/             # UploadZone, ReceiptCard, ReceiptTable, ExportButton
  lib/vision.ts           # Gemini prompt + response parsing
  lib/excel.ts            # xlsx generation
  lib/types.ts            # Receipt / ReceiptItem types
```
