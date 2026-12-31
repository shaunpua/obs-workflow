# What we can observe, by business

A business is a chain of handoffs. **If a step leaves a date, a name and a status, we can observe it.**
The chains below are our judgement until real owners confirm them. Solar is partly backed by a survey (see the end).

## Eight signals (use as interview questions)

| Signal | Ask the owner |
|---|---|
| Waiting | Where do customers or jobs sit the longest? |
| Dropping off | At which step do people disappear? |
| Money owed | What have you finished but not collected? |
| Promises and expiry | What has a deadline that someone must remember? |
| Capacity | What do you run out of first? |
| Redo and complaints | What do you have to do twice? |
| Going quiet | Which regular customers have stopped? |
| Machines and bots | What breaks without anyone noticing? |

Don't observe staff's personal chats, keystrokes or screens, patient details we don't need, or anything nobody will act on.

## Businesses

| Business | Where money sticks | First number to watch | Verdict |
|---|---|---|---|
| Solar installer | Quote; parts and permit | Pesos in quotes older than 7 days with no next step | First |
| Aircon service | Cleaning due | Units past their cleaning date with no booking | Second |
| Renovation | Progress billing; final payment | Finished milestones not yet billed | Good after solar |
| Distributor | Collection; reorder | Overdue balance by age; regulars past their usual reorder date | Strong if we know one |
| Trucking | Signed delivery receipt | Days from delivery to invoice | Good |
| Auto repair | Approval; parts | Hours each car waits at every step | If a friend owns it |
| Training center | Instalments; attendance | Overdue instalments; absent twice in a row | If a friend owns it |
| Events and catering | Proposal; balance | Held dates with no payment | If a friend owns it |
| Accounting firm | Papers from clients | Clients with missing papers 10 days before a deadline | Not ranked yet |
| Clinic | Plan presented; recall | Presented plans with no next step | Later: health data |
| Recruitment | Documents | Open positions with no ready candidate | Later: personal data |
| Property manager | Cleaning; repairs | Units not ready on check-in day | Covered by MobiHost |
| Ad agency | Handoff; sale reported | Share of leads with a known result | Partner channel |

## Solar, end to end

| Step | Record | Warning |
|---|---|---|
| Inquiry | Source, ad, area, owner or renter | No reply after 30 open minutes |
| Bill and site check | Monthly bill, roof, visit date | Visit done, no quote after 2 days |
| Quote | Amount, version, expiry | Expires tomorrow with no reply |
| Deposit | Amount, date, financing status | Accepted, no deposit after 3 days |
| Parts | Missing item, supplier, promised date | Paid job waiting for a part |
| Permit | Date filed, receipt | Past 3 working days (LGU limit) |
| Install | Crew, dates, photos, serials | Crew booked, parts incomplete |
| Inspection and net metering | Certificate, utility filing, meter | Past 7 working days (inspection) or 10 (utility) |
| Final payment | Balance and what blocks it | Running, unpaid for 14 days |
| Service and referral | Output, faults, warranty, cleaning | Offline 2 days with no visit booked |

`poc/config/niches/solar.yaml` stops at "contract signed". Everything from parts onward is new.
Time limits without a source are starting points to agree with the client.

**Inverter monitoring:** makers' apps (Solarman, Growatt, Huawei FusionSolar) already show output and faults. Don't rebuild that.
Connect a fault to the customer, warranty and visit. API approval, cost and limits per brand are **not confirmed**; don't promise it yet.

## Sources

- Installer survey, April 2026, 20 firms, not nationally representative: weekly inquiries 114 → 456, installations (17 firms) 29.5 → 68.6; stockouts were every firm's main problem.
  https://www.newenergynexus.com/wp-content/uploads/2026/05/Briefing-Note_PH-Solar-installers.pdf
- LGU limits: https://www.pv-magazine.com/2026/02/04/philippines-accelerates-permits-for-solar-net-metering/
- Net-metering limit: https://ember-energy.org/latest-updates/payback-period-for-residential-rooftop-solar-in-the-philippines-falls-to-just-three-years-as-electricity-prices-surge/
