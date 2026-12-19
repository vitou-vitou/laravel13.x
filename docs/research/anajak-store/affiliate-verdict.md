# Affiliate path: verdict + task assignment

Date: 2026-12-19. Evidence from 5 subagents (`deleg_408e1559`), primary sources.

## 1. The 1% affiliate path is structurally $0

Two verified facts kill it.

**Fact A — Telegram affiliate pays only on Telegram Stars.**
`https://telegram.org/tos/affiliate-program` §3.1:
> "the Affiliate Program is exclusively intended to enhance user engagement and reach for the
> purpose of facilitating the sale of digital goods and services in Telegram Stars. Attempts to
> redirect users to a separate TPA, chat or platform for the purpose of finalizing purchases to
> circumvent commissions is expressly forbidden."

`https://telegram.org/tour/affiliate-programs`:
> "Affiliate programs are intended for mini apps that offer digital products for Telegram Stars.
> Physical products sold via third-party payment providers do not give commissions for affiliates."

**Fact B — Anajak checkout accepts Bakong KHQR only** (observed directly, this document's sibling
`workflow.md`). KHQR is an external rail. It produces no Stars transaction.

A Stars transaction that does not exist pays no commission. The base is zero, so the rate is
irrelevant.

**Mechanics, for the record** (`commission_permille`, Bot API `AffiliateInfo`):
- Commission = permille of Stars the bot *receives* from referred users. 1% = `commission_permille: 10`. Config range 1–800 (0.1%–80%).
- Paid in Stars to a chosen Star balance (personal, or a bot/channel you own).
- Locked 21 days, then withdrawable only from a **bot/channel** balance, ≥1000 Stars, via Fragment → TON at ~$0.013/Star.
- Personal-balance Stars cannot be withdrawn at all (`telegram.org/tos/stars` §4).
- Attribution starts at the referred user's **first ever** launch of the mini app and runs for the
  creator-set `duration_months`. Pre-existing users never attribute.
- No published affiliate payout calendar. Human-initiated withdrawal only.

**A third-party bot cannot read your commissions.** Verified by absence across the whole Bot API:
no `*Affiliate*` method, no `getStarRef*`. `getStarTransactions` and `getMyStarBalance` are
hardcoded to the calling bot, with no user/chat parameter. Joining or reading payouts requires
MTProto (`payments.connectStarRefBot`, `payments.getConnectedStarRefBots`) — a logged-in user
session, not a bot token. For a passive observer bot, **manual screenshots are the only path.**

### Arithmetic (source: task 3 model)

| Path A variant | Unit | Units for $1,000/mo | Per day | Recurring |
|---|---|---|---|---|
| 1% of $3.95 retail | $0.0395 | **25,316** | 844 | No — 30d window |
| 1% of $4.35 retail | $0.0435 | 22,989 | 766 | No |
| 1% of margin $2.25 | $0.0225 | 44,444 | 1,481 | No |
| 10% of retail (realistic) | $0.395 | 2,532 | 84 | No |

Revenue per counterparty: Path A `$0.0395` vs Path B `$60` = **1,519x**.

Single number that would have to be true for Path A to win: **≥$1.00 net commission per referred
purchase** — 25% of the $3.95 retail price, 25x the advertised 1% — paid reliably.

**Decision: do not build affiliate automation. Do not join the program.**

## 2. Task assignment: BOT / HUMAN / FORBIDDEN

Rule: **bot** = read, render, post to your own asset, log, alert, schedule.
**Human** = decide, sign, approve spend, collect money, first contact with a stranger.
**Forbidden** = needs another person's data, credentials, or consent you do not have.

| Work | Class | Mechanism | Verification |
|---|---|---|---|
| Post to own channel | BOT | cron → Bot API `sendMessage`/`sendPhoto` | returns `chat_id`+`message_id`; re-fetch `t.me/s/<chan>`, assert text/price/link match; re-check at T+24h |
| Per-post link tagging | BOT | `post_id → link → clicks` in SQLite | sum(clicks) == dashboard total; every published post has exactly one link row |
| Post link in third-party groups / DM strangers / auto-join | **FORBIDDEN** | — | — |
| Ingest commission statement | BOT | human exports CSV → cron parses → ledger | row count + sum(commission) == statement total; duplicate source-hash rejected |
| Scrape logged-in affiliate dashboard | **FORBIDDEN** | — | — |
| Reconcile ledger vs payout | HUMAN | bot produces diff | `expected − received = 0` or names unmatched lines; bank is truth |
| Build client catalog/order bot | BOT | codegen + tests + deploy | test suite green; staging `/start` → test order → assert DB row + admin msg id → `/cancel` → assert state |
| Create client's bot token | HUMAN | client runs BotFather | `getMe` works; token never in git/logs |
| Deploy / redeploy | BOT | idempotent script + health endpoint | `getMe` + `/health` 200 + scripted order round-trip; auto-rollback on fail |
| Copy another store's logo/catalog/prices/images | **FORBIDDEN** | — | — |
| Prospect list from public info | BOT | public listing search → `prospects.csv` | every row has a live public non-login source URL |
| Scrape private groups / logged-in directories | **FORBIDDEN** | — | — |
| Cold DM / auto-join to pitch | **FORBIDDEN** | — | — |
| Draft outreach + track state | bot drafts, **human sends** | template + CRM state machine | human marks `sent` with timestamp; bot flags idle >5d |
| Client intake | bot collects, **human confirms** | form → JSON, schema validation | human e-signs intake hash before build |
| Quote / contract / negotiation | HUMAN | — | signed quote on file before deploy |
| Handover / training / sign-off | HUMAN | bot supplies checklist | client-written acceptance + first real order observed |
| Generate KHQR for order | BOT | `bakong-khqr` EMV lib | decoded QR re-parsed: amount, currency, merchant id, bill number == order row |
| Verify payment from screenshot | **FORBIDDEN** | — | — |
| Verify payment via bank API | BOT read-only | Bakong open API by QR md5 | API `PAID` **and** amount == total **and** ref not already consumed |
| Release goods / mark paid | HUMAN, or BOT only on exact API match | — | release log links `order_id ↔ api_response_hash`; audit 10/week |
| Charge customer / create order unauthorised | **FORBIDDEN** | — | — |
| Bulk price import | bot proposes, **human approves** | parse → diff → staged | every change shows old→new + %delta; >10% blocked |
| FAQ / order-status replies | BOT | KB over catalog + order DB | reply cites KB entry id or order row; unanswered → escalate |
| Money / refund / credential replies | HUMAN | bot escalates with transcript | lands in human queue <1min; no bot message on these intents |
| Collect customer passwords / 2FA / delivered credentials | **FORBIDDEN** | — | — |
| Self-referral / fake accounts | **FORBIDDEN** | — | — |
| Competitor public price watch | BOT | rate-limited public fetch | snapshot stores URL + timestamp + content hash; failures reported as failures |
| Scrape competitor private surfaces | **FORBIDDEN** | — | — |
| Weekly owner report | BOT | cron → ledger + CRM + order DB → markdown | totals recomputed by independent script; every number traces to row range |

### Automate first (time saved × low risk)

1. **Build + test + deploy + smoke the client bot.** The product itself. Offline-verifiable, and every unit of automation is resold N times.
2. **Statement ingest → ledger → weekly report.** Read-only, zero external side effects, real pass/fail arithmetic.
3. **Scheduled own-channel posting with per-post link tagging.** Inside your own asset, reversible.

### Keep human indefinitely

1. **Payment confirmation and order release.** Ground truth is the bank. A screenshot is forgeable; a bot that "probably" confirms converts every fraud attempt into your loss, silently.
2. **Any outbound messaging to non-opted-in people, group joining, authenticated scraping.** Irreversible account loss.
3. **Pricing/contract commitments, handover sign-off, money/credential support replies.** Trust and liability events. Small shop owners buy from a person.

## 3. Market evidence (Path B)

Verified examples of Cambodian shops taking orders via a Telegram bot:
- **Just For You Bakery** — Facebook post CTA: `Order Now: t.me/justforyoubakery_bot/order`. Bot live at `https://t.me/justforyoubakery_bot`.
- **The Flair Phnom Penh** — Instagram CTA to `https://t.me/theflairphnompenhh`.
- **BE Cambodia** — `https://t.me/becambodia_bot`.
- **Tori Store** — Telegram contact for orders.

Verified competitor pricing — **Khemify** (`https://www.khemify.com/`), Phnom Penh AI automation agency:
> "Starter from $300 setup + $50 / month"
> "Growth from $1,000 setup + $150 / month"
> "Custom from $3,000 setup + support plan"

Bundles AI chat assistant on Telegram/Messenger, Khmer+English FAQs, lead follow-up, Google Sheets
sync, KHQR.

**The earlier $60 + $15/month recommendation is wrong and should be raised.** The visible market
floor is $300 + $50/month. A ~5x-under-market price reads as a scam to a shop owner who has been
burned before, and it leaves no room for the support the $15 was supposed to buy. Revised pricing
pending the follow-up pair of subagents.
