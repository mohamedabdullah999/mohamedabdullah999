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

**This page is the short version, about two minutes.** Want more? [How it is designed](engineering.md) is for engineers, and the [staff guide](admin.md) shows every admin screen.

## The problem

A lab device is one physical object. If two researchers are promised the same hour, one of them arrives and cannot work.

Payment makes it harder. Customers order first and pay later at the faculty cashier, so the system has to hold a device for someone who may never come.

## The solution

Researchers pick a device or supplies, choose a time, and get a formal Arabic invoice. The device and the stock are held for 48 hours. If they pay, staff confirm it with one button. If they don't, everything is released without anyone having to remember.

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

## What each side gets

**Researchers** see real prices and the hours already taken, put devices and supplies in one cart, and need no account.

| Booking a device | The invoice |
|---|---|
| ![Booking page](screenshots/booking.webp) | ![Invoice](screenshots/invoice.webp) |

**Staff** change prices, stock and discounts themselves, and find any order by its reference, name or national ID.

![Dashboard](screenshots/admin-dashboard.webp)

[See every admin screen →](admin.md)

## Three things that had to be right

1. **No double booking.** The device is locked while an order is saved, so two people pressing the button together cannot both win.
2. **Nobody sets their own price.** Prices, discounts and times are worked out on the server, whatever the browser sends.
3. **Old invoices never change.** Each order keeps the price and discount of its day.

[See the reasoning and what each decision costs →](engineering.md)

---

**Does your team hold something for people who pay later?** [Tell me how it works today](mailto:mohamed.abdullah.swe@gmail.com), and I will reply with how I would design it.

[← All projects](../../README.md)
