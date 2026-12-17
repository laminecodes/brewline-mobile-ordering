# BrewLine: GWorld + Starbucks Mobile Ordering

A proposal and interactive prototype that lets George Washington University students pay with **GWorld dining dollars** in Starbucks mobile ordering, so they can order ahead instead of waiting in line.

**[View the interactive prototype](https://fog-value-36036474.figma.site)**

*Team project, The George Washington University, December 2025.*
*Team: Lamine Diaby (team lead; project schedule and critical path), Mateo Moya, Careld Cruz, Awa Badjie, Thea Gomard*

## The problem

- GW students can't use GWorld dining dollars in the Starbucks app
- So they wait in line in person or pay out of pocket
- That creates rush-hour congestion and slow service at campus Starbucks locations

## Objectives

- Enable GWorld dining dollars on mobile orders
- Reduce long lines and peak-hour congestion
- Improve operational efficiency and user satisfaction
- Strengthen Starbucks' brand presence on campus
- Create a model other campus vendors could reuse

## Key assumptions

- Applies only to Foggy Bottom Starbucks locations
- Integration is technically feasible within Starbucks' infrastructure
- The experience stays consistent with the existing Starbucks app
- Requires support from GW Dining and Starbucks corporate
- High student adoption

## System design

We modeled the system with a context diagram and a Level 0 data flow diagram.

- **External entities:** GW faculty and students, the Starbucks store, the GWorld payment system
- **Processes:** Receive Order Request, Validate Payment, Update Transaction Records
- **Data stores:** Order database, Payment records
- **Key flows:** customer order → order details sent to the store → payment credentials validated by GWorld → completed transaction recorded → completed order and reward points returned to the customer

## Financial analysis

| | Amount |
|---|---|
| Upfront cost (Year 0) | $70,400 |
| Ongoing cost (Years 1–3) | $13,500 per year |
| Projected benefit (Years 1–3) | $100,000 per year |
| Discount rate | 6.5% (10-year Treasury yield 4.02% + 2.48% project risk premium) |
| **ROI** | **149%** |
| **Payback period** | **About 10 months** |

**Where the upfront cost goes:** software development and integration 64%, project management 11%, contingency 9%, UI/UX 7%, security and compliance 6%, marketing 3%.

**Where the ongoing cost goes:** maintenance and updates 56%, technical support 22%, transaction processing fees 15%, marketing 7%.

**Where the benefit comes from (per year):** increased transaction volume $60,000, student savings from dining dollar use $25,000, reduced in-store congestion $10,000, brand image and campus satisfaction $5,000.

## Project plan

| ID | Milestone | Depends on | Weeks |
|---|---|---|---|
| A | Project charter approved | – | 2 |
| B | System requirements finalized (approved by GW Dining and Starbucks) | A | 4 |
| C | Integration design completed | B | 2 |
| D | GWorld–Starbucks API developed and internally tested | C | 6 |
| E | User acceptance testing with students and staff | D | 4 |
| F | System go-live at Foggy Bottom Starbucks | E | 1 |
| G | Post-implementation review | F | 3 |

**Critical path:** A → B → C → D → E → F → G, **22 weeks** end to end.

## Prototype

Built with Figma Sites. Each screen is annotated with its purpose.

- GW single sign-on login, with separate student and administrator views
- Starbucks menu browsing and drink customization
- New GWorld payment option with the balance visible
- Queue tracking and wait-time estimates
- Order-ready notification and digital receipt

**Future features:** voice ordering, dietary filters, rewards integration (Starbucks Stars and GWorld points), saved favorites.

## Challenges and considerations

- Technical integration between the GWorld and Starbucks systems
- Data privacy standards
- Training baristas and GW staff
- Keeping the user experience smooth
- Load testing for peak hours

## Tools

Figma · Lucidchart · Data flow diagrams · Cost-benefit analysis · Critical path method
