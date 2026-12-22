# Zarsom Café – Digital Ordering and Management System (Academic Business Systems Project)

> **Group project:** *Helping Zarsom Café Grow in a Competitive Industry* – group **Workaholics Anonymous**
> **Institution:** IIE Rosebank International, Durban · Bachelor of Information Technology (Business Systems) · Work Integrated Learning project (module XBIT7219, Phase 1)
> **Nature of the work:** business analysis, systems analysis and design, and project planning for a **proposed** digital café ordering and management solution. It is a **design and documentation project – no working application was built or is claimed.**

---

## 1. Project overview

Zarsom Café (*ZAR Sisters on the Move* Café) is an owner-run café on the ground floor of the Rosebank International Durban campus. It is known to students and staff as "the canteen" and serves fast food (sandwiches, burgers, wraps) and occasional South African dishes.

The team chose the café because it was accessible to every member and because one team member had previously worked there. The brief was to investigate operational and customer-experience problems and to propose how technology could help. The team's proposal was a food-ordering application, inspired by delivery platforms such as Uber Eats but tailored to a single campus café.

This repository packages the **analysis, models and planning artefacts** from that project:

| Area | What is included |
|---|---|
| Business analysis | Problem identification, stakeholder analysis, scope, assumptions, constraints, success criteria |
| Systems analysis & design | Use case diagram, activity sequence diagram, entity relationship diagram |
| Project management | Work breakdown structure, Gantt chart, four-week plan, risk register |
| Research design | Planned customer survey, staff interviews and market research (no results are claimed) |

Detailed write-ups live in [`docs/`](docs/). Start with [`docs/project-overview.md`](docs/project-overview.md).

## 2. Business problem

The team identified the issues below through group brainstorming sessions and the group's own experience as regular customers. They are **informal observations by students, not an independent audit**, and none should be read as a verified finding about the café or its people.

1. Poor inventory management
2. Lack of adequate security in the café area
3. Cash-handling and potential theft concerns (takings kept in a container rather than a cash register)
4. A large menu with inconsistent product availability
5. Overcrowding during peak hours
6. Long customer waiting times
7. Order confusion and collection problems
8. Limited operational resources (small team, limited funds)
9. Inefficient stock purchasing (frequent small purchases from retail suppliers)
10. Difficulty maintaining consistent customer satisfaction

Each is traced to its source in [`docs/business-problem.md`](docs/business-problem.md).

## 3. Project objectives

From the project plan, the proposed solution aimed to:

- Let students and staff place food orders from their phones (prototype only).
- Support digital payments (SnapScan, EFT or card were named) so less physical cash is handled.
- Let owners update menu availability, including marking items "sold out".
- Provide simple inventory alerts so owners know when to restock.
- Enable pre-ordering and collection slots to reduce overcrowding and order mix-ups.
- Provide in-app rating and feedback tools.

Wider business goals: reduce waiting times, improve order accuracy, improve stock visibility, reduce unnecessary stock purchases and improve customer convenience.

## 4. Proposed system

> **Status: proposed design only.** Nothing below was implemented. The project plan states the group was producing **wireframes rather than a developed application**, with a limited budget and a four-week timeline.

**Customer-facing (proposed):** registration and login · digital menu browsing with images and descriptions · item availability · food customisation · advance ordering and scheduled collection · order tracking · digital payment · ratings and reviews.

**Owner/employee-facing (proposed):** menu management (add/edit items) · stock-availability updates · incoming-order view and order management · basic inventory tracking · stock alerts · viewing customer feedback.

| Capability | Documented in | Implemented? |
|---|---|---|
| Customer registration / login | Use case, sequence and ER diagrams | No – design only |
| Menu browsing, item details, availability | Project plan, use case diagram | No – design only |
| Advance ordering / scheduled collection | Project plan, use case diagram | No – design only |
| Order tracking | Use case, sequence diagram, WBS | No – design only |
| Digital payment | Project plan, use case, sequence, ERD | No – design only |
| Ratings and reviews | Project plan, use case, ERD | No – design only |
| Menu and stock management (owner) | Project plan, use case diagram | No – design only |
| Inventory tracking and stock alerts | Project plan, use case, ERD | No – design only |

**Wider concept shown only in the diagrams:** the use case and sequence diagrams also model promotions, a loyalty programme, sales reports/analytics, guest checkout and a "contact café" function. These go beyond the written project plan and objectives, so they are treated as an extended concept rather than committed scope. See [`docs/proposed-solution.md`](docs/proposed-solution.md).

**Non-digital improvements** were also discussed (separate "Order" and "Pickup" signage, an express menu for peak times, moving to wholesale suppliers, keeping the fridge stocked). During the 31 July 2025 team meeting I proposed a digital **QR-code menu**, which became part of the team's thinking about a digital ordering experience.

## 5. Requirements analysis

The project did not produce a formal requirements specification. [`docs/requirements-analysis.md`](docs/requirements-analysis.md) consolidates the requirements implied by the plan, the meeting discussions and the diagrams, and labels the source of each. In summary:

- **Functional:** account access, menu browsing and availability, ordering and scheduling, payment, order tracking, reviews; owner-side menu, stock and order management.
- **Non-functional (as documented in assumptions, constraints and risks):** works on Android/web; usable on mobile data as well as campus Wi-Fi; collects only essential personal data; relies on trusted local payment gateways; simple enough for owners to update the menu without help; low-cost prototyping approach.
- **Prioritisation:** MoSCoW prioritisation was **not** part of the project materials and is not invented here. The plan's only stated priority is that *ordering and payments* come first if time runs short.

## 6. System modelling

The diagrams below are web-optimised previews of the diagrams submitted with the project; the original submitted PDFs are in [`diagrams/original/`](diagrams/original/). They were produced by the student team (see [My contribution](#10-my-contribution)).

### Use case diagram
![Use case diagram](diagrams/use-case-diagram.svg)

*Two applications and three actors. The **Customer** can browse and search the menu, log in/sign up/check out as a guest, add to cart and check out (which includes making a payment through the **Payment Gateway** actor), view item details, schedule an order, track order status, rate and review, apply promotions/loyalty points and contact the café. The **Owner/Admin** can manage the menu and orders, track inventory, view sales reports, send promotions and manage a loyalty programme.*

### Entity relationship diagram
![Entity relationship diagram](diagrams/entity-relationship-diagram.svg)

*The data model for the proposed system – see [Database design](#7-database-design). The "EdrawMax" watermark comes from the original export.*

### Activity sequence diagram
![Activity sequence diagram](diagrams/activity-sequence-diagram.svg)

*A 35-step interaction flow (this is a UML-style sequence diagram, titled "Activity Sequence Diagram" in the submission) across ten participants: Customer, Zarsom App, Auth Service, Payment Gateway, Owner/Admin, Kitchen, Inventory System, Notification Service, Analytics and Loyalty. The customer opens the app, logs in or checks out as a guest, browses the menu with live stock, adds items and schedules pickup, and places the order; stock is reserved, payment is processed (or marked as cash) and the owner approves or cancels. An **Approved** path sends a ticket to the kitchen, pushes status updates to the customer, confirms collection, deducts stock, logs the sale, awards loyalty points and stores a review. A **Cancelled** path notifies the customer, refunds if needed and releases the stock. The diagram ends with the owner editing the menu and specials and viewing reports.*

## 7. Database design

The ERD ("zarsom cafe app prototype") defines **eight entities**. Attributes below are exactly as drawn; (PK) = primary key, (FK) = foreign key.

| Entity | Attributes | Purpose |
|---|---|---|
| **Customer** | CustomerID (PK), Name, phoneNumber, Email, Password | A registered app user who places orders and writes reviews |
| **Order** | orderID (PK), orderDate, orderTime, Status, CustomerID (FK) | A customer's order and its progress |
| **OrderItem** | orderID (FK), itemID (FK), Quantity | Line items linking an order to the menu items and quantities requested |
| **menuItem** | ItemID (PK), itemName, Price, Category, stockStatus | A food or drink item offered on the menu |
| **Owner** | OwnerID (PK), Name, Email, Password | The café owner/administrator account |
| **Payment** | paymentID (PK), Amount, paymentMethod, paymentDate, orderID (FK) | The payment made for an order |
| **Review** | feedbackID (PK), customerID (FK), orderID (FK), Rating, Comment | Customer feedback about an order |
| **Inventory** | inventoryID (PK), itemID (FK), itemsAvailable | Stock quantity for a menu item |

**Relationships as drawn:**

- Customer **1 – many** Order, and Customer **1 – many** Review.
- Order **1 – many** OrderItem; each OrderItem refers to a menu item.
- Order **1 – 1** Payment, and Order **1 – 1** Review.
- menuItem **1 – 1** Inventory.
- Owner **1 – many** menuItem and Owner **1 – many** Inventory (the owner maintains the menu and stock).

**Retrospective observations** (my own review for this portfolio – *not* part of the submitted work, and the diagram itself has not been altered):

- OrderItem shows two foreign keys but no explicit primary key; a composite key (orderID + itemID) would be the natural choice.
- The OrderItem–menuItem multiplicity labels read "1" at OrderItem and "*" at menuItem; a menu item normally appears on *many* order lines, so the labels look reversed.
- Order has no field for a scheduled pickup time or total, although scheduled collection is a core objective, and Payment has no status/refund field although the sequence diagram includes refunds.
- Customer and Owner store a "Password" attribute and there is no employee or role entity. A real implementation would store salted password hashes (not plain passwords) and model staff roles and permissions – an access-management point I would raise in a design review.

**No operational database was built.** The ERD is a conceptual/logical design only.

## 8. Project management

| Artefact | Summary | Detail |
|---|---|---|
| **Scope** | In scope: clickable prototype (ordering, payment, menu management), demo screens, inventory alert concept, feedback form, short user guide. Out of scope: commercial launch, external delivery-platform integration, long-term maintenance | [`docs/project-scope.md`](docs/project-scope.md) |
| **Constraints** | Limited budget (wireframes, not a finished app); four-week timeline; Android/web demo only | [`docs/project-scope.md`](docs/project-scope.md) |
| **Stakeholders** | Owners, café staff, customers (students and others), project team | [`docs/stakeholder-analysis.md`](docs/stakeholder-analysis.md) |
| **Risk register** | Six risks with likelihood, impact, mitigation, owner and contingency | [`docs/risk-analysis.md`](docs/risk-analysis.md) |
| **Timeline, WBS, Gantt** | Four-week plan; three-level WBS with task owners; phased Gantt chart | [`docs/project-planning.md`](docs/project-planning.md) |

**Four-week timeline (from the project plan):** Week 1 research and wireframe design · Week 2 prototype (basic order and payment flow) · Week 3 testing with students and owners · Week 4 finalise and hand over demo and guide.

### Work breakdown structure
![Work breakdown structure](diagrams/work-breakdown-structure.svg)

*Cropped from a much larger page. The original export shows a strikethrough on every label; the text remains readable and is transcribed in [`docs/project-planning.md`](docs/project-planning.md).*

### Gantt chart
![Gantt chart](diagrams/gantt-chart.svg)

*"Zarsom Café Ordering App – Prototyping Timeline": four phases (Discovery & Research, Low-Fidelity Design, High-Fidelity Mockups, Usability Testing & Refinement). Note that the chart's date axis spans roughly seven weeks, whereas the written plan describes a four-week timeline; the two were not reconciled in the submission.*

## 9. Research and requirements gathering

The plan describes three data-gathering approaches:

1. **Customer survey** – an online (Microsoft Forms) survey for students and other customers about their view of the café and suggested changes. It was created by a team member and shared via a QR code.
2. **Staff interviews** – to understand working conditions and needs.
3. **Market research** – visiting other canteens and cafés nearby to see how the café could differentiate itself.

The team also held planning meetings and agreed to prepare interview questions for a site visit. **No survey results, interview findings or market-research data are included or claimed**, and the submitted materials contain no survey responses. Success criteria such as "65% of surveyed students say the app makes ordering easier" are *targets*, not results. See [`research/customer-research-overview.md`](research/customer-research-overview.md).

## 10. My contribution

This was a five-person group project. I do not claim ownership of the whole.

**Team roles documented in the project plan**

| Member | Documented role |
|---|---|
| Diya Nandkoomar | Compiled the project plan; co-created diagrams and charts |
| Tariq Maharaj (me) | Co-created diagrams and charts |
| Rabia Bibi Ally | Created the customer survey |
| Zinhle Sifundo Dlamini | Meeting minutes and secretarial duties |
| Nhlakanipho Mbongeni Ndlovu | Compiled the objectives, scope, deliverables, stakeholder, assumptions, constraints, success-criteria, timeline and risk-register sections |

**My documented involvement**

- **Diagrams and charts:** credited with Diya in the plan. In the WBS I am the owner of *Analysis and Diagramming*, with the **Use Case Diagram**, **Activity Sequence Diagram** and **Gantt Chart** assigned to me. The WBS assigns the **Entity Relationship Diagram** to Diya; I treat it as a joint team diagram.
- **Idea contribution:** at the 31 July 2025 team meeting I proposed a **digital menu accessed by QR codes** on tables and counters, and suggested presenting the owners with a proposal including digital menu mock-ups.
- **Planned prototyping tasks:** the WBS also lists me on screen-design tasks (owner/employee screens and workflow with Zinhle; menu, search, cart and payment screens with Diya). These are *planned assignments*; no wireframes or screens were part of the submission, so none are published.
- **Participation:** I took part in the team's problem-identification and solution meetings.

## 11. Lessons learned

- **Business analysis & problem identification** – turning informal observations into a structured problem list, and being explicit about their evidence level.
- **Requirements gathering** – planning survey, interview and market-research approaches, and learning to separate stated needs from assumed ones.
- **Stakeholder analysis** – recognising that owners, staff and customers have different needs, and that owner buy-in was the main adoption risk.
- **Systems analysis and design** – modelling one concept from several viewpoints (use cases, interactions, data) and noticing where the models disagree with the written scope.
- **ERD modelling** – defining entities, keys and relationships, and reviewing them critically afterwards (see the observations in section 7).
- **Business process improvement** – pairing digital changes with simple non-digital fixes such as signage, an express menu and better purchasing.
- **IT project planning** – WBS, Gantt chart and a four-week plan; the mismatch between the Gantt timeline and the written timeline was a useful lesson in keeping planning artefacts consistent.
- **Risk identification** – building a risk register with mitigation, ownership and contingency, including privacy and adoption risks.
- **Customer experience analysis** – looking at queues, order mix-ups and menu visibility from the customer's side.
- **Team collaboration** – dividing work across five people, meeting online and combining everyone's artefacts into one submission.

## 12. Project limitations

- This was an **academic exercise**, not a commissioned engagement.
- The intended system was a **prototype/design concept**; the plan describes wireframes rather than a developed app.
- The timeline was **limited to four weeks**.
- **Development resources and budget were limited.**
- **No full commercial launch** was in scope.
- **No integration with external delivery platforms** (e.g. Uber Eats, Mr D) was in scope.
- No survey results, user-testing results or implementation evidence are included, so no claim is made that the proposed benefits were achieved.
- No source code or prototype files were part of the submitted materials, so this repository contains none.

## 13. Disclaimer

This is an academic Business Systems project. The proposed system is a design concept and **must not be interpreted as a fully operational commercial ordering platform**. Observations about the café reflect the students' informal views at the time and have not been independently verified. Zarsom Café has not endorsed this repository.

## Repository structure

```
├── README.md
├── docs/
│   ├── project-overview.md
│   ├── business-problem.md
│   ├── project-scope.md
│   ├── stakeholder-analysis.md
│   ├── requirements-analysis.md
│   ├── proposed-solution.md
│   ├── risk-analysis.md
│   └── project-planning.md
├── diagrams/           (previews of the five submitted diagrams)
│   └── original/       (the original submitted PDFs)
└── research/
    └── customer-research-overview.md
```

**Not published:** the original assignment document, meeting minutes (summarised instead), the survey instrument and any personal or business-sensitive information.

## Licence and ownership

This was a **collaborative academic project**, and the diagrams and documents were created by the group. No open-source licence has been applied because redistribution permission from all co-authors and the institution has not been confirmed. All rights remain with their respective authors. Please contact the repository owner before reusing any material.
