# Restaurant Operating Systems — Deep Research

## Haidilao · McDonald's · Genki Sushi · Bakmi Gajah Mada

---

## SECTION 1: EACH CHAIN'S SYSTEM DECONSTRUCTED

### 1A. Haidilao Hot Pot — The Experience Empire

**Core philosophy:** Every touchpoint is a marketing moment.

**Front-of-House Systems:**

| Component | How It Works | What It Replaces |
|-----------|-------------|-----------------|
| **Queue pager + WeChat mini-program** | Customer takes number remotely or at door. Pager vibrates. Can see queue position on phone. Leave the area, get notified when table ready. | Paper waitlist, crowded waiting area |
| **Tablet ordering with photos** | Each dish has high-res photo. Customer scrolls by category, taps items, selects spice level, confirms. Order goes directly to kitchen. | Paper menus, server handwriting orders |
| **CRM at greeting** | Server's tablet shows customer name, visit history, spice preference, allergies, birthday status, total spend. | "Welcome back, Mr. Zhang" personalization |
| **Bill at table** | Server brings portable POS. Customer pays without standing up. | Walking to cashier |
| **Post-meal rating** | QR code on receipt → WeChat mini-program → rate experience | Paper feedback cards |

**Free Services Ecosystem (their moat):**
| Service | Cost | Impact |
|---------|------|--------|
| Manicure | Rp 5-10K/customer | Women repeat customers |
| Ice cream | Rp 2-3K | Kids demand parents come back |
| Snacks + fruit | Rp 1-2K | Makes waiting pleasant |
| Birthday song + cake | Rp 20-50K | Viral TikTok content (free marketing) |
| Apron + hair tie + phone cleaning | Rp 1K | "They thought of everything" |
| Hot towel | Rp 500 | Premium feel |

**Kitchen Systems:**
| Component | How It Works |
|-----------|-------------|
| Kitchen Display System (KDS) | Order appears on waterproof screen. Staff marks "In Progress" → "Ready". Timer turns yellow at 5 min, red at 8 min. |
| Order routing | Broth orders → broth station. Meat → meat station. Veg → veg station. Each station sees only its items. |
| Allergen alert | CRM data attached to order. KDS flashes warning if customer has known allergy to ordered item. |
| Bump bar | Physical button staff press when dish is ready. Server tablet instantly notified. |
| Zero paper kitchen | No printed tickets. Everything on screen. |

**Technology behind it:**
- Custom-built systems (not off-the-shelf)
- Alibaba Cloud hosting (China) + AWS (Singapore for overseas)
- WeChat mini-program ecosystem integration
- Intel NUC or iPad as ordering tablets
- Waterproof industrial monitors in kitchen

---

### 1B. McDonald's — The Efficiency Machine

**Core philosophy:** Speed + Consistency + Zero thinking for staff.

**Front-of-House Systems:**

| Component | How It Works |
|-----------|-------------|
| **Self-order kiosk** | Customer taps screen → builds meal → pays via card/QR → takes number → sits. Kiosk replaces 2-3 cashiers. |
| **Digital menu boards** | LCD screens change by time of day (breakfast → lunch → dinner). Promotional items auto-highlight. Can update all stores instantly from HQ. |
| **Made for You system** | Order enters kitchen as items are paid. Kitchen assembles per order (not batch). Reduces waste. |
| **POS (Point of Sale)** | Touchscreen with item photos + modifiers. Beverage size, meal upgrades, toy choice. Integrated with payment terminal. |
| **Drive-thru timer** | Sensors track: time to order, time to pay, time to receive food. Stores ranked by speed. "That'll be $X.XX at the second window." |

**Kitchen Systems:**

| Component | How It Works |
|-----------|-------------|
| **KVS (Kitchen View System)** | Large LCD shows all pending orders sorted by time. Each order has: order number, items, modifications, time elapsed. |
| **Bun toasting sensor** | Buns go through toaster with electronic eye. Auto-spike drops bun into landing bin. No human timer needed. |
| **Fry station timer** | Baskets of fries have automatic timers. Beep when done. Can't serve before timer completes (quality control). |
| **Holding tray lights** | Prepped sandwiches in heated holding trays. Timer counts down. If not sold in X minutes, light goes off → must discard. |
| **Production screen** | Shows what to cook and how many. "Make 12 regular fries, 6 large." Predictive based on time of day + weather. |

**Technology Stack:**
- **Self-order kiosks:** Zivelo, NCR, or custom — running Android or Windows
- **POS:** NewPOS (custom McDonald's software on Panasonic hardware)
- **KVS:** Hykon or In Store Solutions (custom KDS software)
- **Back-end:** Custom mainframe + SAP
- **Inventory:** Manual counts + predictive ordering
- **Drive-thru:** Custom timer + headset system (HME or 3M)
- **Digital menu:** Scala or Reflect digital signage

**McDonald's Secret Sauce — Predictive Production:**
The system predicts what to cook BEFORE customers order. Based on:
- Time of day
- Day of week
- Weather (rain = more coffee, hot day = more McFlurry)
- Local events (game day = more burgers)
- Recent sales trend (last 30 minutes)

This allows them to have food ready in 30-60 seconds vs waiting for order to come in.

**Your takeaway:** Predictive cooking based on data. Don't wait for orders — predict them.

---

### 1C. Genki Sushi — The Conveyor Belt + Tablet Master

**Core philosophy:** Self-service sushi with zero human interaction for ordering.

**Front-of-House Systems:**

| Component | How It Works |
|-----------|-------------|
| **Conveyor belt** | Plates circulate on belt. Color-coded by price (red = Rp 15K, blue = Rp 20K, gold = Rp 35K). Customers grab what they want. |
| **Seat-mounted tablet** | Each seat has its own tablet. Customer: browses menu → orders specific items → items delivered via upper conveyor track directly to seat. |
| **Upper express track** | Second conveyor belt ABOVE the main belt. Ordered items slide down a ramp directly to your table. No staff needed. |
| **Plate scanner** | Customer stacks plates at table edge. Tablet camera or IR scanner counts plates by color → calculates bill. |
| **Self-payment** | Take plate stack to self-pay counter → machine scans all plates → calculates total → customer pays cashless. |

**Kitchen Systems:**

| Component | How It Works |
|-----------|-------------|
| **Order screen** | Tablet orders appear on kitchen screen. Chef assembles item. |
| **Express track dispatch** | Finished item placed on upper conveyor track. RFID or bar code tells system which table to route to. |
| **Conveyor loading** | Kitchen staff place plates on main belt. Each plate has color sticker (price code). |
| **Inventory tracking** | As items are ordered (express) or taken (belt), inventory deducts. System predicts what to load on belt. |
| **Belt freshness monitor** | Items on belt longer than X minutes get flagged → staff removes and discards. Tracked by time they were placed. |

**Technology Stack:**
- Tablets: Custom Android app (Genki's own software, contracted to Japanese dev shop)
- Conveyor: Mitsubishi or custom conveyor system
- Upper express track: Custom shuttle/gravity system
- Plate tracking: RFID tag under each plate or barcode+color
- Payment: Self-pay station with plate scanner
- Kitchen display: Custom KDS

**Genki's innovation — zero touch ordering:**
Customer never speaks to staff from entry to exit unless they want to. Everything is tablet + conveyor. This is the closest to a fully automated restaurant.

**Your takeaway:** The upper express track means table orders bypass the main belt entirely. Combine Genki's automation with Haidilao's service.

---

### 1D. Bakmi Gajah Mada — The Indonesian Speed Demon

**Core philosophy:** Simple menu, fast execution, high volume.

**Systems:**

| Component | How It Works |
|-----------|-------------|
| **Simple paper menu** | One-page menu. Bakmi (noodles), pangsit (wontons), es campur. Staff handwrites order. |
| **Kitchen docket** | Handwritten order clipped on line in kitchen. Cooks work through orders in sequence. |
| **Payment** | Pay at cashier after eating. Cash or QRIS. |
| **Preparation speed** | Noodles boiled in batch pots. Each bowl assembled in ~45 seconds. Cooks don't stop. |
| **Limited menu** | ~20 items total. No customization beyond "level of spiciness." This makes kitchen speed possible. |

**Technology Stack:**
- None. All manual. This is a feature, not a bug.

**Why this matters to your study:**
Bakmi GM proves that **for a simple menu, technology is unnecessary.** You don't need a $50K system to sell noodles. A simple menu + good cooks is faster than any tablet.

**But their limitation:** They can't scale. Every new location needs good cooks who know the recipe. No system to replicate quality. No data to optimize.

**Your takeaway:** Start simple (like Bakmi GM) but add technology as you scale (like Haidilao/McDonald's). Don't over-engineer for 1 store.

---

## SECTION 2: COMPARISON — BEST IN CLASS

| Feature | Haidilao 🏆 | McDonald's 🏆 | Genki Sushi 🏆 | Bakmi GM |
|---------|------------|--------------|--------------|----------|
| **Queue system** | WeChat + pager ⭐ | Walk-in only | Walk-in only | Walk-in only |
| **Ordering** | Tablet with photos ⭐ | Kiosk + POS | Seat tablet ⭐ | Handwritten |
| **Kitchen display** | Color-coded KDS ⭐ | KVS with timers | Custom KDS | None |
| **Predictive cooking** | No | Yes ⭐ | Partially | No |
| **Payment** | At-table POS ⭐ | Self-serve kiosk | Self-pay counter | Cashier |
| **CRM** | Full history ⭐ | Basic (app) | Basic (app) | None |
| **Staff reduction** | Moderate | High ⭐ | Very high ⭐ | Very low |
| **Automation level** | Medium | Medium-High | High ⭐ | None |
| **Menu complexity** | High (100+ items) | Medium | Medium (40+ items) | Low (20 items) |
| **Speed of service** | Medium | Fast ⭐ | Fast ⭐ | Very fast |

---

## SECTION 3: YOUR HYBRID SYSTEM DESIGN

### The "IndoResto MCP" — Best of All Worlds

```
┌────────────────────────────────────────────────────────┐
│                  CUSTOMER JOURNEY                       │
├────────────────────────────────────────────────────────┤
│                                                         │
│ 1. ARRIVAL                                              │
│    • QR code at door → WhatsApp/Telegram bot queue      │
│    • Gets position number + estimated wait time         │
│    • Can leave, get notified when 5 minutes away        │
│    • While waiting: free water/coffee + phone charging  │
│    ───── [From Haidilao]                                │
│                                                         │
│ 2. SEATING                                              │
│    • Pager vibrates OR WhatsApp says "Your table is     │
│      ready" → customer enters → shows QR receipt        │
│    • Server greets with tablet showing customer name    │
│    ───── [From Haidilao CRM]                            │
│                                                         │
│ 3. ORDERING                                             │
│    • Tablet at table with PHOTO menu (not text)         │
│    • Browse by category, tap to add, customize spice    │
│    • High-res photos for every dish                     │
│    • Favorites appear first (based on past orders)      │
│    • Order sent instantly to kitchen display            │
│    ───── [From Haidilao photos + Genki tablet]          │
│                                                         │
│ 4. KITCHEN PREPARATION                                  │
│    • Kitchen screen shows order with timer              │
│    • Items split by station (if multiple stations)      │
│    • Timer: turns yellow at 5 min, red at 10 min        │
│    • McDonald's trick: predict what to cook before      │
│      lunch rush based on day-of-week + weather          │
│    ───── [From McDonald's KVS + predictive]             │
│                                                         │
│ 5. FOOD DELIVERY                                        │
│    • Cook bumps "Ready" → server tablet gets alert      │
│    • Server picks up and serves to correct table        │
│    • QR cross-check: scan dish + table to confirm       │
│    ───── [From Haidilao bump bar system]                │
│                                                         │
│ 6. DURING MEAL                                          │
│    • Customer can order more via tablet                 │
│    • Express items (drinks, snacks) come FAST via       │
│      dedicated preparation line (McDonald's style)      │
│    ───── [From Genki express lane]                      │
│                                                         │
│ 7. PAYMENT                                              │
│    • Pay via tablet: QRIS, card, or e-wallet            │
│    • Split bill between friends on same tablet          │
│    • Or pay at counter (for cash users)                 │
│    • Receipt sent to email/WhatsApp                     │
│    ───── [From Haidilao at-table payment]               │
│                                                         │
│ 8. POST-MEAL                                            │
│    • Rating via QR code on receipt                      │
│    • CRM updated: what they ate, how much spent         │
│    • Birthday auto-flagged for next visit               │
│    • Send voucher on their birthday (automated)         │
│    ───── [From Haidilao CRM]                            │
│                                                         │
└────────────────────────────────────────────────────────┘
```

---

## SECTION 4: THE MCP (Model Context Protocol) DESIGN

### What the MCP Is

A centralized server that connects:
- Customer tablets (ordering)
- Kitchen displays (cooking)
- Server tablets (service)
- Payment gateway (money)
- CRM database (memory)

### MCP Architecture

```
                    ┌──────────────────────────┐
                    │    INDoRESTO MCP         │
                    │  (Cloudflare Worker)     │
                    │                          │
                    │  ┌──────────────────┐    │
                    │  │  ORDER MANAGER   │    │
                    │  │  • Create order  │    │
                    │  │  • Route to KDS  │    │
                    │  │  • Track status  │    │
                    │  │  • Mark complete │    │
                    │  └──────────────────┘    │
                    │  ┌──────────────────┐    │
                    │  │  TABLE MANAGER   │    │
                    │  │  • Table status  │    │
                    │  │  • Seat mapping  │    │
                    │  │  • Split bill    │    │
                    │  └──────────────────┘    │
                    │  ┌──────────────────┐    │
                    │  │  CRM MEMORY      │    │
                    │  │  • Customer ID   │    │
                    │  │  • Order history │    │
                    │  │  • Preferences   │    │
                    │  │  • Birthday flag │    │
                    │  └──────────────────┘    │
                    │  ┌──────────────────┐    │
                    │  │  QUEUE / WAITING │    │
                    │  │  • Join queue    │    │
                    │  │  • Position      │    │
                    │  │  • Notify ready  │    │
                    │  └──────────────────┘    │
                    │  ┌──────────────────┐    │
                    │  │  PREDICTIVE ENG  │    │
                    │  │  • Popular items │    │
                    │  │  • Prep forecast │    │
                    │  │  • Restock alert │    │
                    │  └──────────────────┘    │
                    └──────────────────────────┘
```

### MCP Endpoints (REST + WebSocket)

```
CONNECTIONS:

Customer Tablet ← WebSocket → MCP
    ├── Submit order
    ├── Check order status
    ├── Request bill
    ├── Call server
    └── Rate experience

Kitchen Display ← WebSocket → MCP
    ├── Receive new orders (real-time)
    ├── Mark "Prepping"
    ├── Mark "Ready"
    ├── Report low inventory
    └── View all active orders

Server Tablet ← WebSocket → MCP
    ├── Receive "Ready for service" alert
    ├── Confirm dish served
    ├── Process payment
    ├── Add customer notes to CRM
    └── Table status management

Admin Dashboard ← REST → MCP
    ├── Sales reports
    ├── Peak hours analysis
    ├── Popular vs unpopular dishes
    ├── Staff performance
    └── Inventory reports

Queue Bot ← REST → MCP
    ├── Join queue (WhatsApp/Telegram)
    ├── Check position
    ├── Cancel queue
    └── Receive notification
```

---

## SECTION 5: THE CLAUDE PROMPT — Copy This

Below is the prompt you can give to Claude (or me) to build the entire system:

```
# Build "IndoResto" — Complete Restaurant Operating System

## Tech Stack
- Frontend: Next.js 14 (or 15) PWA — runs on any tablet/mobile/desktop
- Backend: Cloudflare Workers (or Node.js + Express)
- Database: PostgreSQL (or Supabase)
- Real-time: WebSocket (via Cloudflare Durable Objects or Socket.io)
- Payment: Midtrans API (QRIS, GoPay, OVO, ShopeePay, cards)
- Queue: WhatsApp Cloud API (or Telegram Bot API)

## Modules to Build

### Module 1: Queue / Waitlist
- Customer scans QR code at door → opens web app
- Enters name + party size + phone number
- Gets position in queue + estimated wait time
- Option: leave and get WhatsApp message when 5 minutes away
- Admin: view queue, seat party, remove from queue

### Module 2: Menu Display (Tablet Ordering)
- Category grid with HIGH-RES PHOTOS (not text list)
- Tap item → see photo full screen + description + price + spice level selector
- Add to cart → review cart → confirm
- Order sent to kitchen display instantly via WebSocket
- Re-order during meal: items sorted by previously ordered
- Language toggle: English / Bahasa Indonesia

### Module 3: Kitchen Display System (KDS)
- Web-based, works on any tablet/phone/monitor in kitchen
- Shows: table number, items ordered, time elapsed
- Each item has timer: green (new) → yellow (>5 min) → red (>10 min)
- Buttons: "Start Prep" → "Mark Ready"
- Sound alert when new order arrives (or for overdue items)
- Optional: split orders by station (drinks station ≠ food station)

### Module 4: Server Tablet
- Receives real-time notification when kitchen marks "Ready"
- Shows which table + which items to serve
- Button: "Served" → confirms delivery
- Can process payment from tablet (Midtrans integration)
- Can add customer notes (e.g., "prefers booth, allergic to shrimp")

### Module 5: Payment
- Customer requests bill from their tablet
- System calculates total
- Pay via QRIS (GoPay, OVO, DANA, ShopeePay, LinkAja)
- Or server brings EDC machine to table (card payments)
- Split bill: divide items between payers
- Receipt sent to email or WhatsApp

### Module 6: CRM / Loyalty
- Customer identified by phone number
- Tracks: visit count, total spend, favorite items, birthdays
- On Birthday: system auto-sends voucher (20% off)
- Server sees: "Returning customer — 8 visits, loves extra spicy"
- Notes field: allergies, preferences, complaints

### Module 7: Admin Dashboard
- Real-time sales dashboard
- Most/least popular dishes
- Peak hours by day
- Average order value
- Table turnover rate (covers per day)
- Queue history + average wait time

## Data Model

Tables:
- restaurants (id, name, address)
- tables (id, restaurant_id, table_number, capacity)
- customers (id, name, phone, notes, birthday, total_visits)
- menu_items (id, name, description, price, photo_url, category, spice_options)
- orders (id, table_id, customer_id, status, total, created_at, closed_at)
- order_items (id, order_id, menu_item_id, quantity, spice_level, notes, status, prep_start, prep_end)
- payments (id, order_id, method, amount, status)
- queue (id, customer_id, party_size, status, joined_at, seated_at)

## Technical Requirements

1. Works OFFLINE on tablet (PWA with service worker cache)
2. Auto-reconnect WebSocket when connection drops
3. All orders persist to database immediately
4. Kitchen display must update in < 1 second
5. QRIS payment integration via Midtrans
6. WhatsApp notification via WhatsApp Cloud API (or Telegram)
7. Mobile responsive (queue system works on phone)
8. Indonesian Rupiah formatting throughout

## Design Style
- Clean, modern, dark header, warm orange/red accent (appetite-stimulating colors)
- Large touch-friendly buttons (min 44px)
- Photos are HERO — menu grid is image-first, text second
- Loading states for all async actions
- Toast notifications for order status changes

Start with Module 1 and 2 first, then build the rest.
```

---

## SECTION 6: YOUR BUILD ORDER

### Phase 1 (2 weeks) — Core ordering
1. Menu display + tablet ordering (Module 2)
2. Kitchen Display System (Module 3)
3. Server notification (Module 4, basic)

### Phase 2 (1 week) — Queue + Payments
4. Queue/waitlist system (Module 1)
5. Midtrans payment integration (Module 5)

### Phase 3 (1 week) — Intelligence
6. CRM + loyalty (Module 6)
7. Admin dashboard (Module 7)
8. WhatsApp queue notifications

**Total MVP: ~4 weeks with 1 developer.**

---

Good luck, Thom. This system will run 1 restaurant or 100 restaurants. The MCP is the core — add restaurants = add instances, the protocol stays the same.
