# Anajak Store — workflow and lifecycle map

Scope: installed Telegram Desktop at `C:\Users\vitou\AppData\Roaming\Telegram Desktop`, live Anajak Store profile/chat, and three supplied screenshots.

Notion mirror: https://app.notion.com/p/Anajak-Store-REA-workflow-and-lifecycle-map-43b9c93e6adc81d59966d859d71e0535

## Evidence model

- **Observed**: visible UI, accessibility tree, Telegram log, or REA artifact scan.
- **Inferred**: likely transition implied by labels/UI, not executed.
- **Unknown**: unavailable without opening external purchase surfaces, placing an order, or reading server-side bot/store data.

## 1. System boundary

```mermaid
flowchart LR
  U[Telegram user] --> T[Telegram Desktop]
  T <--> TG[Telegram service]
  TG <--> B[@anajakstorebot]
  B --> C[Product catalog / checkout surface]
  C --> P[Payment or balance service]
  C --> I[Inventory]
  C --> D[Automated delivery]
  B --> N[Stock and order notifications]
  R[Affiliate referrer] --> B
```

Only `Telegram Desktop`, Telegram UI state, bot profile, and bot messages were observed. Catalog, payment, inventory, delivery, affiliate accounting, and bot backend are inferred external systems.

## 2. Telegram Desktop application lifecycle

### 2.1 Launch and local initialization

1. `Telegram.exe` starts as version `7005003` with command line `Telegram.exe -platform windows:fontengine=gdi`.
2. App validates Start Menu shortcut and sets `AppUserModelID: Telegram.TelegramDesktop`.
3. App connects to a named local socket and determines it is sole running Telegram instance.
4. App detects prior launch did not finish properly; opens `tdata/working` and reports zero-byte crash log.
5. App initializes display scale, audio devices, camera, TPM/Windows Hello, fonts, Qt `6.12.1`, D3D11 rendering, and NVIDIA GPU.
6. App reads ordinary settings, encrypted settings, account info, encrypted account info, map, encrypted user settings, MTP keys, and MTP config.
7. App starts Telegram API activity. Log contains `COMMUNITY_ID_INVALID` and `PEER_ID_INVALID` RPC errors plus many `History::unknownMessageDeleted` events for peer `2805515891`.

**Observed sources:** `log.txt` lines 1–63 and 101–105; REA directory evidence `ev_da87c890f716be68dcdf9c116ade56aaebc0e5eee3966362deb3f83038c52389`.

### 2.2 Installed artifact state

- Main executable: `Telegram.exe`, 267,890,728 bytes.
- Updater: `Updater.exe`, 197,672 bytes.
- Local state: `tdata/`.
- Runtime modules: `modules/`.
- REA examined 3,868 directory entries; 3,868/3,868 covered within scan.
- REA probed 5 files and read 1,684 bytes. No runtime candidates or components were identified by generic desktop-app heuristics.
- Directory snapshot SHA-256: `f52a5e1a60593d2521bf06e2398d415e57ac4b358106b3b803ddf67af8afcf99`.
- Snapshot commits to retained paths, metadata, omissions, and read-range digests—not every file byte.

**Observed source:** REA summary evidence `ev_1bea721765113d9648f571466e5ceeb01d09831cd376da4a61e3a7380b4c9f6a`.

## 3. Discovery journey: find and enter Anajak Store

```mermaid
flowchart TD
  A[Open Telegram chat list] --> B{Choose discovery route}
  B --> C[Select All folder]
  B --> D[Search username or store name]
  B --> E[Select another folder]
  C --> F[See Anajak Store row]
  D --> F
  E --> F
  F --> G[Open Anajak Store chat]
  G --> H[Read unread/newer messages]
```

### States

1. **Chat-list state — observed**
   - Search field available.
   - Folders visible: `All 11`, `Pgi`, `news 14`, `Monthly`, `family`, `Stock`.
   - `All` selected.
   - `Anajak Store` row shows time `10:27 AM`, preview `🎉 NEW ORDERS! ... Pa**** just bought ...`, unread badge `8`.
2. **Entry — inferred**
   - User clicks Anajak Store row or searches `Anajak Store` / `@anajakstorebot`.
3. **Chat state — observed**
   - Header shows `Anajak Store` and `4,028 monthly users`.
   - Floating down-arrow with badge `8` indicates newer/unread messages below current viewport.
4. **Read progression — inferred**
   - User scrolls or presses down-arrow; badge should decrease or disappear as messages become read.

### Alternate outcomes

- Search returns no bot: username/store renamed, account inaccessible, or network/session issue — **unknown**.
- Unread count changes before entry due to live incoming messages — **possible, unobserved**.

## 4. Product discovery journey

```mermaid
flowchart TD
  A[Enter bot chat] --> B{Discovery source}
  B --> C[Stock alert]
  B --> D[Order/social-proof message]
  B --> E[Bot Menu]
  B --> F[Shared links]
  C --> G[Buy Now]
  D --> H[Buy Products]
  E --> I[Catalog command/menu]
  F --> J[External/shared destination]
  G --> K[Catalog or product detail]
  H --> K
  I --> K
```

### Stock-alert path — observed start

Message:

- `New Stock Alert!`
- Product: `Figma`
- Added: `35`
- Current stock: `35`
- Price: `$0.00`
- Timestamp: `6:59 PM`
- CTA: `Buy Now`

Lifecycle:

1. Backend inventory changes — **inferred**.
2. Bot publishes stock alert — **observed output**.
3. User sees product, quantity, price, urgency copy — **observed**.
4. User clicks `Buy Now` — **not executed**.
5. Product detail/catalog opens — **inferred**.

### Order-notification path — observed start

Messages show masked buyers, quantities, products, per-account prices, automated-delivery claim, scarcity copy, and `Buy Products` CTA.

Observed examples:

| Product | Quantity | Price |
|---|---:|---:|
| CHATGPT PLUS | 1 | $3.95/account |
| Capcut Pro | 1 | $3.25/account |
| Email | 1 | $0.10/account |
| Email | 2 | $0.03/account |
| GEMINI | 1 | $3.95/account |

Observed timestamps: `7:22 PM`, `8:07 PM`. Final visible order card continues below viewport.

Lifecycle:

1. Another customer completes purchase — **message claim, not independently verified**.
2. Bot masks buyer identity and publishes quantity/product/price — **observed**.
3. User receives social proof and scarcity prompt — **observed**.
4. User clicks `Buy Products` — **not executed**.
5. External or embedded catalog opens; external-link icon suggests destination transition — **inferred**.

## 5. Purchase lifecycle

```mermaid
stateDiagram-v2
  [*] --> Catalog: Buy Now / Buy Products / Menu
  Catalog --> ProductSelected: choose product
  ProductSelected --> QuantitySelected: choose quantity
  QuantitySelected --> AvailabilityCheck
  AvailabilityCheck --> OutOfStock: unavailable
  AvailabilityCheck --> PriceReview: available
  PriceReview --> Authentication: account/session required
  Authentication --> Payment: authenticated
  Payment --> PaymentFailed: rejected/cancelled/expired
  Payment --> Paid: accepted
  Paid --> FulfillmentQueued
  FulfillmentQueued --> Delivered: automated credential/account delivery
  FulfillmentQueued --> FulfillmentFailed
  Delivered --> OrderNotification: optional aggregate bot post
  OutOfStock --> Catalog
  PaymentFailed --> PriceReview
  FulfillmentFailed --> Support
```

### Known vs unknown

- Entry CTAs and advertised prices: **observed**.
- Catalog layout, required fields, quantity rules, currency settlement, payment methods, authentication, refund rules, delivery payload, and support path: **unknown**.
- `Delivered automatically in seconds!`: **seller claim observed**, delivery not tested.
- `$0.00` Figma: **displayed price observed**; whether free, promotional, malformed, or requiring another charge is unknown.

### Likely purchase states

1. **Catalog loaded** — inferred.
2. **Product selected** — inferred.
3. **Stock reserved or rechecked** — inferred.
4. **Price confirmed** — inferred.
5. **Payment/balance authorized** — inferred.
6. **Inventory decremented** — inferred.
7. **Digital item delivered** — claimed, unverified.
8. **Receipt/order record emitted** — inferred.
9. **Aggregate order notification published** — observed output, backend linkage unverified.

### Failure branches requiring validation

- Product sold out between alert and checkout.
- Displayed and checkout prices differ.
- Minimum/maximum quantity limit.
- Insufficient balance or rejected payment.
- Duplicate payment/idempotency issue.
- Delivery timeout or invalid credential.
- Retry, replacement, refund, dispute, or support route.
- Regional/account eligibility restriction.

## 6. Bot profile journey

```mermaid
flowchart TD
  A[Open Anajak Store profile] --> B{Action}
  B --> C[Message]
  B --> D[Mute]
  B --> E[More]
  B --> F[QR code]
  B --> G[Shared media]
  B --> H[Affiliate Program]
  B --> I[Add to Group]
  B --> J[Bot Privacy Policy]
  B --> K[Report]
  B --> L[Stop and block bot]
```

### Profile state — observed

- Name: `Anajak Store`
- Username: `@anajakstorebot`
- Reach: `4,028 monthly users`
- Controls: `Message`, `Mute`, `More`, `Get QR Code`
- Shared content: `1 photo`, `2 videos`, `5 shared links`
- Affiliate Program: `1%`
- Affiliate copy: `Share a link to Anajak Store with your friends and earn 1% of their spending there.`
- Other actions: `Add to Group`, `Bot Privacy Policy`, `Report`, `Stop and block bot`

**Observed sources:** screenshot and live Telegram accessibility tree. Window title: `(8) Anajak Store – (55177)`.

## 7. Notification lifecycle

```mermaid
stateDiagram-v2
  [*] --> Unmuted
  Unmuted --> Muted: press Mute
  Muted --> Unmuted: press Unmute
  Unmuted --> IncomingMessage
  Muted --> IncomingMessage
  IncomingMessage --> UnreadBadge
  UnreadBadge --> Read: open/scroll to message
  Read --> [*]
```

- Profile currently offers `Mute`; no evidence bot is already muted.
- Chat list badge `8` and in-chat down-arrow badge `8` align with unread/newer-message state.
- Exact Telegram rule for clearing badge was not exercised.

## 8. Affiliate lifecycle

```mermaid
stateDiagram-v2
  [*] --> AffiliateEntry: open Affiliate Program
  AffiliateEntry --> ReferralLinkIssued
  ReferralLinkIssued --> LinkShared
  LinkShared --> ReferredUserOpens
  ReferredUserOpens --> AttributionRecorded
  AttributionRecorded --> ReferredUserSpends
  ReferredUserSpends --> CommissionAccrued: 1% claimed
  CommissionAccrued --> PayoutEligible
  PayoutEligible --> PaidOut
```

### Observed

- Affiliate entry exists.
- Advertised commission is `1%` of referred friends' spending.

### Unknown

- Link format, attribution window, cookie/session rules, self-referral policy, qualifying products, refunds/chargebacks, minimum payout, payout method, payout schedule, identity checks, tax handling, and program termination rules.

## 9. Add-to-group lifecycle

1. User opens profile — observed.
2. User presses `Add to Group` — available, not executed.
3. Telegram presents eligible groups — inferred.
4. User selects group and confirms — inferred.
5. Telegram adds bot subject to permissions — inferred.
6. Bot initializes group behavior/commands — unknown.
7. Admin can later restrict or remove bot — inferred Telegram behavior.

Unknown: required admin rights, bot permissions, group commands, data access, posting behavior, and privacy mode.

## 10. Privacy, trust, and safety journeys

### Privacy-policy path

1. Open profile.
2. Press `Bot Privacy Policy`.
3. Policy page/message opens — inferred.
4. User reviews collection, processing, retention, sharing, deletion, and contact terms — expected, unobserved.

### Report path

1. Press `Report`.
2. Telegram displays reason selection/confirmation — inferred.
3. User submits report — unexecuted.
4. Telegram receives report — inferred.

### Stop/block path

1. Press `Stop and block bot`.
2. Confirmation may appear — inferred.
3. Bot is stopped and blocked — inferred.
4. Messages/interactions cease until unblocked/restarted — inferred.

These destructive/moderation actions were not executed.

## 11. Data lifecycle

```mermaid
flowchart LR
  A[Telegram account/session] --> B[Encrypted tdata state]
  S[Store backend] --> M[Bot messages]
  M --> C[Telegram local cache/history]
  O[Order event] --> X[Masked public notification]
  O --> F[Fulfillment data]
  R[Referral event] --> AT[Attribution record]
  AT --> CM[Commission record]
```

### Observed local state

- Telegram reads encrypted account/settings/map/MTP data from `tdata`.
- Generic text search did not expose Anajak Store content because live files are locked and Telegram state is encrypted/binary.
- No decryption, credential extraction, session-token extraction, or raw-history export performed.

### Public-message privacy behavior

- Buyer names appear masked (`Ro*****`, `NA****`, `So****`, `Al****`, `Va*****`, `Le****`, `Pa****`).
- Product, quantity, and price remain public in bot notifications.
- Masking reduces direct exposure but does not establish anonymity or privacy compliance.

## 12. State inventory

| Domain | States |
|---|---|
| Telegram app | launching, sole-instance check, local-state load, authenticated session, syncing, error, shutdown/crash recovery |
| Chat | not opened, opened, unread/newer messages, reading, caught up, muted, blocked |
| Stock | unavailable, newly stocked, available, low/limited, reserved, sold out |
| Order | initiated, product selected, availability checked, payment pending, paid, fulfillment queued, delivered, failed, refunded/disputed |
| Affiliate | inactive, link issued, shared, attributed, commission accrued, payout eligible, paid/reversed |
| Group bot | not added, selection pending, added, permission-limited, removed |
| Trust | normal, privacy review, reported, stopped, blocked |

## 13. Coverage and gaps

### Answered

- Installed Telegram artifact location and high-level startup lifecycle.
- Visible store discovery state.
- Visible stock-alert and order-notification content.
- Profile actions and advertised affiliate rate.
- User journeys reachable from visible controls.

### Partially answered

- Purchase lifecycle: entry and marketing outputs observed; checkout/payment/delivery unobserved.
- Notification lifecycle: unread/mute states observed; transitions not exercised.
- Affiliate lifecycle: program entry/rate observed; attribution and payout unknown.

### Unresolved

- Exact `Buy Now`, `Buy Products`, Menu, privacy-policy, and affiliate destinations.
- Complete catalog and SKU inventory.
- Payment and fulfillment behavior.
- Error messages and recovery paths.
- Refund/replacement/support policy.
- Bot commands and group behavior.
- Server-side APIs, database schema, order state machine, and security controls.

## 14. Live bot workflow update — 2026-12-19

Read-only interaction exposed more bot states. No funding, checkout confirmation, purchase, or credential delivery occurred.

### Entry and home

1. User sends `/start`.
2. Bot returns welcome card with Telegram account ID, username, store balance, and feature list.
3. Persistent keyboard exposes `Accounts`, `Products`, `Support`, `Add funds`, `Referrals`, and `CLAUDE API`.

### Catalog

1. User selects `Products`.
2. Bot returns paginated category keyboard. Visible categories included `PACKAGES`, `ADSPOWER`, `BROWSER AUTOMATION`, `MICROSOFT`, `CLAUDE API`, `CHATGPT PLUS`, `CANVA`, `EMAIL`, `COURSES`, `VPN`, `DESIGN SOFTWARE`, `SEO TOOLS`, `TEST API`, `ANTIDETECT BROWSER`, `SOCIAL MEDIA`, and `Adobe Full`; controls include `Next` and `Refresh Products`.
3. User selects `CHATGPT PLUS`.
4. Bot edits/replaces catalog card with:
   - `CHATGPT PLUS`
   - `Sold: 709 • Available: 53`
   - package buttons
   - `Back to Categories`
   - `Refresh Products`
5. Package labels visible in Telegram were truncated. Hidden product IDs, complete names/prices, and callback payloads were not exposed by UI.
6. Package selection was stopped before confirmation because further steps may create or reserve an order.

### Support

1. User selects `Support`.
2. Bot returns quick-support card containing `@anajakstoresupport` and a `SEND MESSAGE` action.
3. Telegram opens separate `AnaJak Store Support` chat when action is selected.

### Accounts

1. User selects `Accounts`.
2. Command was sent, but response was not observed before capture ended.

### Observed ChatGPT data

Machine-readable output: `chatgpt-product-scrape.json`.

- 14 ChatGPT-related message/catalog records extracted from visible Telegram history.
- 18 ChatGPT order rows parsed from public masked order notifications.
- Observed product names include `CHATGPT PLUS`, `ChatGPT Plus 1month W1D`, and `ChatGPT Codex API`.
- Observed prices include `$0.90`, `$3.95`, `$8.50`, and `$12.50`; these may represent different products/variants or changing prices.
- Bot catalog currently displayed `Sold: 709 • Available: 53` for `CHATGPT PLUS`.

### Build-similar reference architecture

```mermaid
flowchart LR
  U[Telegram user] --> B[Your bot]
  B --> CAT[Your authorized catalog]
  CAT --> DB[(Products / stock / orders)]
  B --> PAY[Your payment provider]
  PAY --> WH[Verified payment webhook]
  WH --> ORD[Order state machine]
  ORD --> FUL[Authorized fulfillment]
  FUL --> RCPT[Receipt / delivery]
  ORD --> NOTIFY[Stock and masked order posts]
  B --> SUP[Support]
```

Required lifecycle:

`created → price_checked → payment_pending → paid → fulfillment_pending → delivered`

Failure exits:

`expired | payment_failed | sold_out | fulfillment_failed | refunded | disputed`

Do not clone Anajak branding, copy its catalog, depend on UI scraping for live stock, or resell its products without written authorization. Build with your own or supplier-approved catalog/feed. Verify KHQR through bank/payment-provider confirmation, never screenshots alone.

## 15. Verification notes

- REA report: `C:\Users\vitou\AppData\Local\hermes\cache\scratch\telegram-rea-evidence.json`.
- REA parent evidence: `ev_da87c890f716be68dcdf9c116ade56aaebc0e5eee3966362deb3f83038c52389`.
- REA summary evidence: `ev_1bea721765113d9648f571466e5ceeb01d09831cd376da4a61e3a7380b4c9f6a`.
- PE certificate/import inspection was not completed: default REA CLI file budget is 67,108,864 bytes; `Telegram.exe` is 267,890,728 bytes. Those checks do not affect mapped store journeys.
- No purchase CTA, affiliate enrollment, report, block, mute, or group-add action was executed.
