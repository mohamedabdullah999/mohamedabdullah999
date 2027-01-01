# Pharmacy Booking

**Students used to travel to the faculty to ask if a lab device was free. Now they check, book and get an invoice from home.**

![Catalog](screenshots/catalog-devices.webp)

| | |
|---|---|
| **Built for** | Faculty of Pharmacy, Zagazig University |
| **My role** | System design, back end, turning the supplied screens into a working interface, deployment |
| **UI design** | Screens supplied by the client |
| **Users** | Students and researchers, faculty staff and the cashier |
| **Stack** | Laravel 13, PHP 8.4, MySQL, Blade, Tailwind CSS 4 |
| **Live** | [pharmacyzued.com](https://pharmacyzued.com), in Arabic and English |

<sub>The source code is private. Names, phone numbers and national IDs in the screenshots are invented.</sub>

**This page is the short version, about two minutes.** Want more? [How the system is designed](engineering.md) is for engineers, and the [staff guide](admin.md) shows every admin screen.

## The problem

A student needs a lab device for an experiment. Before this system, the only way to find out about it was to go to the faculty and ask:

- Does the faculty have this device at all?
- Is it free, or is someone already working on it?
- What does an hour cost, and can I afford it?

Some students traveled from other cities to ask. If the device was missing, busy or too expensive, the trip was wasted. Students complained that nothing was organised.

The Faculty of Pharmacy turned to the Faculty of Computers and Informatics for a system built by its students. That is how the project reached me.

## The solution

**Every question that needed a trip now has an answer at home.** The student opens the site, finds the device, and sees its price and the hours already taken. They book the time they want and get an invoice with a reference number.

They travel once, with the invoice in hand, knowing the device is held for them. At the faculty, staff look up the reference in the system, compare it with the paper, and take the payment. An invoice that is not in the system was never issued by it.

| Before | Now |
|---|---|
| Travel to ask whether a device exists | Search the catalog from home |
| Arrive and find someone using it | See the hours already booked, and reserve a free one |
| Learn the price at the faculty | See the price by hour, day or sample before deciding |
| No record to check a claim against | Every invoice has a reference that staff can look up |

A booking is held for 48 hours. If nobody pays, the device and the stock are released without anyone having to remember.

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

**Students** put devices and supplies in one cart, and need no account.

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

## Tested, fast and live

Google PageSpeed scores for the live site, out of 100:

| Speed | Accessibility | Best practices | SEO |
|:---:|:---:|:---:|:---:|
| **100** | **98** | **100** | **100** |

<sub>Home page on a simulated mid-range phone with slow 4G, 1 January 2027. Scores move a little between runs. [Run it yourself](https://pagespeed.web.dev/analysis?form_factor=mobile&url=https%3A%2F%2Fpharmacyzued.com%2F).</sub>

- **Tested:** 79 automated tests on every change, most of them on prices, bookings, stock and payment.
- **Fast:** the catalog loads 12 items at a time, pictures load when they are needed, and the common searches use database indexes.
- **Deployed:** it runs on its own domain. Each update starts with a backup and can be rolled back.

---

**Do people have to call or visit you just to ask what is available?** [Tell me how it works today](mailto:mohamed.abdullah.swe@gmail.com), and I will reply with how I would design it.

[← All projects](../../README.md)
