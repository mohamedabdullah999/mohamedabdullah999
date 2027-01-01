# Pharmacy Booking

**How a university faculty rents out lab devices and sells supplies without promising the same device twice.**

![Catalog](screenshots/catalog-devices.webp)

| | |
|---|---|
| **Client** | Faculty of Pharmacy, Zagazig University |
| **My role** | System design, development, deployment |
| **Users** | Researchers, faculty staff and the cashier |
| **Stack** | Laravel 13, PHP 8.4, MySQL, Blade, Tailwind CSS 4 |
| **Live** | [pharmacyzued.com](https://pharmacyzued.com), in Arabic and English |

<sub>The source code belongs to the client and is private. Names, phone numbers and national IDs in the screenshots are invented.</sub>

**Contents:** [The problem](#the-problem) · [Thinking it through](#thinking-it-through) · [Design decisions](#design-decisions) · [How an order works](#how-an-order-works) · [Data model](#data-model) · [Customer side](#customer-side) · [Admin panel](#admin-panel) · [Business rules](#business-rules) · [Security](#security) · [Testing](#testing) · [What production taught me](#what-production-taught-me)

## The problem

The faculty has lab devices that researchers book, and supplies that they buy. It looks like a small online shop until you list the rules:

- A device is one physical object. Two bookings for the same hour means one researcher arrives and cannot work.
- Devices are priced by the hour, day, week, month, sample or run, and one device can have several of these.
- Some people get a discount, but only on certain devices.
- Payment happens at the faculty cashier, after the order. So the system must hold a device for someone who has not paid yet, and may never pay.
- The invoice is an official Arabic document that staff sign.

## Thinking it through

Three questions shaped the design before any screen existed.

**1. What is the one thing that must never go wrong?** Double booking. A wrong color can be fixed tomorrow. A double booking wastes someone's experiment. So availability is decided in one place, on the server, at the moment the order is saved.

**2. What does "booked" mean when nobody has paid?** It means a hold with a deadline. That turned an order into something with a life: it starts pending, and ends as paid or expired. Every other rule about devices and stock follows from that.

**3. What are devices and supplies, really?** A device is *time*: it is free or busy. A supply is *quantity*: there are some left or not. They share one catalog, one cart and one invoice, and each has its own availability check.

## Design decisions

| Decision | The simpler option, and where it breaks | What this design costs |
|---|---|---|
| **Lock the device while an order is saved**, then check for overlaps | Checking in the browser, or checking before saving. Two people can pass the check in the same second | Two orders for the same device wait for each other. At the size of a faculty nobody notices |
| **Turn every rental into a start and an end**, whatever its unit | Separate logic for hours, days and weeks. An hour booking could then miss a week booking | Converting units needs care: a week is 6 working days, and Fridays do not count |
| **A late hold stops counting the moment its deadline passes** | Waiting for the scheduled task to cancel it. If the task is late, free devices look busy | Availability looks at the deadline as well as the status |
| **Return stock only if this step is the one that expired the booking** | Adding the quantity back whenever something expires. The task and a staff member acting together would add it twice | One conditional update before touching stock |
| **Copy the price and the discount onto the order** | Calculating from today's price list. Changing a price would rewrite old invoices | A few repeated columns |
| **Signed private links instead of customer accounts** | Accounts mean sign-up and forgotten passwords for someone who may book once | A customer who loses the link needs staff to find the order by its reference |
| **Build the invoice when it is opened** | Saving the file once. It would still say "unpaid" after payment | A little work on every download |

### Two people, one device, the same hour

```mermaid
sequenceDiagram
    participant A as Researcher A
    participant S as Server
    participant D as Database
    participant B as Researcher B
    A->>S: Order device, 10:00 to 12:00
    B->>S: Order device, 11:00 to 13:00
    S->>D: A locks the device
    Note over D: B waits for the lock
    S->>D: No overlap, save A
    D-->>A: Order saved, invoice ready
    S->>D: B gets the lock and checks again
    D-->>B: Refused, the time is taken
```

A cart can hold several devices. They are always locked in the same order, so two carts with the same devices cannot block each other forever. If one line fails, the whole order is undone, and the customer never ends up with half a cart.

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

## Data model

```mermaid
erDiagram
    DEPARTMENT ||--o{ ITEM : groups
    ITEM ||--|{ PRICING_RULE : "priced by"
    ITEM ||--o{ BOOKING : "booked as"
    ITEM ||--o{ NATIONAL_ID_DISCOUNT : "discounted for"
    ORDER ||--|{ BOOKING : contains
    PRICING_RULE ||--o{ BOOKING : "used by"
```

- **Price rules are rows.** Staff add "per sample" or "per week" to a device without a code change.
- **An order holds bookings.** One payment confirms everything on the invoice.
- **A discount belongs to one person and one item.** The database refuses a second rule for the same pair.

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

## How the code is organised

The browser sends only what the customer chose. Prices, discounts, end times and stock are always worked out on the server.

| Part | Responsibility |
|---|---|
| **Booking** | Working hours, rental periods, overlaps and stock reservation |
| **Pricing** | The only place that calculates prices and discounts, in whole piastres to avoid rounding errors |
| **Lifecycle** | Payment and expiry, keeping orders, bookings and stock in step |
| **Invoice** | The Arabic PDF |
| **Checkout** | Saves the whole cart in one transaction: all of it or nothing |
| **Scheduled task** | Expires unpaid orders every minute |

## Security

- Orders, receipts and invoices open only with a signed link or an admin session
- Receipts are stored outside the public folder
- Limits on sign-in attempts, checkout and invoice downloads
- Row locks, so the last piece or the same slot cannot be taken twice
- Security headers on every page, and secure session cookies in production
- `composer audit` runs in CI and stops the build on a known vulnerability

## Testing

79 automated tests run on every change, and most of them protect the rules above:

- two overlapping lines for the same device in one cart are refused
- back-to-back bookings are allowed
- prices, discounts and end times sent by the browser are ignored
- stock comes back exactly once
- an order that is paid too late expires instead
- deleting a discount does not change old orders

## What production taught me

- **A scheduled task can fail quietly.** Some unpaid orders stayed pending after their deadline because two files on the server were older than the rest. Devices were still bookable, because availability checks the deadline itself. Updating the files expired the late orders.
- **Real data finds cases the design missed.** One pending order held a booking that was already paid. Expiry now leaves such an order for the staff to settle, because a program should not cancel something a person paid for.

**What I would add next:** a message to the customer before the deadline, and a monthly report of how much each device is used.

---

[← All projects](../../README.md) · Need something similar? [Email me](mailto:mohamed.abdullah.swe@gmail.com)
