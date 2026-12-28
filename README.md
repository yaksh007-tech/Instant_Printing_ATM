# Instant Printing ATM (PrintATM)

A self-service printing kiosk: customers upload a document from their phone, choose print options on the kiosk, pay via UPI QR, and collect their printout — no operator needed.

## How it works

1. The kiosk displays a session QR code.
2. The customer scans it and uploads a document (PDF/DOCX) from their phone.
3. They pick pages, copies, colour/B&W, and single/double-sided options, with a live price estimate and document preview.
4. Payment is taken through a UPI QR code (Razorpay supported).
5. The server sends the job to the connected printer and shows printing/completion status on the kiosk.

## Tech stack

- **Client:** React 18 + TypeScript + Vite + Tailwind CSS, Framer Motion, Zustand, Socket.IO client, PDF.js
- **Server:** Node.js + Express + TypeScript, SQLite, Multer uploads, `pdf-to-printer`, LibreOffice-based office conversion
- **Payments:** UPI QR, Razorpay
- **Deploy:** Docker / Render (`render.yaml`, `Dockerfile` included)

## Project structure

```
client/   Kiosk + mobile-upload web app (React/Vite)
server/   API, session, payment, upload and printer services (Express)
```

## Running locally

```bash
npm run install:all   # install root, client and server dependencies
npm run dev           # run server + client together
```

Build for production:

```bash
npm run build
npm start
```

On Windows, `start.bat` launches the kiosk, and `install-autostart.ps1` can register it to start automatically.

## Environment variables (server)

Set these in `server/.env` (never commit it — it is gitignored):

| Variable | Purpose |
| --- | --- |
| `PORT` | Server port |
| `MOBILE_BASE_URL` | Public base URL customers use for mobile upload |
| `UPI_PAYEE_VPA` | UPI ID that receives payments |
| `UPI_PAYEE_NAME` | Payee display name |
| `RAZORPAY_KEY_ID` | Razorpay key ID (optional) |
| `RAZORPAY_KEY_SECRET` | Razorpay key secret (optional) |
| `RENDER_REMOTE_URL` | Remote/cloud printer bridge URL (optional) |

## Notes

Uploaded customer documents, local databases, `node_modules`, and build output are intentionally not part of this repository (see `.gitignore`).
