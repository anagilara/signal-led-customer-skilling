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
  version: "1.1.33"
}
---

# Slide Generator

## Input source

Read the **Slide input block** (Template G) of the draft skilling plan that `signal-led-customer-skilling` produced, supplied inline or as a saved Markdown file. Use that block as the single source of truth: map its items to the template's placeholders and table columns by meaning (the block uses descriptive labels, not placeholder names), and take every value, training schedule row and delivery row from it. Do not re-derive values from other sections or from the examples below. If the block is missing, read the same facts from the draft's customer schedule, runbook and rota, monthly PDc ledger, gate tables and customer-view draft, and say so in the speaker notes. If a placeholder has no value in the draft, fill it with **TBD** or **Pending confirmation**, never an example value. After filling the template, recount the sessions, dates, seats and PDc total against the source and fix any difference before returning the file.

## Populate the customer skilling PowerPoint template

The input (training plan details and customer-specific information for the customer context, such as department, delivery preferences, and time zone) must be provided for all placeholders listed below. Missing or incomplete input may result in an inaccurate or incomplete training plan.

Use `template.pptx` as the base presentation from folder `template`. Replace all placeholders using current customer-specific data. Never reuse example values as defaults.

### Draft Plan 

Slide #1 - provide a concise overview of the proposed training plan, highlighting key objectives, target audience, and expected outcomes. Its a customer viewed slide that contains general training plan information.

Replace the following placeholders:

| Placeholder | Expected value | Example values |
|---|---|---|
| `{title}` | Short, customer-friendly training program title. | Contoso Copilot learning series; Copilot for Fabrikam managers: proposed plan |
| `{customer-name}` | Customer's official name, department or academy. | Contoso Learning Academy; Fabrikam Finance |
| `{period-scope}` | Training period, delivery platform and technical environment. | Q3 2030, live on Microsoft Teams, in your commercial environment |
| `{session-period}` | Number of sessions and proposed delivery date range. | Eight live sessions, Aug 6 to Sep 10; Two 90-minute sessions, Aug 12 |
| `{time-zone}` | Customer's delivery time zone. | Central Time (CT); Mountain Time (MT) |
| `{deadline}` | Full date by which customer confirmation is required. | Friday, July 12, 2030; Wednesday, July 10, 2030 |
| `{how-runs}` | Three to five short statements describing delivery format, learning activities, environment limitations and practical application. | Live instructor-led demonstrations; No hands-on labs in this environment; Customer-relevant scenarios; Apply skills to everyday work |
| `{step1-name}` | Name of the first learning theme: a customer-friendly group of related sessions, not a catalog code. Keep it under about 30 characters. | Create in your apps; Foundations |
| `{step1-desc}` | One short line on what the first theme covers, using only the customer's actual session topics. | Topic A, Topic B and Topic C in the app |
| `{step2-name}` | Name of the second learning theme. | Work across tools; Go deeper |
| `{step2-desc}` | One short line on what the second theme covers. | Topic D and Topic E together |
| `{step3-name}` | Name of the third learning theme. | Put it to work; Apply |
| `{step3-desc}` | One short line on what the third theme covers. | Topic F, then build your own |

Group the proposed sessions into exactly three themes in the order they are taught, so that every session in the schedule belongs to one theme. If the plan has only two themes, name the third as the follow-on step the draft proposes (for example the next decision or a practice step) and mark it **Pending confirmation**. Never leave a `{stepN-name}` or `{stepN-desc}` unresolved, and never reuse theme names or topics from a previous customer.

### Fixed text on slide 1 and slide 2 that must be rewritten

The template still contains sentences that are not placeholders. Rewrite each one from the actual plan, keeping the length and style, so no previous customer's details remain.

| Template text (slide) | Rewrite from |
|---|---|
| "One class per proposed day, {time-zone}. Two offerings of each topic, up to 40 attendees per class." (slide 1, under `{session-period}`) | The real classes per day, offerings per topic and seat limit in the schedule. If the offerings or seats vary, say so plainly or write "seats to be confirmed". Keep `{time-zone}` filled. |
| "Classes to keep, expected seats per class, program contact, champions lead, Copilot licenses in GCC and dates to avoid. Each attendee registers individually." (slide 1, under "Please confirm by") | The actual "Please confirm by" list in the customer-view draft. Name the real environment, not GCC, unless the customer is in GCC. |
| "Gate: GCC feature check" (slide 2 label) | The real environment gate, for example "Gate: tenant feature check". Use GCC only for a GCC customer. |

### Populate Training schedule

Populate one table row per proposed session or offering, sorted chronologically.

| Column | Expected value | Example values |
|---|---|---|
| When | Day, date and local start time or time range. | Tue Aug 6, 2:00 PM; Mon Aug 12, 9:00–10:30 AM |
| Session | Customer-friendly session title. | Topic A in the app; Topic B overview; Office hours |
| Length | Actual session duration. | 1 hr; 90 min; 2 hrs |
| Seats per class | Proposed or validated attendee capacity. | Up to 30; Up to 80 — pending confirmation; TBD |

Adapt the topic groups, number of offerings, confirmation requests and delivery descriptions to the actual customer requirements. Update the time zone in the table header and add or remove rows as needed.

### Internal Plan

Slide #2 - Provide a detailed view of the internal planning considerations, including delivery logistics, trainer assignments, and SWR submission requirements. This slide is strictly for internal use and should not be shared with the customer.


Replace the following placeholders:

| Placeholder | Expected value | Example values |
|---|---|---|
| `{customer-offer-name}` | Customer abbreviation or name, training offering and internal planning purpose. | Contoso series: SWR submission sheet; Fabrikam plan: design holds, delivery not ready |
| `{csm-name}` | Full name of the responsible CSM or requestor. Include SWR submitter and business segment when known. | Sample CSM; Sample submitter submits; Sample segment |
| `{env}` | Customer tenant environment and delivery method. | Commercial, virtual on Teams; Government cloud, virtual; On-site |
| `{start-time}` | Proposed session start times, including customer time zone. | Starts 10:00 AM or 1:00 PM CT; Starts 9:00 AM and 1:00 PM MT |
| `{deadline-internal}` | Internal SWR submission deadline, including required lead time and any scheduling risks. | Tue, Jul 2, 2030 — 5 weeks before Aug 6; Request window closed Jun 25 — handoff due Jul 3 |
| `{work-calculation}` | Total estimated PDc, monthly breakdown, delivery and preparation credits, number of MTTs and moderator requirements. | 10 PDc (Aug 4, Sep 6); 8 delivery + 2 prep, 2 MTTs. Alternatively: 2 PDc — 1 delivery + 1 prep; moderator excluded |
| `{features}` | Feature availability in the customer's tenant, limitations, validation requirements and fallback options. | Feature X not available in this tenant; confirm tenant by Jul 15, otherwise teach the available alternative. Feature Y requires tenant validation |
| `{format}` | Delivery format, content curation, module combinations, lab availability and customer-specific exclusions. | Demo only, no labs; two 1-hour modules back to back; no customer data sources. Alternatively: 30 min foundations + 60 min app demos; extra topic in office hours |
| `{readiness}` | Staffing readiness, proposed trainers, backup trainers, qualification checks, registration requirements, policy conflicts and outstanding approvals. | 2 MTTs: A. Trainer, B. Trainer. Backup: C. Trainer. Confirm tenant readiness. No partner overlap; 5–40 learners. Alternatively: Seat cap pending; confirm AER and trainer qualification |

### Populate the delivery schedule table

Create one row per proposed delivery session or offering, sorted chronologically. Similar to proposed delivery sessions, include all relevant details for each session to ensure accurate planning and resource allocation.

| Column | Expected value | Example values |
|---|---|---|
| When (ET) | Proposed day, date and start time. Change the header to the actual customer time zone. | Tue 8/6 2PM; Mon 8/12 9AM |
| Catalog item | Validated ESI catalog item ID or combination of IDs for combined modules. | Validated ID from the catalog read; two IDs joined with + for combined modules; TBD |
| Topic | Short internal training topic or course name. | Topic A; Topic B; Topic C + Topic D |
| Length / seats | Combined session duration and proposed or validated attendee capacity. | 1 hr / 30; 2 hrs / 30; 90 min / 80 pending validation |
| Trainer | Proposed or confirmed MTT name. Use a shortened name to fit the table. | A. Trainer; B. Trainer; TBD |
| Est. PDc | Estimated credits attributable to the delivery, including preparation or moderator credits where applicable. | 1; 2 (1 + 1 prep); TBD — policy validation required |


### Data and quality rules

- Expect all relevant data to be sourced from customer communications, meeting transcripts, training catalog, SWR/AER records, trainer availability and applicable delivery policies and provided to the plugin for generating the training plan slides.
- Mark unknown values as **TBD**, **Pending confirmation**, or **Not verified**. Never invent data.
- Distinguish proposed, confirmed, approved and booked arrangements.
- Recalculate session counts, seat capacity and PDc estimates from actual inputs and applicable policies.
- Record sources, validation dates, assumptions and detailed calculations in speaker notes.
- Preserve the template's layout, fonts, colors and visual hierarchy. Keep text concise and prevent overflow.
- Keep slide 1 customer-facing and slide 2 strictly **INTERNAL ONLY**.
- Verify that no unresolved placeholders (including `{step1-name}` to `{step3-desc}`) or previous customer data remain before returning the presentation. Search every slide's text for `{`, `}`, "GCC", "Researcher", "Excel", "40 attendees" and other leftovers from the template's original customer, and keep them only when the plan truly says so.