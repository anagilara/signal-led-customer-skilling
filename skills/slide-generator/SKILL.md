---
name: slide-generator
description: |
  Generate the customer skilling training plan PowerPoint deck from template/template.pptx:
  slide 1 is a customer-facing draft plan with a training schedule, slide 2 is an INTERNAL ONLY
  plan with delivery logistics, PDc calculation, trainers and SWR deadline.
  Called by signal-led-customer-skilling once proposed delivery sessions and slide inputs are
  available. Also use when asked to "create the skilling plan slides", "build the training plan
  deck", "generate the customer skilling PowerPoint" or "make the SWR submission slide".
  Do NOT use for catalog lookups, trainer capacity reports, HTML reports or Word documents.
  Output is a draft .pptx only; nothing is sent, booked or submitted.
metadata: {
  version: "1.1.32"
}
---

# Slide Generator

## Populate the customer skilling PowerPoint template

The input (training plan details and customer-specific information for the customer context, such as department, delivery preferences, and time zone) must be provided for all placeholders listed below. Missing or incomplete input may result in an inaccurate or incomplete training plan.

Use `template.pptx` as the base presentation from folder `template`. Replace all placeholders using current customer-specific data. Never reuse example values as defaults.

### Draft Plan 

Slide #1 - provide a concise overview of the proposed training plan, highlighting key objectives, target audience, and expected outcomes. Its a customer viewed slide that contains general training plan information.

Replace the following placeholders:

| Placeholder | Expected value | Example values |
|---|---|---|
| `{title}` | Short, customer-friendly training program title. | Microsoft 365 Copilot learning series; Copilot for HCD managers: proposed plan |
| `{customer-name}` | Customer's official name, department or academy. | Federal Reserve System Tech Academy; HCD |
| `{period-scope}` | Training period, delivery platform and technical environment. | Q1 2027, live on Microsoft Teams, in your GCC environment |
| `{session-period}` | Number of sessions and proposed delivery date range. | Ten live sessions, Jan 19 to Feb 23; Two 90-minute sessions, Jan 13 |
| `{time-zone}` | Customer's delivery time zone. | Eastern Time (ET); Pacific Time (PT) |
| `{deadline}` | Full date by which customer confirmation is required. | Friday, December 18, 2026; Wednesday, December 16, 2026 |
| `{how-runs}` | Three to five short statements describing delivery format, learning activities, environment limitations and practical application. | Live instructor-led demonstrations; No hands-on labs in GCC; Customer-relevant scenarios; Apply skills to everyday work |

### Populate Training schedule

Populate one table row per proposed session or offering, sorted chronologically.

| Column | Expected value | Example values |
|---|---|---|
| When | Day, date and local start time or time range. | Tue Jan 19, 2:00 PM; Wed Jan 13, 9:00–10:30 AM |
| Session | Customer-friendly session title. | Copilot in Excel; Copilot agents; Office hours |
| Length | Actual session duration. | 1 hr; 90 min; 2 hrs |
| Seats per class | Proposed or validated attendee capacity. | Up to 40; Up to 100 — pending confirmation; TBD |

Adapt the topic groups, number of offerings, confirmation requests and delivery descriptions to the actual customer requirements. Update the time zone in the table header and add or remove rows as needed.

### Internal Plan

Slide #2 - Provide a detailed view of the internal planning considerations, including delivery logistics, trainer assignments, and SWR submission requirements. This slide is strictly for internal use and should not be shared with the customer.


Replace the following placeholders:

| Placeholder | Expected value | Example values |
|---|---|---|
| `{customer-offer-name}` | Customer abbreviation or name, training offering and internal planning purpose. | FRB Copilot series: SWR submission sheet; HCD plan: design holds, delivery not ready |
| `{csm-name}` | Full name of the responsible CSM or requestor. Include SWR submitter and business segment when known. | Channing McGuffin; Hiram submits; Federal SLG |
| `{env}` | Customer tenant environment and delivery method. | GCC, virtual on Teams; Commercial, virtual; GCC High; On-site |
| `{start-time}` | Proposed session start times, including customer time zone. | Starts 11:00 AM or 2:00 PM ET; Starts 9:00 AM and 1:00 PM PT |
| `{deadline-internal}` | Internal SWR submission deadline, including required lead time and any scheduling risks. | Tue, Dec 15, 2026 — 5 weeks before Jan 19; Request window closed Dec 9 — handoff due Dec 16 |
| `{work-calculation}` | Total estimated PDc, monthly breakdown, delivery and preparation credits, number of MTTs and moderator requirements. | 12 PDc (Jan 5, Feb 7); 10 delivery + 2 prep, 2 MTTs. Alternatively: 2 PDc — 1 delivery + 1 prep; moderator excluded |
| `{features}` | Feature availability in the customer's tenant, limitations, validation requirements and fallback options. | Edit with Copilot not available in GCC; confirm tenant by Jan 5, otherwise teach Copilot Chat in apps. Notebooks and Analyst require tenant validation |
| `{format}` | Delivery format, content curation, module combinations, lab availability and customer-specific exclusions. | Demo only, no labs; two 1-hour modules back to back; Researcher, Analyst, then agent building; no SharePoint. Alternatively: 30 min foundations + 60 min app demos; agents in office hours |
| `{readiness}` | Staffing readiness, proposed trainers, backup trainers, qualification checks, registration requirements, policy conflicts and outstanding approvals. | 2 MTTs: J. Richards, A. Thelen. Backup: M. Mishal. Confirm GCC readiness. No Educate 360 overlap; 5–40 learners. Alternatively: Seat cap pending; confirm AER and trainer qualification |

### Populate the delivery schedule table

Create one row per proposed delivery session or offering, sorted chronologically. Similar to proposed delivery sessions, include all relevant details for each session to ensure accurate planning and resource allocation.

| Column | Expected value | Example values |
|---|---|---|
| When (ET) | Proposed day, date and start time. Change the header to the actual customer time zone. | Tue 1/19 2PM; Wed 1/13 9AM |
| Catalog item | Validated ESI catalog item ID or combination of IDs for combined modules. | MS-4018.S05; MS-4018.S02; MS-4018.S07 + S06; MS-4019.2 + MS-4019.3; AI-3025.S |
| Topic | Short internal training topic or course name. | Excel; PowerPoint; Word; Chat + Outlook; Agents |
| Length / seats | Combined session duration and proposed or validated attendee capacity. | 1 hr / 40; 2 hrs / 40; 90 min / 100 pending validation |
| Trainer | Proposed or confirmed MTT name. Use a shortened name to fit the table. | J. Richards; A. Thelen; B. Andrews; TBD |
| Est. PDc | Estimated credits attributable to the delivery, including preparation or moderator credits where applicable. | 1; 2 (1 + 1 prep); TBD — policy validation required |


### Data and quality rules

- Expect all relevant data to be sourced from customer communications, meeting transcripts, training catalog, SWR/AER records, trainer availability and applicable delivery policies and provided to the plugin for generating the training plan slides.
- Mark unknown values as **TBD**, **Pending confirmation**, or **Not verified**. Never invent data.
- Distinguish proposed, confirmed, approved and booked arrangements.
- Recalculate session counts, seat capacity and PDc estimates from actual inputs and applicable policies.
- Record sources, validation dates, assumptions and detailed calculations in speaker notes.
- Preserve the template's layout, fonts, colors and visual hierarchy. Keep text concise and prevent overflow.
- Keep slide 1 customer-facing and slide 2 strictly **INTERNAL ONLY**.
- Verify that no unresolved placeholders or previous customer data remain before returning the presentation.