# Pharmacy Booking: staff guide

**What the faculty staff can do, and the rules the system applies for them.** Names and numbers in the screenshots are invented.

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

---

[← Back to Pharmacy Booking](README.md) · [All projects](../../README.md)
