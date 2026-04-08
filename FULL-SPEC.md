# Driver Marketplace - Complete Specification
*Project: South African QR-Based Mobile Marketplace*
*Date: April 8, 2026*
*Status: Specification Phase - Awaiting Approval*

---

## 1. EXECUTIVE SUMMARY

A mobile-first marketplace where drivers (Uber, taxi, delivery, anyone) earn commission by showing a QR code to passengers. Passengers scan → browse products → buy. Driver gets paid weekly. No multi-level structure. Clean, legal, simple.

---

## 2. THEUNS' VISION (Raw Requirements)

### The Core Concept
An Uber-style marketplace for South Africa. Works on QR codes and mobile phones. Drivers are mobile salespeople.

### The Pitch
Driver tells passenger: *"Hey man, listen — scan this. This is a marketplace. Here you will get everything you can."*

### Key Principles
- Mobile-first (phones, not computers)
- QR code based
- Weekly payouts to driver bank accounts
- NO multi-level / pyramid structure (illegal in SA)
- Clean and legal

---

## 3. USER FLOWS

### 3.1 Driver Registration Flow
1. Driver scans a QR code (from poster, card, or another driver)
2. Opens mobile web app in browser
3. Enters: name, phone number, bank account details
4. System generates unique QR code for this driver
5. Driver can immediately start using their QR code

### 3.2 Customer Purchase Flow
1. Driver shows their unique QR code to passenger
2. Passenger scans QR with phone camera
3. Opens marketplace in browser
4. Passenger browses products
5. Passenger adds to cart and checks out
6. System tracks which driver referred the sale
7. Commission allocated to driver

### 3.3 Payout Flow
1. All sales tracked in real-time
2. Weekly calculation of commissions
3. Automatic bank transfer to driver accounts
4. Driver receives notification of payout
5. Dashboard updated with earnings

---

## 4. PRODUCT CATALOG (Phase 1)

### Theuns' Products (Launch Products)
| Product | Price Range | Commission TBD |
|---------|-------------|----------------|
| CallSync (Virtual Receptionist) | R990/month + R3,000 setup | TBD |
| Business Website | R2,500 setup + R560/month | TBD |
| SEO Package | R1,650/month + R2,680 setup | TBD |
| Clinical Reporting | R495/month + R1,200 setup | TBD |
| DebtBridge Services | Variable | TBD |
| LegalMind Services | Variable | TBD |

### Future Products (Phase 2+)
- Books (physical and ebooks)
- Cars (second-hand, antique)
- Digital products
- Services (consulting, trades)
- Vendor-submitted products (Theuns approves)

---

## 5. COMMISSION STRUCTURE

### Single-Level Only
| Type | Commission | Notes |
|------|-----------|-------|
| Direct Sale | X% | Theuns to decide percentage |

**NO recruitment bonuses**
**NO multi-level overrides**
**NO pyramid structure**

Each driver earns only on sales they directly generate.

### Example (if 10% commission)
- Product: CallSync (R990/month)
- Driver sells 1 subscription → R99 commission
- Driver sells 10 subscriptions → R990 commission

---

## 6. TECHNICAL ARCHITECTURE

### 6.1 Platform
- Mobile web app (responsive)
- No app store required
- Works on any smartphone with camera
- Progressive Web App (PWA) optional

### 6.2 Core Technologies
- Frontend: React or similar
- Backend: Node.js / Express
- Database: PostgreSQL
- QR Generation: Standard libraries
- Payments: PayFast / Stripe
- Bank Payouts: Manual CSV export (MVP) or API integration

### 6.3 System Components

#### Driver Portal
- Registration form
- QR code display (large, scannable)
- Earnings dashboard
- Payout history
- Bank account management

#### Customer Marketplace
- Product catalog
- Search and filter
- Shopping cart
- Checkout (guest checkout allowed)
- Order tracking

#### Admin Panel (Theuns)
- Product management (add, edit, remove)
- Commission rate settings
- Driver list and management
- Sales reports
- Payout processing
- Vendor approval (Phase 2)

#### Commission Engine
- Track QR code → driver → sale
- Calculate commissions
- Generate weekly payout reports
- Handle refunds/chargebacks

---

## 7. LEGAL & COMPLIANCE

### Structure
- Drivers = Independent contractors
- Commission = Only on actual sales
- No recruitment income
- Clear terms of service

### Compliance
- POPIA (data protection)
- Tax reporting (1099 equivalent)
- Consumer Protection Act
- No pyramid scheme structure (verified)

---

## 8. MVP TIMELINE (6 Weeks)

### Week 1-2: Foundation
- [ ] Database schema
- [ ] Driver registration
- [ ] QR code generation
- [ ] Basic product catalog

### Week 3-4: Commerce
- [ ] Shopping cart
- [ ] Checkout flow
- [ ] Commission tracking
- [ ] Driver dashboard

### Week 5-6: Payouts & Polish
- [ ] Weekly payout calculation
- [ ] Bank export (CSV)
- [ ] Mobile optimization
- [ ] Testing
- [ ] Soft launch

---

## 9. OPEN DECISIONS (Need Theuns' Input)

| # | Question | Options |
|---|----------|---------|
| 1 | **Name** | MoveMarket? ScanMarket? DriveMarket? Other? |
| 2 | **Commission %** | 10%? 15%? 20%? Product-specific? |
| 3 | **Launch Products** | Just Theuns' products? Include others? |
| 4 | **Payout Method** | Manual bank transfer? Payment API? |
| 5 | **Driver Approval** | Open registration? Theuns approves each? |
| 6 | **Geographic** | South Africa only? SADC region? |

---

## 10. NEXT STEPS

1. **Theuns reviews this spec** ← CURRENT STEP
2. Decide on name and commission rate
3. Approve or modify product list
4. I create wireframes/mockups
5. Theuns approves design
6. Development begins

---

## 11. FILES & DOCUMENTATION

- This spec: `projects/marketplace/FULL-SPEC.md`
- Theuns' raw vision: `projects/marketplace/THEUNS-VISION.md`
- Original plan: `projects/marketplace/PLAN.md`

---

*Document Version: 1.0*
*Awaiting Theuns' approval and decisions on Section 9*
