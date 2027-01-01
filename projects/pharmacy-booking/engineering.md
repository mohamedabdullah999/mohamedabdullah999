# Pharmacy Booking: how the system is designed

**The rules, the reasoning, and what each decision costs.** The [short version](README.md) covers what the system does.

## The full rules

- A device is one physical object. Two bookings for the same hour means one researcher arrives and cannot work.
- Devices are priced by the hour, day, week, month, sample or run, and one device can have several of these.
- Some people get a discount, but only on certain devices.
- Payment happens at the faculty cashier, after the order. So the system must hold a device for someone who has not paid yet, and may never pay.
- The invoice is an official Arabic document that staff sign.

## Thinking it through

The goal was simple to say: a student should know everything before leaving home. That only works if what the site shows is true, and three questions follow from it.

**1. What is the one thing that must never go wrong?** Double booking. A wrong color can be fixed tomorrow. A double booking brings back the wasted trip the system was built to end. So availability is decided in one place, on the server, at the moment the order is saved.

**2. What does "booked" mean when nobody has paid?** It means a hold with a deadline. That turned an order into something with a life: it starts pending, and ends as paid or expired. Every other rule about devices and stock follows from that.

**3. What are devices and supplies, really?** A device is *time*: it is free or busy. A supply is *quantity*: there are some left or not. They share one catalog, one cart and one invoice, and each has its own availability check.

## Engineering decisions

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

## Order states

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

[← Back to Pharmacy Booking](README.md) · [All projects](../../README.md)
