# Trucking companies: every filter, file and answer

The complete counts, examples and answers behind the [product page](https://apify.com/civicdataforge/fmcsa-carrier-authority-leads).

## Get trucking leads

| You want | Choose this list | Rows an order gave on December 25, 2026 |
|---|---|---|
| **Insurance cancelled, no new policy yet** | `Insurance cancelled`, `30` days | 1,561 |
| **License suspended for missing insurance**, with the days left to fix it | `License suspended for missing insurance`, `30` days | 1,252 |
| **Policy yearly date in the next 30 days** | `Insurance renewals coming up`, `30` days | 21,122 |
| **Approval coming**: published by FMCSA, not granted yet | `Approval coming`, `30` days | 6,224 |
| **License asked for, not granted yet**, with what is still missing | `License pending` | 22,900 in the United States, 394 in Canada, 3 in Mexico |
| **Newly approved carriers and brokers** | `Newly approved by FMCSA`, `30` days | 5,709 |
| **Back in business** after a suspension | `License back in force`, `30` days | 3,082 |
| **New number, same phone, email or street** as a company ordered off the road | `New number` | 21,728 |
| **Fined by FMCSA**, newest first, with the amount and the rule | `Fined by FMCSA, newest first` | 7,022, of them 6,350 in the United States |
| **Under an out-of-service order**, newest first | `Out-of-service orders` | 16,239 |
| **Freight brokers** | `Freight brokers` | 24,349 in the United States, 1,255 in Canada, 4 in Mexico |
| **Licensed companies by fleet size or age** | `Largest fleets`, `Newest companies` | 380,107 in all three countries |
| **Private fleets too** | the same two lists, "Only licensed" off | 2,253,907 active companies |

Lists leave out companies whose USDOT number is no longer active, although their license is: about 6 in 100 (a sample of December 25, 2026). The lists change every day, and you pay only for the rows you get. Where the table gives one number, it counts all countries together: about 4 of 100 licensed companies are in Canada or Mexico, and the choice **Country** leaves them out.

**Narrow any list** by:

- **Lane**: only companies that inspectors stopped in every state you name, for example Texas and Georgia, wherever the company is based.
- **Place**: country, state, city, county, ZIP code or its first digits, at most so many from each state.
- **Fleet**: trucks, drivers, truck make, truck age, weight class, engine maker, fuel, 28 kinds of cargo, hazmat, and kind of equipment (refrigerated, flatbed, tanker, container, car hauler and more).
- **License and insurance**: for hire or private, carrier or broker, interstate or inside one state, license status, insurance on file, or the name of the insurer.
- **State and city permits**: tow trucks, movers, fuel haulers, waste and debris haulers, oversize loads, in five states and cities.
- **Safety and record**: written up by inspectors for brakes, tires, lights, missing electronic logs, drugs or alcohol and 11 more subjects; fined by FMCSA, by kind of rule; reason of an out-of-service order, such as a failed safety audit or an unpaid fine; safety rating; record not renewed for two years.
- **Contact**: phone, mobile, email, own email domain, and no phone or email that ten other companies use too.

## What comes with each company

- **Contact**: officer (also first and last name), phone, mobile, fax, email, email domain, city, county, ZIP, mailing address. A mark when mail came back, and how many other companies use the same phone or email.
- **License**: USDOT and MC number, company type, status today, the day it was granted, and its history: suspended, reinstated, revoked. When a license was revoked or withdrawn and granted anew, the day is that of the new grant. When it was reinstated, the first grant stays and the day it came back stands beside it.
- **What is missing**: insurance, bond or process agent that a waiting or suspended license still lacks, and the days left.
- **Insurance**: insurer, policy number, coverage, required and on file, next yearly date, cancellation date, past insurers, policies cancelled in 24 months, cargo insurer, broker bond, and the bond that some large fleets keep in the place of insurance.
- **Out-of-service orders**: in force and lifted, date, reason.
- **Fines**: number, dollars in all, the last one, kind of rule, and each case with its number.
- **State and city permits**: kind, number, valid until, suspended or not; for New York City also the trucks registered there.
- **Fleet**: trucks, buses, tractors and trailers, owned and leased; drivers with a CDL, drivers beyond 100 miles; yearly miles.
- **States it was inspected in** over the last 24 months, with the number of inspections in each.
- **Trucks and trailers seen** at the roadside: makes, models, middle model year, how many are ten years or older, weight class, engine maker, fuel.
- **Safety**: inspections, share of vehicles and drivers taken off the road, what inspectors wrote up, FMCSA's five safety measures, crashes by year, crashes FMCSA marked not preventable.
- **Work**: for hire or private, cargo, hazmat, kind of equipment and SCAC code where EPA's SmartWay list has the carrier under its own name, safety rating.
- **Lead score** from 0 to 100, with the reasons.

The street address is given for fleets with 10 or more trucks and drivers, because many companies below that size are run from a home.

## How to use it

1. **To check companies**, paste them into **Check these companies**. That is all: the other boxes are not used.
2. **To get leads**, leave that box empty, pick a list, add states, and set how many.
3. Press **Start**. The rows appear in the table, and as a spreadsheet and a printable list.
4. For new leads every week, give the run a watchlist name, switch on **Only companies I have not received yet**, and schedule it. With a pasted list, that box gives only the lines you have not had an answer for yet.
5. To be told when a run is done, put a Slack, Teams, Make, Zapier or n8n address into **Message when done**.

Two runs with the same watchlist name never overlap: the second waits up to three minutes for the first, then stops without a charge. If a run with a watchlist name is ever cut off in the middle, nothing it gave you is charged again. Its last batch of rows may be missing from its table: the next run with that name gives you that batch again, free, as the files LAST-BATCH.csv and LAST-BATCH.json, and says so in its closing message.

## FAQ

Short answers about sources, freshness and contacts.

### Where does it come from?

From FMCSA, and from EPA, the traffic safety agency NHTSA and five states and cities. `SOURCES.md` in your order names each one with its number of rows.

| Subject | Rows in FMCSA's files on December 24, 2026 |
|---|---|
| Companies, active and not active | 2,253,907 and 2,295,059 |
| Licenses, and changes of licenses | 1,431,186 and 7,220,627 |
| Policies in force, and past policies | 490,263 and 7,769,223 |
| Out-of-service orders | 408,284 |
| Violations of the last 24 months | 6,642,314 |
| Crashes since January 2024 with a USDOT number | 418,688 |
| Inspections since December 25, 2024 | 5,711,778 |
| Inspections with their state, FMCSA's file of the last 24 months | 5,839,206 |
| Fines closed from January 2022 to November 26, 2026 (United States, Mexico, Canada) | 12,188, 850 and 132 |

### How fresh is it?

FMCSA posts new records once a day, and the lists are renewed every morning; `observedAt` on each row says when. **A pasted list is checked against FMCSA on every run**, so out-of-service orders, licenses and insurance are FMCSA's newest, or the row says that FMCSA did not answer. When contacts and fleet are from an earlier day, `recordNote` names it. Violations and safety measures change once a month, truck makes once a week.

### Which states and cities?

Read on December 25, 2026. The numbers are companies on the office's own list; for Washington, those whose permit is active:

| Office | Lists |
|---|---|
| Washington Utilities and Transportation Commission | freight 3,946, movers 243, solid waste 54, buses 125 |
| Nevada Transportation Authority | towing 232, movers 40, charter buses 119 |
| Texas Comptroller | fuel tax license (IFTA) 23,898, interstate truckers 3,563, motor fuel haulers 1,040 |
| New York City | building debris 970, trade waste 261, own waste 397, oversize loads 1,158 in 12 months |
| Connecticut | liquor transporters 102 |

A permit is put on a company only when the name and a second detail fit: USDOT number, phone, street or ZIP code, or when it is a registered name (Inc, LLC) that no other active company has. In New York, New Jersey, Connecticut, Pennsylvania, Nevada, Texas and Washington, 23,348 active companies were found that way.

For Washington's movers, solid waste haulers and buses we open the office's own page of each company, because its list shows a company as active when any one of its permits is. A canceled permit is left out.

### What is a settled fine?

A case that FMCSA has closed with an amount, such as a payment or a settlement. It is not a finding of guilt. FMCSA puts up a new list about every three months and lists far fewer cases for 2025 (618) than for the years before and after it.

### What does "Not checked" mean?

One of FMCSA's files did not answer, and it could still hold that company. Run the line again; that is a new row. "Not found" is only said when every file was read.

### What is an out-of-service order?

FMCSA's order to stop operating, for example after a refused safety audit or an unpaid fine. Orders that were lifted are listed apart.

### Does "same phone" mean the same owner?

No. It means that both companies gave FMCSA the same phone, email or street address. That can be one owner, one family or one yard. The row names both companies so you can judge.

### How many days does a suspended company have?

FMCSA's own files call a license inactivated once 35 days have passed without insurance. `suspensionDaysLeft` counts down from there.

### How are trucks counted?

`powerUnits` is trucks and buses, the number on FMCSA's company page. Pickups and other light vehicles stand in `otherVehicles`. Until December 2026 they were counted in `powerUnits`, so a saved order by fleet size can now give other companies.

### What do the states tell me?

Where inspectors stopped trucks of the company in the last 24 months, and how often. For example `TX: 12` means twelve inspections in Texas. The numbers change once a month.

### Where do the truck makes and ages come from?

From roadside inspections of the last 24 months. Weight class, engine maker and fuel are known for about 93 of 100 inspected trucks. Makes, years and counts are given, never vehicle or plate numbers.

### Where does the yearly policy date come from?

FMCSA records the day each policy took effect. The yearly date is the next time that day comes round.

### What do the crash numbers mean?

Recordable crashes reported to FMCSA, whoever caused them. States report late, so `crashesLastYear` is the 12 months that ended three months ago.

### Why is a column empty?

Because no file says anything about it. Empty never means no, none or clean.

### Can my software use it?

Yes: through the Apify API, Make, Zapier, n8n, Google Sheets or the Apify MCP server.

### A company wants to be left out

Open an issue with the USDOT number and it will be removed from this product.

Follow the rules on calls, texts and email (TCPA, Do Not Call, CAN-SPAM). Not affiliated with FMCSA, NHTSA, EPA, the US Department of Transportation or the states and cities named here.

## Input examples

Check a mixed list:

```json
{ "companies": "MC133655\nUSDOT 80806\nLandstar Ranger Inc, FL" }
```

Licenses about to be approved in Texas, only companies with a mobile phone:

```json
{ "mode": "approvals_coming", "states": ["TX"], "withinDays": 14, "requireMobile": true, "maxResults": 1000 }
```

Refrigerated carriers in two Texas cities with a policy date in the next 30 days:

```json
{ "mode": "insurance_renewals", "states": ["TX"], "city": "Houston, Dallas", "cargo": ["Meat or refrigerated food"], "withinDays": 30, "maxResults": 1000 }
```

Fleets of 5 to 50 trucks around Atlanta that inspectors wrote up for brakes or tires:

```json
{ "mode": "state_fleet_search", "county": "Fulton, GA; DeKalb, GA; Cobb, GA", "minPowerUnits": 5, "maxPowerUnits": 50, "citedFor": ["Brakes", "Tires"], "requireOperatingAuthority": false, "maxResults": 500 }
```

US carriers seen in both Texas and Georgia, with 10 trucks or more:

```json
{ "mode": "state_fleet_search", "inspectedIn": ["TX", "GA"], "country": "us", "minPowerUnits": 10, "maxResults": 1000 }
```

Carriers approved in the last 7 days, only the ones you have not received yet:

```json
{ "mode": "newly_approved", "withinDays": 7, "watchlist": "new-carriers", "onlyNewLeads": true, "maxResults": 5000 }
```

Tow companies in Nevada and haulers of building debris in New York City:

```json
{ "mode": "newest_carriers", "localPermits": ["Nevada: towing", "New York City: building debris"], "maxResults": 1000 }
```

## Output example

Some of the columns of one row:

```json
{
  "line": 3,
  "youPasted": "MC1234567",
  "readAs": "MC number",
  "answer": "Found",
  "explanation": "MC1234567 belongs to SAMPLE LOGISTICS LLC, USDOT 9999999, Tyler, TX. License active (Carrier). UNDER AN OUT-OF-SERVICE ORDER since 2026-12-22 (New Entrant Revoked - Refusal of Audit/No Contact).",
  "matches": 1,
  "dotNumber": "9999999",
  "legalName": "SAMPLE LOGISTICS LLC",
  "usdotStatus": "Active",
  "authorityStatus": "Active",
  "licenseGrantedOn": "2025-03-01",
  "underOutOfServiceOrder": "Yes",
  "outOfServiceDate": "2026-12-22",
  "outOfServiceReason": "New Entrant Revoked - Refusal of Audit/No Contact",
  "warning": "FMCSA shows an active license, but this company is under an out-of-service order since 2026-12-22: New Entrant Revoked - Refusal of Audit/No Contact",
  "phone": "(202) 555-0100",
  "county": "Smith County",
  "powerUnits": 1,
  "primaryInsurer": "Sample Mutual Insurance Company",
  "citedFor": ["Brakes: 2, 1 off the road", "Lights: 1"],
  "inspectedInStates": ["TX: 3", "OK: 1"],
  "truckClasses": ["Class 8: 1"],
  "engineMakers": ["Cummins: 1"],
  "crashesLastYear": 0,
  "leadScore": 70
}
```
