# Long-Lead Equipment Risk Radar

Data centres are booming – in Finland alone 145 projects have been announced (Yle, 2026).

**The problem:** large power transformers can now take two to three years to deliver. One purchase order placed a few weeks too late can delay a whole project – and it is usually found only when the finish date has already moved.

**How this tool solves it:** it puts your purchase order dates next to your schedule dates and shows in seconds which equipment will arrive late, what the delay could cost, and what to order next.

**▶ Use it free:** https://sara-mostafshar.github.io/long-lead-equipment-risk-radar/

## Who it is for
Project managers, project controllers and cost engineers, planners and schedulers, procurement and expediting teams, logistics and transport coordinators (heavy transport, shipping and site delivery slots), construction and site managers, PMO (project management office) leads, EPC (engineering, procurement and construction) contractors, and owner's representatives such as data-centre developers – anyone who has to get long-lead equipment to site on time.

## Why it matters now
Data centres are booming – in Finland alone 145 projects have been announced (Yle, 2026). In Wood Mackenzie's Q2 2025 survey of the US market, large power transformers took about 128 weeks to deliver on average and switchgear about 44 weeks (reported by POWER magazine, Jan 2026). Every project competes for the same factory slots.

## What you get
- **Calculated delivery date** for every item = PO date + lead time + shipping
- **Delivery buffer** against the required-on-site date: Late (red), At risk (amber, under 4 weeks), OK (green)
- **Order-by date** – the last day you can still order and arrive on time, with days left for items not ordered yet
- **Estimated delay cost** – days late of the worst critical-path item × your delay cost per day
- A **what-if slider**: what if this vendor slips by X weeks?
- A **timeline** and a **plain-English summary** for management

## How to use
1. Open the link and click **Try the sample project**, or download the sample Excel template (start with its **Start here** sheet).
2. Fill in the `Settings` sheet (data date, warning threshold, delay cost per day) and the `Equipment` sheet (one row per item).
3. Take vendor, PO status and PO date from your purchase order list in SAP or another ERP system (in SAP, for example, report ME2L). Take required-on-site dates and critical-path flags from your schedule, for example Primavera P6.
4. Drop the file on the page.

## Abbreviations
- **PO** – purchase order
- **ERP** – enterprise resource planning, the company system for purchasing and cost (for example SAP)
- **ME2L** – an SAP report that lists purchase orders by vendor
- **Primavera P6** – scheduling software from Oracle
- **WBS** – work breakdown structure
- **EAC** – estimate at completion, the forecast final cost
- **MV / LV** – medium voltage / low voltage
- **UPS** – uninterruptible power supply
- **MW** – megawatt
- **PMO** – project management office
- **EPC** – engineering, procurement and construction

## Good to know
- The delay cost is an estimate, not a forecast. Confirm the real schedule impact with your scheduler and check what is already in your EAC.
- Calendar days throughout, no working-day calendar. Only one item drives the delay cost; delays are not added together.

🔒 Your file is read in your browser only. The sample project "Nordic DC-1" and its vendors are fictional.

## What's new
**Version 1.0.1 – 13 Dec 2026**
- Correct SAP report name: ME2L lists purchase orders by vendor.
- Clearer lead-time wording: two to three years applies to large power transformers; the survey covers the US market.

**Version 1.0 – 13 Dec 2026**
- First release.

## Use the online version
Please use the online version for the latest tested release: https://sara-mostafshar.github.io/long-lead-equipment-risk-radar/ – downloaded copies do not receive fixes and updates.

## License
Free to use, share and adapt under the [MIT License](LICENSE). Please keep the credit to Sara Mostafshar.
