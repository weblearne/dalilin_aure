# Dalilin Aure – Website, Admin & REST API

Marriage partner matching platform (personal + organization profiles). Plain **PHP 8.1+**, **MySQL 5.7+/MariaDB**, HTML, CSS, JS. No Composer required.
The website and the future mobile app use the **same JSON API** (`/api`).

## 1. Install (cPanel / VPS / XAMPP)
1. Upload the folder (e.g. to `public_html/dalilin_aure` or the domain root).
2. Create a database and import `database/dalilin_aure.sql`.
3. Edit `config/config.php`: `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASS`, and `BASE_PATH` (`''` at the domain root, `'/dalilin_aure'` in a sub-folder). Change `CRON_KEY`.
4. Make `uploads/` writable (755/775). Apache `mod_rewrite` is optional (pretty `/api/<route>` URLs); `api/?r=<route>` always works.
5. Admin: open **`/admin_controls`** → `admin@dalilinaure.com` / `admin123`. **Change it immediately** in *App settings → Admin login*.
6. Open **`include/app_setting.php`** and type your **Paystack, Flutterwave, virtual-account and SMTP mailer** keys, business IDs and passwords into the constants at the top of the file. These are never stored in the database or shown in admin.
7. In admin *App settings* set: App URL, colors (hex, e.g. `#3f6bc2`), Firebase, AI key, landing text.
8. Cron (hourly): `0 * * * * php /path/dalilin_aure/cron/reminders.php`
   (or a web cron hitting `https://yourdomain/cron/reminders.php?key=YOUR_CRON_KEY`).
8. Webhooks (shown in Settings → Payments / Virtual account):
   - Paystack: `/api/?r=webhook/paystack` (also credits Dedicated Virtual Account transfers)
   - Flutterwave: `/api/?r=webhook/flutterwave` (put the *secret hash* in FLUTTERWAVE_SECRET_HASH)
   - Custom/Topify-style provider: `/api/?r=webhook/va`

## 2. Folder structure
```
index.php                 Splash (2–3 s) + landing with online groom/bride images, Login / Register buttons
login/index.php           Phone (auto country code) or email → checks account → password. Unknown number → register
register/index.php        Personal / Organization (org name, RC no., address, logo, CAC). Auto country/state/LGA.
                          Already-registered email/phone → redirected to login with that value
forget_password/index.php 6-digit code by email → new password
logout/index.php
config/config.php         DB + base path only
include/app_setting.php   Bootstrap + YOUR KEYS: Paystack / Flutterwave / virtual-account / SMTP constants (edit by hand). Other settings load from DB
include/functions.php     Auth, lock rules, location rule, wallet, plan activation, uploads, notifications
include/payments.php      Paystack (default) → Flutterwave fallback → "not activated"; virtual accounts
include/fcm.php           Firebase Cloud Messaging HTTP v1 (service-account JSON from settings)
include/mailer.php        SMTP mailer (SSL/STARTTLS) + HTML email template
include/ai.php            AI support (Claude API), logs every chat, learns from admin knowledge base
include/layout.php        Dashboard shell (side nav, top nav, bottom nav) ; include/logo.php  SVG logo
api/index.php             REST API (web + mobile)
dashboard/                Home (stories, tutorials banner, partner grid)
partners/ partner/ organizations/ organization/ nearby/ subscribe/ wallet/ payment_callback/
transactions/ notifications/ profile/ tutorials/ support/ inbox/ chat/
my_partners/ connection_payments/   (organization only)
                          Every page is its own folder with an index.php. Links never mention
                          "index": pages link to each other as ../wallet/, ../partners/ and so on
admin_controls/           Separate admin login (index.php). Each admin page is its own folder:
                          dashboard/ users/ organizations/ partners/ plans/ transactions/ subscriptions/ chats/
                          ai_chats/ knowledge/ tutorials/ languages/ notifications/ settings/ impersonate/ logout/
cron/reminders.php        Expiry reminders every 12 h (push + email), expired reactivation pushes
assets/css/app.css        Design system (your tokens: Plus Jakarta Sans, radius, shadows, success/danger/warning) – --primary / --secondary come from the DB
assets/vendor/fontawesome Font Awesome 6 Free icons, bundled locally (no CDN, no emojis anywhere)
assets/vendor/chartjs     Chart.js 4.4.4 for the admin statistics charts (bundled locally)
assets/js/app.js          API client, cache-first loading, i18n, voice-over, modals, bottom sheet
assets/js/location.js     Countries + dial codes (250), states (all countries), all Nigerian LGAs
assets/data/*.json        Location data ; assets/img/logo.svg  Logo (groom + bride + heart)
database/dalilin_aure.sql Full schema + default settings, plans, languages, translations, AI knowledge
uploads/                  User files (script execution blocked by .htaccess)
```

## 3. Features (what is built)
- **Gender matching**: male users only see female partners and vice versa (personal + organization partners).
- **Free vs premium**: free users see blurred photos with the logo and a lock icon, name hidden; clicking opens the *Subscribe / Not now* pop-up. Pop-up also shows after every login for free users.
- **Premium**: photo slider, full name, state/LGA/address, WhatsApp button (`wa.me` with “Hello {name}, I am from {app}”), likes.
- **Likes**: everyone sees counts (sorted by likes); only premium can like; liked person/organization gets a push “{name} liked your profile”.
- **New member push**: every personal registration pushes “{name} joined {app}” to the FCM topic.
- **Location rule**: same country → “Kano”; different country → “Kano, Nigeria”, “Maradi, Niger”.
- **Filters**: country, state, LGA, source (personal/organization), package, age; sort by likes / newest / views. **Nearby** (GPS, radius from settings).
- **Organizations**: WhatsApp-status style row on Home; grid page; profile page with Regular/VIP partners.
  New org → dashboard shows *processing* with animated bar → admin approves → push + email “Congratulations…”.
  Org must have an **organization plan** to add partners; when it expires all its partners are locked for everyone.
  Org dashboard: totals, regular, VIP, available/unavailable, likes, views, requests, pending receipts, earnings; partner CRUD (one photo, name, phone, country, state, LGA, package, connect price).
- **Connect flow**: premium user taps an org partner → inbox opens with “I choose {name} as my partner” card → automatic reply with the price and the org’s bank details → user uploads receipt (no auto-reply) → org verifies → org taps *Send full information* → partner details card (phone, WhatsApp, address, photos). Text, images and **voice notes** both ways, push on every message.
- **Subscriptions**: plans per profile type from DB; *Pay now* opens a bottom sheet: **Pay with wallet** (debits balance, “insufficient” message with fund link) or **Pay online** (Paystack default → Flutterwave fallback → “not activated”). Success → push + email with plan details + female voice-over “Congratulations! Payment received…”.
- **Wallet card**: balance, virtual account number/bank/name, user type, plan, status, expiry, days remaining; fund by transfer or card.
- **Virtual account on registration**: provider set in admin (Paystack DVA, Flutterwave, or a custom “Topify-style” HTTP API).
- **Reminders**: 2 days before expiry push + email every 12 h; after expiry push every 12 h (for 30 days).
- **AI support**: floating support (robot icon) button; every message stored in `ai_chats`; admin can “Teach the AI” from real chats into `ai_knowledge`, which is injected into every answer. Falls back to keyword answers without an API key.
- **Languages**: 45 languages seeded; English + Hausa strings included; admin can translate any key. Languages without saved strings are auto-translated on the web. Voice-over uses the language’s TTS locale.
- **Video tutorials**: YouTube, Bunny Stream or MP4 (URL or upload) with thumbnails; banner on Home.
- **Dark / light mode**, profile update, 5 photos (main photo shown publicly), change password.
- **Performance**: every page loads its own data only when opened; responses are cached in `localStorage` and shown instantly, then refreshed silently; infinite scroll paging.
- **Admin** (`/admin_controls`): analytics home (8 KPI cards with week-on-week change, new-members line chart, money-in stacked bar chart with a table view, gender / premium / plan / location / payment-method breakdowns, most-liked partners, pending approvals and stuck payments), personal users (filter male/female, premium/free; credit/debit wallet, give/cancel plan, reset password, suspend, delete, create account number), organizations (approve/reject with reason, view CAC), partners sorted by gender / org / likes, plans per profile type, transactions (re-verify), subscriptions, inbox chats, AI chats + knowledge, tutorials, languages/translations, push broadcast, all app settings, **Enter user dashboard** (banner + “Back to admin”).

## 4. What needs your keys / your own integrations
| Item | Where | Note |
|---|---|---|
| Paystack / Flutterwave | `include/app_setting.php` (`PAYSTACK_*`, `FLUTTERWAVE_*`) | Admin → Settings → Payments shows Set / Not set and has a “Test connection” button |
| Virtual accounts | `include/app_setting.php` (`VA_*`, incl. business ID) | Paystack DVA must be enabled on your Paystack business. For your **Topify** integration choose *Custom* and adjust `va_create_custom()` in `include/payments.php` to its exact request/response fields; its webhook goes to `webhook/va` |
| Firebase push | Settings → Firebase | Paste the service-account JSON + project ID. Apps subscribe to topic `dalilin_all` and send their token to `device/token` |
| Email | `include/app_setting.php` (`SMTP_*`, `MAIL_FROM_*`) | Built-in SMTP client. To use your PHPMailer setup (as in MegaVibe / MNGMovies / Install Tracker), replace the body of `send_mail()` in `include/mailer.php` |
| AI support | Settings → AI support | Anthropic API key; model is editable |
| Landing images | Settings → Landing | Defaults are Unsplash URLs – replace with your own if you prefer |
| Colors | Settings → Theme | Defaults `#3f6bc2` / `#204690` (your design tokens). Changing them in admin re-colors the whole site, including hover and light tints |

## 5. REST API (for the mobile app)
Base: `https://yourdomain/api/?r=<route>` (or `/api/<route>` with mod_rewrite).
Auth: send `"client": "app"` to `auth/login` / `auth/register` to receive a **token**, then `Authorization: Bearer <token>`.
Response: `{ "status": true|false, "message": "...", "data": ... }` (+ `code`: `subscribe`, `insufficient`, `exists`, `org_pending`, `organization_inactive`, `location_required`).

| Route | Method | Purpose |
|---|---|---|
| `settings` | GET | App name, colors, logo, public keys, FCM topic, languages, active online gateway |
| `translations?lang=ha` | GET | UI strings for a language |
| `locations/countries`, `locations/states?country=NG`, `locations/lgas?state=Kano` | GET | Location pickers |
| `auth/check` {login, dial_code} | POST | Does the phone/email exist? (→ password or register) |
| `auth/login` {login, password, client, device, fcm_token} | POST | Login (token for app) |
| `auth/register` (multipart) | POST | Personal/organization registration |
| `auth/forgot`, `auth/reset` {login, code, password} | POST | Password reset |
| `auth/logout` | POST | Revoke token |
| `me` | GET | Current user + unread count |
| `device/token` {fcm_token} | POST | Save push token |
| `location/update` {lat,lng} | POST | For nearby |
| `profile/update`, `profile/password`, `profile/photos`, `profile/photo`, `profile/photo_primary`, `profile/photo_delete` | GET/POST | Profile & photos |
| `home` | GET | Organizations row, tutorials, `show_upgrade` |
| `partners` ?page,country,state,lga,source,package,min_age,max_age,org_id,sort | GET | Partner grid (lock rules applied) |
| `partners/nearby` ?lat,lng,radius | GET | Nearby partners with distance |
| `partner?id=` | GET | Partner details (counts a view) |
| `partner/like` {id} | POST | Like / unlike (premium) |
| `organizations`, `organization?id=` | GET | Organizations |
| `tutorials` | GET | Video tutorials |
| `plans` | GET | Plans for the user's profile type + wallet balance |
| `subscribe/wallet` {plan_id} | POST | Pay with wallet → returns `voice` text |
| `pay/status` | GET | Which online gateway is active |
| `pay/init` {purpose: subscription\|wallet_fund, plan_id \| amount, callback_url} | POST | Returns `authorization_url` |
| `pay/verify?reference=` | GET | Confirms and applies payment → `voice` |
| `wallet`, `transactions` | GET | Wallet card & history |
| `notifications`, `notifications/read` | GET/POST | Notifications |
| `inbox`, `chat/start` {partner_id}, `chat/messages?conversation_id&after_id`, `chat/send` (type text/image/voice/receipt + file) | GET/POST | Inbox |
| `chat/verify_payment`, `chat/reject_payment`, `chat/send_partner_info` {conversation_id} | POST | Organization actions |
| `org/stats`, `org/partners`, `org/partner_save` (multipart), `org/partner_toggle`, `org/partner_delete`, `org/transactions` | GET/POST | Organization dashboard |
| `support/ask` {message}, `support/history` | POST/GET | AI support |

**Mobile-only items** (to build in the app, the API already supports them): login PIN + fingerprint stored in local auth after first login; FCM topic subscription; voice-over with a female TTS voice using the `voice` text returned after payments/approval (`data.voice` in push payloads: `payment_received`, `org_approved`, `wallet_funded`); cache each screen in shared preferences and refresh silently; splash screen.
#   d a l i l i n _ a u r e  
 