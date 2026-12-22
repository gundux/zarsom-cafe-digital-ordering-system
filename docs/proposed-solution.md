# Proposed Solution

[← Back to README](../README.md)

> **Status:** design concept. The plan states the team was producing wireframes, not a developed application, and no working system was built.

## Concept

A phone-based ordering and café management application, inspired by food-delivery apps but tailored to one campus café. Customers browse an up-to-date menu, order ahead and pay digitally; owners manage the menu, see orders and monitor stock. The early planning discussion described it as a "glorified Uber Eats"-style app with customised features, with orders arriving on a tablet-style screen for the café.

## How the concept addresses each challenge

| Challenge | How the proposed system responds | Evidence of the design |
|---|---|---|
| Poor inventory management | Inventory records per menu item; alerts when stock is low so owners buy what is needed | Plan; use case "Track Inventory"; ERD *Inventory*; sequence steps "Reserve stock" / "Deduct stock" |
| Lack of adequate security | The app acts as a digital record of who ordered; fewer people crowding the counter | Plan |
| Cash-handling and potential theft concerns | Payments go to the café's bank account rather than a cash container, leaving a record of every sale | Plan; ERD *Payment*; sequence "Process payment" |
| Large menu, inconsistent availability | Owners add/edit items and mark them in or out of stock; customers see what is available before ordering | Plan; use case "Manage Menu"; ERD *menuItem.stockStatus* |
| Overcrowding | Order in advance, collect when ready; fewer people queuing at the counter | Plan; use case "Schedule Order" |
| Long waiting times | Orders arrive pre-paid and pre-specified; QR-code menu speeds up choosing | Plan; meetings |
| Order confusion and collection problems | Customisation is recorded and passed to the kitchen; order tracking tells customers when to collect | Plan; use case "Track Order Status"; sequence "Send order ticket" |
| Inefficient stock purchasing | Usage tracking supports buying less often and in larger quantities from wholesalers | Meetings; Plan |
| Limited resources | A low-cost prototype approach, with essential features first | Plan (constraints, risks) |
| Customer satisfaction | Ratings and reviews give the café structured feedback | Plan; use case "Rate & Review Orders"; ERD *Review* |

## Key flows (from the activity sequence diagram)

1. **Order:** customer logs in or checks out as a guest → browses menu with stock → adds items and schedules pickup → places order → stock reserved → payment processed → owner approves or cancels.
2. **Approved:** ticket to the kitchen → status updates pushed to the customer → customer confirms pickup → stock deducted, sale logged, loyalty points awarded → customer can leave a review.
3. **Cancelled:** customer notified → refund if needed → stock released.
4. **Owner:** edits menu and specials; changes sync; promotions can be sent; reports are viewable.

## Non-digital and process improvements discussed

Not every problem needs software. The team also proposed:

- Separate "Order" and "Pickup" signage at the counter.
- A shorter **express menu** of fast-prep items for busy times.
- Moving purchasing to **wholesale suppliers** and tracking stock use.
- Keeping the fridge consistently stocked with sealed snacks and drinks.
- Requiring a purchase to sit in the café at peak times.
- A second-hand **cash register** as a lower-cost alternative to digital payment.
- A sign-in register at the entrance for security.
- A **digital menu accessed by QR codes** on tables and counters (proposed by Tariq Maharaj at the 31 July 2025 meeting), with a presentation and mock-up for the owners.

## Expected benefits (as stated in the plan)

Faster service and less stress for staff, clearer roles, more returning customers, less frustration when items are shown as sold out, and fewer lost or mixed-up orders because customisation is recorded.

These are **expected** benefits. The project did not measure any of them.

## Risks to the concept

Low adoption, development delays, connectivity problems, payment failures, staff or owner resistance and data privacy – each with mitigation and contingency in [risk-analysis.md](risk-analysis.md).

## What was not done

No source code, deployed prototype, user testing or survey analysis is part of the submission. No claim is made that authentication, payments, notifications or order tracking were implemented.
