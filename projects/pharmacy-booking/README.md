# Pharmacy Booking

**Equipment booking and lab supplies system for the Faculty of Pharmacy, Zagazig University.**

Researchers book lab equipment by the hour, day, week or month, order lab supplies, and pay at the faculty cashier with a printed invoice. Staff manage items, prices, discounts and payments from one admin panel.

**Live:** [pharmacyzued.com](https://pharmacyzued.com) · **Languages:** Arabic and English · **Stack:** Laravel 13, PHP 8.4, MySQL, Blade, Tailwind CSS 4

> The source code belongs to the client and is private. This page shows how the system works. [Ask me](mailto:mohamed.abdullah.swe@gmail.com) for a walkthrough.

![Catalog](screenshots/catalog.webp)

<sub>Every name, phone number and national ID in the screenshots is invented.</sub>

## What it solves

| Need | What the system does |
|---|---|
| Two people must not get the same device at the same time | Rejects overlapping periods, and locks the item while an order is being saved |
| Prices differ by unit: hour, day, week, month, sample, run | Each item has its own list of units and prices, edited by staff |
| Some people pay less for specific devices | A discount per national ID and item, applied automatically |
| Payment happens at the cashier, not online | A formal Arabic PDF invoice with a reference number, a deadline and signature lines |
| Unpaid orders block devices and stock | They expire after 48 hours, and the slot and stock become available again |

## How an order works

```mermaid
flowchart LR
    A[Browse the catalog] --> B[Choose unit,<br>quantity and time]
    B --> C[Cart]
    C --> D[Enter name, national ID,<br>phone and email]
    D --> E{Server checks price,<br>stock and time slot}
    E -- problem --> C
    E -- valid --> F[Order saved as pending<br>PDF invoice ready]
    F --> G[Pay at the cashier]
    G --> H[Staff confirm the payment]
    H --> I[Paid]
    F -- 48 hours without payment --> J[Expired<br>slot and stock released]
```

| Status | Meaning | What happens |
|---|---|---|
| Pending | Waiting for payment | Holds the time slot and the stock |
| Paid | Confirmed by staff | The booking is final, and the invoice shows it as paid |
| Expired | Not paid in time | A scheduled task runs every minute, releases the slot and returns the stock once |

## Customer side

No account is needed.

- Catalog with search, departments and pages
- Item page with every price unit and the periods already booked
- One cart for rentals and supplies together
- Order page and PDF invoice, opened only through a private signed link

| Booking a device | The invoice |
|---|---|
| ![Booking page](screenshots/booking.webp) | ![Invoice](screenshots/invoice.webp) |

## Admin panel

One panel for the staff, in Arabic and English.

![Dashboard](screenshots/admin-dashboard.webp)

| Section | What staff can do |
|---|---|
| **Dashboard** | See items, bookings by status, invoices waiting for payment and the latest requests |
| **Items** | Add and edit devices and supplies: department, maker, model, photo, stock, price units and minimum duration. Hide an item without deleting it. An item that has bookings cannot be deleted |
| **Bookings** | Follow each booked device or supply, search by reference or national ID, filter by status |
| **Invoices and orders** | Search by reference, name or national ID, open the details, print the PDF, confirm the payment |
| **National ID discounts** | Give a person a percentage off one item, pause it or remove it. The list hides the middle digits of the ID |

| Order details and payment | Discounts |
|---|---|
| ![Order](screenshots/admin-order.webp) | ![Discounts](screenshots/admin-discounts.webp) |

| Orders | Prices of one item |
|---|---|
| ![Orders](screenshots/admin-orders.webp) | ![Prices](screenshots/admin-item-prices.webp) |

### Daily work at the cashier

1. Open **Invoices and orders** and search for the reference on the customer's invoice.
2. Check the name and the total.
3. Take the payment and press **Confirm payment**.
4. Print the invoice again if the customer needs the paid copy.

Confirming an order marks every booking inside it as paid. If the deadline has passed, the system refuses the payment and expires the order.

## Business rules

- **Working hours:** 09:00 to 17:00. Fridays are closed.
- **By the hour:** in half-hour steps, up to 8 hours, inside one working day.
- **By the week or month:** a week is 6 working days and a month is 30 working days, Fridays not counted.
- **Supplies:** whole quantities only, never more than the stock.
- **National ID:** 14 digits with a valid birth date.
- **Discounts:** calculated on the server and copied onto the order, so changing a discount later does not change old invoices.

## Architecture

The browser sends only what the customer chose. Prices, discounts, end times and stock are always worked out on the server.

| Part | Responsibility |
|---|---|
| **BookingService** | Working hours, rental periods, overlaps and stock reservation |
| **BookingPricingService** | The only place that calculates prices and discounts |
| **BookingLifecycleService** | Payment and expiry, keeping orders, bookings and stock in step |
| **InvoicePdf** | The Arabic invoice, built on request so it always shows the current status |
| **CheckoutController** | Saves the whole cart in one transaction: all of it or nothing |
| **Scheduled task** | Expires unpaid orders every minute |

```mermaid
erDiagram
    DEPARTMENT ||--o{ ITEM : groups
    ITEM ||--|{ PRICING_RULE : "priced by"
    ITEM ||--o{ BOOKING : "booked as"
    ITEM ||--o{ NATIONAL_ID_DISCOUNT : "discounted for"
    ORDER ||--|{ BOOKING : contains
    PRICING_RULE ||--o{ BOOKING : "used by"
```

## Security

- Orders, receipts and invoices open only with a signed link or an admin session
- Receipts are stored outside the public folder
- Limits on sign-in attempts, checkout and invoice downloads
- Row locks, so the last piece or the same slot cannot be taken twice
- Security headers on every page, and secure session cookies in production
- `composer audit` runs in CI and stops the build on a known vulnerability

## Tests

79 automated tests cover pricing and discounts, overlaps and working hours, stock, payment and expiry, private links, and the admin rules. They run on every change.

---

[← All projects](../../README.md) · Need something similar? [Email me](mailto:mohamed.abdullah.swe@gmail.com)
