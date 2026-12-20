# AXON pitch deck content

Editable deck: [Pitch Deck.pptx](<Pitch Deck.pptx>)

The deck uses Arial as the primary sans-serif and Georgia as the secondary font for short emphasis. It is widescreen (16:9), with 32–40 pt main titles, 24–32 pt headings, 18–24 pt body text, and 11 pt source notes. The route graphics and concept screens are editable PowerPoint shapes.

## 1. Project name, tagline, and team contact

**AXON**  
*Give waiting passengers a way to be seen.*

AXON is the product and Neuriss is the team name for this individual student project. The cover introduces a proposed single-route pilot. Contact Neuriss at [gerymevega@gmail.com](mailto:gerymevega@gmail.com), the address supplied by the founder for the deck.

**Evidence**

- [Business Logic v1.1](business-logic-v1.1.md) gives the project and team names, product purpose, and launch positioning.
- [Manuscript Draft](<Manuscript Draft.docx>), Section 3.1, identifies the project as an individual student effort.

## 2. Problem

**Waiting demand is hard to see.** Drivers can pass a pickup point without seeing waiting commuters, who may then have to keep waiting. JICA's published Davao evidence documents poor waiting conditions and long trips. It supplies regional context. The local pilot will test whether drivers miss waiting passengers and can see waiting demand in time to act.

**Evidence**

- [Sense Making](../planning/sense-making.md), Social factor, summarizes JICA’s 2018 Davao City infrastructure development report.
- [Business Logic v1.1](business-logic-v1.1.md), Project Details and Launch Positioning, frames the demand visibility problem.
- [Manuscript Draft](<Manuscript Draft.docx>), “Background of the Problem,” explains the regional evidence and the need to assess local pilot conditions.

## 3. Solution

**Community-powered passenger visibility.** Passengers contribute temporary waiting pins. Only verified drivers assigned to the selected route can see those pins. A nearby, safely stopped driver initiates a pickup prompt, and the passenger can confirm or decline it. The 15-minute waiting window starts when the request is created. Confirmation, cancellation, or expiry clears the pin. Ride booking and fare payments are outside the MVP.

The proposed Android mockups illustrate demand visibility and pickup coordination. Staff web tools support route setup, driver verification, and moderation.

**Evidence**

- [Business Logic v1.1](business-logic-v1.1.md), System Requirements 3–7 and MVP Features and Access, defines the waiting, map, pickup, expiry, and web operations.
- [Business Requirements](business-requirements.md), requirements 4–8, gives the user and functional requirements for those actions.
- [Use Case Model](use-case-model.md), use cases D–H, links the actions to their actors and outcomes.

## 4. Market opportunity

**Start with one local route.** One locally recognized route or service area defines the pilot's coverage. A small group of commuters and verified drivers would participate. The serviceable obtainable market (SOM) participant count remains unverified.

Local Tricycle Operators and Drivers Associations (TODAs) are potential organizational pilot partners and subscription customers. If the first pilot validates the workflow, it can be tested across additional local routes. Route selection, participation, and adoption remain unconfirmed.

**Evidence**

- [Business Logic v1.1](business-logic-v1.1.md), Launch Positioning and Pilot Decisions, defines the one-route entry point and conditional expansion.
- [Manuscript Draft](<Manuscript Draft.docx>), “Scope and Limitations,” identifies local TODAs as potential partners and organizational customers.
- [Sense Making](../planning/sense-making.md), Political factor, summarizes Philippine route-planning and supply-and-demand planning evidence. The source provides route-planning context. AXON participant counts remain unverified.

## 5. Business model

**Pilot first. Test willingness to pay.** The lean student MVP reuses existing equipment and uses free service tiers where sufficient. The feasibility analysis assumes an existing laptop and phone and an available second test phone.

The separate commercialization scenario assumes a hypothetical ₱1,500 monthly subscription per participating organization for web route administration, with one payer from Year 2 pending pilot validation and approval. Driver and passenger access stays free. Pricing and adoption are unvalidated. The conservative default case has a 10-year NPV of approximately **−₱2.52 million** at a 10% discount rate. All 12 modeled combinations show no payback.

**Evidence**

- [Feasibility Analysis](../planning/feasibility-analysis.md) supplies the rate, payer timing, access assumptions, discount rate, and negative NPV and payback results. The deck rounds −₱2,522,700 to −₱2.52 million.
- [Business Requirements](business-requirements.md), requirement 10, defines the conditional reuse of route-administration access and off-platform confirmation.
- [Manuscript Draft](<Manuscript Draft.docx>), “Scope and Limitations” and Section 3.1, describes prospective organizations and distinguishes the pilot from modeled commercialization.

## 6. Team

**Geryme M. Vega, Founder & Technical Lead, Neuriss.** The solo founder is responsible for planning, development, testing, and pilot operations. Requirements, use-case modeling, feasibility analysis, and effort estimation are completed planning work. The proposed execution covers the Kotlin Android app, Supabase-backed service, and two-phone verification.

**Evidence**

- [Manuscript Draft](<Manuscript Draft.docx>), Sections 3.1 and 7.1, gives the founder’s role and documented planning scope.
- [Business Requirements](business-requirements.md) and [Use Case Model](use-case-model.md) document the completed modeling work.
- [Business Logic v1.1](business-logic-v1.1.md), Notes, gives the stack and launch checks.
- [Feasibility Analysis](../planning/feasibility-analysis.md) models a sole Technical Lead and identifies available equipment for pilot tests.

## 7. Call to action

**Host AXON's first route pilot.** Invite local TODAs and route operators to propose a route and identify a small group of drivers and riders. Agree on verification and location retention before testing pin visibility and pickup confirmation on two Android phones. Contact [gerymevega@gmail.com](mailto:gerymevega@gmail.com) to discuss a route.

**Evidence**

- [Business Logic v1.1](business-logic-v1.1.md), Pilot Decisions and Launch Check, supports the ask and test steps.
- [Manuscript Draft](<Manuscript Draft.docx>), “Scope and Limitations” and Section 3.5, supports the prospective partner profile and the two-phone check.
