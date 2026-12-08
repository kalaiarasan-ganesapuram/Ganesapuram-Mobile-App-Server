# Ganesapuram Mobile App Server

Express API for **G One**. Salesforce is the system of record (client-credentials OAuth). Deployed at `https://ganesapuram-mobile-app-server.vercel.app/`.

## Stack

- Node ≥18, Express, jsforce/axios to Salesforce REST v63.0
- Zoho Mail (OTP), Weather API, Thirukural API, Telegram error reporting
- Rate limit: 60 requests / minute

## Commands

```sh
cp .env.example .env   # fill SF_*, ZOHO_*, JWT_SECRET, etc.
npm run dev            # nodemon
npm start
```

## Layout

| Path | Role |
| --- | --- |
| `src/index.js` | App wiring, routes, global Telegram error hook |
| `src/config/constants.js` | Shared IDs aligned with Apex `Constants` (do not put new secrets here — use env) |
| `src/services/salesforce.js` | Auth token cache, SOQL (`soqlEscape`), member/list/image/session helpers |
| `src/services/otp.js` / `zohoMail.js` | OTP issue + email |
| `src/services/telegram.js` | Failure notifications |
| `src/routes/*.js` | HTTP surface |

## Routes

| Prefix | Notes |
| --- | --- |
| `/api/member` | OTP, list, profile, session-check, push-token, heartbeat, image, error-log |
| `/api/community` | Events, calendar, birthdays, news, trip register |
| `/api/bluemoon` | Trips, roster, bookings; admin status/receipts/trips/lines (session + admin flag) |
| `/api/quiz` | Login/register, questions, submit, warnings, answersheet |
| `/api/weather`, `/api/kural` | Proxies |
| `/api/notifications` | Disabled unless `NOTIF_SECRET` is set |
| `/health` | Liveness JSON |

## Hard rules

- `JWT_SECRET` required in every real deploy (OTP tokens). `NOTIF_SECRET` required to enable notification endpoints.
- Always `soqlEscape` user input before interpolating into SOQL.
- Blue Moon admin routes must verify session headers and `IsBlueMoonAdmin__c` — never trust the client flag alone.
- Keep field names aligned with Salesforce / the mobile client (`Member__c`, trip/billing objects).
- Do not document or paste live credentials into markdown.
