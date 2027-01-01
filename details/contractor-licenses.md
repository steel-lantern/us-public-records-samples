# Contractor licenses: every state, city and county list

The complete counts, examples and answers behind the [product page](https://apify.com/civicdataforge/contractor-license-lookup).

## Check contractor licenses

**Contractor license lookup for 36 states and Washington, DC, in one list**, states mixed: license, bond, liability insurance, workers' compensation and discipline. For call lists there are 989,512 current licenses from 34 state lists, and 47,923 more from 32 city, county and special lists.

Paste up to **5,000 lines**, with the state at the end of a line (`Ace Roofing, WA`) or one state for the whole list.

- **By number, business name or person's name.** License holders, owners and officers are searched, too, where the board prints them, and the row says which one the name is. California's list names the business only. So do the lists of Alabama, Minnesota, Mississippi, Nebraska, Nevada, New York City home improvement and Delaware's business licenses; a line that is not found there says so.
- **No answer, no charge.** A line that is not found or could not be checked is free. It comes in a file of its own, NOT-FOUND.csv, with the reason and, when the line has a state, the official page.
- **Is it good today?** Every license gets Yes, No, Check or License only, and why: *"No: the license is active until 2028-03-31, but the workers' compensation policy ended 2026-12-01."*
- **What ends soon**: a license, bond, liability insurance or workers' compensation that ends within 30 days, or the number of days you set.
- **Only what changed**: give the list a name and run it again next week. You get, and pay for, only the lines that changed, with the old and the new value. A license that is no longer on its list is told in the free file.
- **Several licenses with the same name** come back marked "1 of 2", "2 of 2": the first 25, or all of them in a list you watch.
- **Discipline** from Arkansas, California, Colorado, Connecticut, Delaware, Florida, Illinois, Minnesota, Mississippi, New York, New York City and Washington: fines, revocations, strikes, debarments.
- **Names on public lists**: unlicensed contracting cases in Florida, the debarment lists of Connecticut, Massachusetts, New Jersey, New York, Pennsylvania, Illinois and Chicago, and, for every state, the federal exclusion list (SAM.gov, copy of December 24, 2026) when name and ZIP code are the same. A line without a license has no ZIP code, so nothing is said there about the federal list. The row says "same name", never more.

| Answer | Meaning |
|---|---|
| Yes | The license is active and everything the board prints for it is in force |
| No | The license, bond or a policy is not in force, or the company is debarred |
| Check | A bond or policy is missing, has no end date or starts later, the board uses a word such as Probation, or only a building permit names the license: look it up before you decide |
| License only | The license is active; this board prints no bond or insurance |

## How to use it

1. **To check licenses**, paste them into **Check these licenses** and choose the state.
2. For a repeated check, type a **watchlist name**, switch on **Only what changed since my last check** and schedule the run.
3. **To get leads**, leave that box empty. Choose states or tick lists, type a trade, and set how many.
4. Press **Start**. The rows appear in the table, and as a spreadsheet and a printable list. Lines without an answer are in NOT-FOUND.csv, free.

**You never pay for the same row twice.** If Apify has to restart an order, your maximum still holds, and any row that may have been lost on the way comes to you free in its own file, LAST-BATCH.csv.

For new leads every week, type a watchlist name, switch on **Only licenses I have not received yet** and schedule the run. Two runs with the same name never overlap: the second waits up to three minutes for the first, then stops without a charge. If a run with a watchlist name is ever cut off in the middle, nothing it gave you is charged again. Its last batch of rows may be missing from its table: the next run with that name gives you that batch again, free, as the files LAST-BATCH.csv and LAST-BATCH.json, and says so in its closing message.

## State lists

Current licenses, counted on December 25, 2026.

| List | Current licenses | With phone | With email | Also shown |
|---|---|---|---|---|
| California | 222,866 | 222,626 |  | Bond, workers' compensation, public-work debarments |
| Florida | 117,064 | 24,271 |  | Fines, revocations, claims paid by the state fund |
| Washington | 76,383 | 76,331 |  | Bond, liability, owners, officers, authorized signers, strikes and debarments |
| New Jersey | 75,051 |  | 68,555 |  |
| Virginia | 54,079 |  | 41,776 |  |
| Texas: HVAC, electrical, sign, elevator, well | 53,489 | 13,790 |  | Workers' compensation by name and ZIP code |
| Connecticut | 46,972 |  |  | Discipline as the status says |
| Oregon | 45,752 | 45,688 |  | Bond, liability, workers' compensation by name and ZIP code |
| Massachusetts: construction supervisors and building trades | 39,546 |  |  |  |
| Nebraska | 20,421 |  |  | In a check: phone, registration number, workers' compensation |
| Nevada | 19,289 | 17,388 |  | License limit |
| Colorado: electrical, plumbing | 19,024 |  |  | Discipline |
| Iowa | 18,644 |  |  | Owner |
| Arkansas | 18,102 | 17,995 |  | Officers, license limit; in a check: licenses that ended, violations yes or no |
| New York State: public work, elevator, mold | 17,565 | 17,493 |  | Workers' compensation at registration, debarment |
| Minnesota | 17,444 | 16,764 |  | Discipline, orders of the state |
| Delaware: every contractor with a state business license | 14,328 |  |  |  |
| New York City: general, plumbing, electrical | 14,181 | 14,180 | 11,696 | Building permits of the last 12 months |
| New York City home improvement | 13,691 | 13,255 |  | City charges and revocations |
| Mississippi | 13,249 | 13,180 |  | Classes; in a check: officers |
| Ohio: electrical, HVAC, plumbing, hydronics, refrigeration | 12,470 | 8,209 | 459 |  |
| Alabama | 11,229 | 11,215 |  | License limit |
| Texas plumbers | 8,776 | 4,313 |  | Liability |
| Utah: contractors on the public state registry | 7,558 | 5,916 | 5,798 | Classes; in a check: license number, end date, person in charge |
| Washington, DC | 6,063 |  |  |  |
| Oregon trades: electrical, plumbing, boiler | 5,625 |  |  |  |
| Illinois: roofing, alarm | 5,334 |  |  | Discipline |
| Delaware: electrical, plumbing, HVAC | 3,723 |  |  | Discipline |
| Vermont: master electricians and plumbers | 3,283 |  |  |  |
| Minnesota: heating and cooling | 2,742 | 2,700 |  | State bond |
| Oklahoma: registered roofers | 2,077 | 2,077 |  | Person in charge, commercial endorsement |
| Missouri: statewide electrical contractors | 1,262 |  |  | Person who holds the license, county |
| South Dakota: plumbing | 1,216 |  |  |  |
| North Dakota: electrical | 1,014 |  |  |  |

## City, county and special lists

They come with their state, or when you tick them.

| List | Current licenses | With phone | With email | Also shown |
|---|---|---|---|---|
| Nassau County, NY | 7,459 | 7,216 |  |  |
| Las Vegas | 5,590 | 5,377 |  |  |
| Arlington, TX (renewed each quarter) | 3,741 | 3,713 |  |  |
| Boulder, CO | 3,138 | 2,434 |  |  |
| Putnam County, NY | 2,831 | 2,823 |  |  |
| Miami-Dade County | 2,443 | 2,440 | 2,329 | Liability and workers' compensation dates |
| Thornton, CO | 2,413 | 2,406 |  |  |
| Wisconsin: wells and pumps | 2,251 | 2,247 | 2,174 |  |
| Pittsburgh | 2,143 |  |  |  |
| Illinois: registered for state building work | 1,864 | 1,837 |  |  |
| Sioux Falls, SD | 1,311 | 1,308 |  |  |
| Buffalo, NY | 1,306 | 978 |  |  |
| New Orleans | 1,190 | 1,057 |  |  |
| Chicago: home repair | 1,127 |  |  |  |
| Georgia: lead-safe firms | 1,031 | 1,030 |  |  |
| Iowa: lead firms | 1,023 |  |  |  |
| Gillette, WY | 981 |  |  |  |
| Aurora, CO: commercial building | 915 | 909 |  |  |
| Grand Junction, CO | 914 |  |  |  |
| Toledo, OH | 686 | 679 |  |  |
| Cleveland, OH | 659 | 658 |  |  |
| Montgomery County, MD | 585 | 479 |  |  |
| Delaware: septic, wells | 501 | 501 | 380 |  |
| Austin, TX: work in the street | 455 |  |  | Insurance end date |
| Clark County, NV: new in 2026 | 397 | 395 |  |  |
| Kansas City, MO (January 2026) | 347 |  |  |  |
| Laramie, WY (April 2026) | 300 |  |  |  |
| Shelby, OH (July 2026) | 163 | 163 |  |  |
| Highland, IN (August 2026) | 95 | 93 | 93 |  |
| Illinois: asbestos (September 2026) | 64 | 47 | 59 |  |
| Milwaukee, WI (October 2025) | 968, dated |  | 813 | With "Only current" off |
| Fremont County, CO (February 2026) | 244, dated | 244 |  | With "Only current" off |

**Tradespeople and others, only when ticked:** Texas 118,209, Oregon 41,277, California electricians (October 2026) 34,869, Virginia 30,525 (24,755 with email), Massachusetts 7,983, New Jersey 2,857, Vermont 2,218, South Dakota 2,104, registered contractors in Minnesota 15,723, and 115,116 people who applied for a Florida license. Also when ticked: contractors named with their state license number on building permits of the last two years, 1,326 in Mesa and Tempe, Arizona (1,019 with phone, 640 with email), 2,690 licenses in Las Vegas and 968 in New Hanover County, North Carolina. A check reads them all. Howard County, MD answers license numbers.

## FAQ

What the answers mean, what is charged and which states are covered.

### How fresh is it?

`recordDate` gives the date of each record where the board tells it. Most lists are read during your run, Florida's every morning. Some are lists the city or state last published between April and December 2026; `recordDate` gives the day, and an end date that has passed since then ends the license in your row, too. New York City home improvement and Oregon trades are renewed less often by their agencies. Kansas City last loaded its table in January 2026, Illinois its asbestos list in September 2026 and California its electrician list in October 2026. Arlington renews its list each quarter and prints no day, so `recordDate` is empty there.

### What does "Not found" mean?

The number or name is not in the board's file. The line is free and stands in NOT-FOUND.csv. California, Oregon, Virginia, Iowa, Ohio, Vermont, Nebraska and most cities list only licenses in force, so an expired, suspended or cancelled license there comes back as Not found, with a link to the board's own page. If a board does not answer, the line says "Not checked". New York City no longer updates its superintendent, site safety and elevator lists: a check says so, and they are not in the leads.

### What does a building permit say about a license?

That a contractor used this license number on that day. It does not say whether the license is in force today, so such a row always says Check. Arizona and North Carolina are answered this way, and Nevada numbers that are not on the state's list of active licenses: `lastPermitOn` is the day of the newest permit. For New York City the row adds how many building permits the contractor had in the last 12 months.

### What if I paste a personal number by mistake?

A number that looks like a Social Security number or is marked as a tax number is taken out before anything is shown or remembered. That line is not looked up: you get a free row that asks for the license number or the business name without it.

### Who is in the Utah list?

The contractors who asked to be on the state's registry. A name that is not there is answered "Not checked".

### How sure is workers' compensation in Texas and Oregon?

The states publish the policies without a license number. A policy is shown only when the company name and the ZIP code are the same, and the row says so.

### Which California licenses are included?

Classes A, B and B-2 and the C trades from C-2 to C-60. Contractors who hold only a C-61 limited specialty license are not in the list.

### Where do phones and emails come from?

From the license files. New Jersey, Virginia, Utah and New York City print emails. Florida has phones too; one is given only when a single person fits. `phoneFrom` says where a phone comes from.

### Can my software use it?

Yes: through the Apify API, Make, Zapier, n8n, Google Sheets or the Apify MCP server.

### A business wants to be left out

Open an issue with the license number and it will be removed from this product.

Follow the rules on calls, texts and email (TCPA, Do Not Call, CAN-SPAM). Rows of the State of Illinois, the Vermont Division of Fire Safety and the City of Cleveland are under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/); they may be shared again on the same terms. Rows of the State of Iowa, Washington, DC, Arlington, Texas and Tempe, Arizona are under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Chicago rows carry the city's notice. `sourceNote` says so on each row. Not affiliated with any license board.

## Output example

```json
{
  "line": 1,
  "youPasted": "1234567",
  "answer": "Active",
  "goodToday": "Yes",
  "goodTodayWhy": "Yes: the license is active until 2027-07-31, bond in force and workers' compensation in force until 2027-01-10. This board does not print liability insurance.",
  "warning": "Workers' compensation ends in 17 days (2027-01-10)",
  "businessName": "Sample Electric Inc",
  "trade": "Electrical",
  "licenseNumber": "1234567",
  "status": "Active",
  "expirationDate": "2027-07-31",
  "bondCompany": "Example Surety",
  "bondStatus": "In force",
  "workersCompCompany": "Example Insurance Company",
  "workersCompExpires": "2027-01-10",
  "phone": "(559) 555-0100",
  "city": "Fresno",
  "state": "CA"
}
```

Each row also has the address, issue date, policy and bond numbers, business type and owner where the board prints them.
