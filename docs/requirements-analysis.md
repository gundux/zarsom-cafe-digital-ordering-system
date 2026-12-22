# Requirements Analysis

[← Back to README](../README.md)

## How to read this document

The project did **not** include a formal requirements specification. The requirements below are consolidated from three sources and each is labelled:

- **Plan** – the written project plan (objectives, deliverables, constraints, assumptions, risks).
- **Diagrams** – the use case diagram, activity sequence diagram and ERD.
- **Meetings** – ideas raised in the team's planning discussions.

They are the team's *proposed* requirements for a design concept. None were implemented or tested.

## Functional requirements

### Customer

| ID | Requirement | Source |
|---|---|---|
| FR-C1 | Register, log in, or check out as a guest | Diagrams (use case, sequence, ERD); Meetings |
| FR-C2 | Browse and search the digital menu | Plan; Diagrams |
| FR-C3 | View item details, images and descriptions; see when an item is unavailable | Plan; Diagrams; Meetings |
| FR-C4 | Customise an order (e.g. add-ons, special instructions) | Plan; Diagrams |
| FR-C5 | Place an order in advance and schedule collection | Plan; Diagrams |
| FR-C6 | Pay digitally (SnapScan, EFT or card named in the plan) | Plan; Diagrams |
| FR-C7 | Track order status through to collection | Diagrams; WBS |
| FR-C8 | Rate and review an order or the service | Plan; Diagrams; ERD |

### Owner / employee

| ID | Requirement | Source |
|---|---|---|
| FR-O1 | Add and edit menu items | Plan; Diagrams |
| FR-O2 | Mark items available or sold out in real time | Plan |
| FR-O3 | View and manage incoming orders (approve/cancel, mark collected) | Plan; Diagrams |
| FR-O4 | Track basic inventory levels | Plan; Diagrams; ERD |
| FR-O5 | Receive a notification when stock is nearly finished | Plan |
| FR-O6 | View customer feedback | Plan; WBS |

### Extended concept (diagrams only, not in the written scope)

Send promotions · manage a loyalty programme and apply loyalty points · view sales reports and analytics · contact the café from the app.

## Non-functional requirements

These are inferred from the plan's assumptions, constraints, risks and success criteria rather than written as formal NFRs.

| ID | Requirement | Source |
|---|---|---|
| NFR-1 | **Platform:** Android/web demo, with iOS a possible later addition | Plan (constraints) |
| NFR-2 | **Availability and connectivity:** usable on mobile data as well as campus Wi-Fi; orders kept lightweight; a manual or WhatsApp/SMS backup if the system is down | Plan (assumptions, risk register) |
| NFR-3 | **Privacy:** collect only essential information (name, order, payment); keep it private; offer anonymous ordering if privacy complaints arise | Plan (risk register) |
| NFR-4 | **Payment reliability:** use trusted local gateways and test payments before launch | Plan (risk register) |
| NFR-5 | **Usability:** owners can update the menu without help; ordering should be easier for students (target 65% agreement) | Plan (success criteria) |
| NFR-6 | **Cost:** low-cost prototyping (e.g. Figma/Canva/low-code) within a limited budget | Plan (risk register, constraints) |
| NFR-7 | **Adoption support:** allow a hybrid cash-and-app period while users adjust | Plan (risk register) |

## Business requirements and success measures

| Business goal | Measure named in the plan |
|---|---|
| Reduce overcrowding and waiting times | Shorter wait times measured with time checks |
| Reduce cash-handling risk | Zero missing-cash incidents during app testing |
| Improve customer convenience | At least 65% of surveyed students say the app makes ordering easier |
| Owner independence | Owners can update the menu themselves |

## Prioritisation

**MoSCoW prioritisation was not part of the project materials, so none is asserted here.** The only documented prioritisation signal is in the risk register: if development is delayed, *prioritise ordering and payments and drop non-essential extras*. That suggests the ordering and payment flow was the core of the concept and items such as promotions and loyalty were lower priority – but this is an interpretation, not a stated decision.

## Traceability to the data model

| Requirement area | ERD entities |
|---|---|
| Accounts, ordering | Customer, Order, OrderItem, menuItem |
| Payment | Payment |
| Reviews | Review |
| Stock and menu management | menuItem, Inventory, Owner |

See the [ERD discussion in the README](../README.md#7-database-design).

## Gaps worth noting

- No requirement covers staff accounts or role-based permissions, although employees are expected to use the owner-side features.
- Data-protection obligations (for example, South Africa's POPIA) were not analysed explicitly; the plan addresses privacy only at the level of data minimisation.
- No acceptance criteria were written for individual requirements.
