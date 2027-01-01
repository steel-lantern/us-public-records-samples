# Daycares in 16 states: every column, example and answer

The complete counts, examples and answers behind the [product page](https://apify.com/civicdataforge/multistate-childcare-licensing).

## Places by age, inspections and violations

| What | Where | Daycares on December 25, 2026 |
|---|---|---|
| **Licensed places by age**: infants, toddlers, preschool, school age | CA, CO, CT, MA, NY, VT | 28,277 |
| **Open places**, with the day they were reported | VT | 408 with an open place, 379 of them reported within a year |
| **Inspections, deficiencies, serious ones and complaints** on every row | CA, TX | 40,042 |
| **Inspections and complaints**, with Add inspection counts | CT, DE | 4,469 licenses |
| **Every violation**, with Add every violation | CA, CT, DE, TX | 246,029 violations |

A violation has its license number, the rule, and, in Connecticut, Delaware and Texas, the date and the state's words wherever they name nobody, the risk in Texas, and the correction date in Delaware and Texas. California publishes the rules and the date to correct them by. You get violations for lists of any size, and a second spreadsheet with one line for each.

## Look up your own list

Paste up to 5,000 lines: daycare names, directors, owners, license numbers, phones or emails, one per line. You get today's state record for each daycare found, and a file with an answer for every line. Each answer has the line number of your own list, blank lines counted, and the license that matched. When a state could not be read, a line without a match says "Not checked in full" and is free. Lines without a match are free, and a box without any name or number in it stops the order at no charge. Initials count: `J Smith` does not find A Smith. When a name fits more than 10 daycares, add the city after a comma: `Sunny Days, Plano`.

## Get only what is new

Give an order a name, such as `east-coast-centers`. The first order gives the whole list. The next one with that name gives only daycares that are new or changed: a new owner, contact, phone, email, address, capacity, rating or license status, or, in California, Connecticut, Delaware and Texas, a new violation. The row says what it was before and what it is now. Daycares that left the state's file come in a free list of their own.

### Only need Texas?

Use [Texas daycare leads](https://apify.com/civicdataforge/texas-childcare-licensing). It covers nearly the same Texas daycares as this list, so do not buy both. It adds 534 emails found on daycare websites, inspections and deficiencies, subsidies, programs and mailing address in separate columns. Choose this product when you want Texas together with other states.

## FAQ

Short answers about sources, new licenses and owners.

### Where does the data come from?

From the licensing files each state publishes, read fresh on every run. `source_url` links to the official page or file. On December 23, 2026 the files of New York, Texas, Connecticut and Delaware carried that day's date, California's was three days old, and Pennsylvania's five. Pennsylvania and Vermont publish monthly. Kentucky's comes from the State's child care assistance program and is refreshed every quarter.

### How do you know a daycare is new?

By the date of its first license, never by a renewal. California, Connecticut, Massachusetts, New York, Washington and Wisconsin publish it. In Texas, a first permit counts and a later full permit does not.

### Why is one daycare one row?

California and New York City give one center separate licenses for babies, preschool and school age. You get one row with the total capacity, and every license listed in `licenses`.

### How do you know which daycares share an owner?

By the company's name on the license. Without one, by the same company website or email domain, the same email, or the same phone. A person's name alone is never enough: email, phone, website or mailing address must match too. Church and school district names are not used. Locations are counted inside one state.

### Are closed and expired licenses in the list?

No. Closed licenses stay out, and so does any license more than 60 days past its published expiry date. Turn on **Include closed licenses** to add them. Kentucky's list is made once a quarter, so there a passed date does not leave a daycare out.

### What if a state's website is down?

You get the other states, you pay only for the rows delivered, and the final message names the state that is missing.

### Can I get inspections?

Yes. California and Texas rows always have the number of inspections, deficiencies, serious deficiencies and complaints. For Connecticut and Delaware turn on **Add inspection counts**. **Add every violation** lists each rule broken in all four states. The states' words are checked for names of children, parents and workers. They are shown only when all of them are ordinary words; otherwise they are left out, `text_withheld` says so, and you still get the rule and the date. On December 25, 2026 that kept 91% of the notes in Texas and 81% in Delaware. Every digit in a shown note is replaced by `[number]`, so no date or phone number is left in it, and email addresses are taken out. Rule, risk and dates have columns of their own. If a state's own files do not agree about a daycare on a day, its violation boxes are left empty, `checked_in_full` is `false` on the row, and the closing message says so.

### How are places by age counted?

As the state prints them. New York prints 0 for babies on some homes that may take them; such a 0 is left empty, and `capacity_note` has the state's own words. California gives infant and school-age places as separate licenses. Open places in Vermont are what the daycare itself reported on the day shown.

### May I call or email these daycares?

The records are public. Follow the usual rules for sales calls and email (Do Not Call list, CAN-SPAM). Vermont's rows are under the [Open Database License](https://opendatacommons.org/licenses/odbl/1-0/) and ask you to credit the Vermont Department for Children and Families if you publish them. New Jersey's rows come from NJDEP, which has not verified this product.

### Can I run it on a schedule, or from an AI agent?

Yes. Use an Apify schedule, the API, Make, Zapier or n8n, or the Apify MCP server. A weekly run with `licensedSince` set to `7 days` gives you each week's new daycares, and an order with a name gives you every change.

## Input examples

New daycares of the last 30 days, with a phone:

```json
{ "licensedSince": "30 days", "contact": "phone", "maxRecords": 1000 }
```

Centers for 60 children or more in two big counties:

```json
{ "states": ["California", "Illinois"], "county": "Los Angeles, Cook", "careType": "centers", "minCapacity": 60, "maxRecords": 2000 }
```

Every violation of the centers in two states, and only news from the second order on:

```json
{ "states": ["Connecticut", "Delaware"], "careType": "centers", "includeViolations": true, "rememberAs": "ct-de-centers", "maxRecords": 5000 }
```

Owners with 3 or more centers, one row each:

```json
{ "careType": "centers", "minLocations": 3, "oneRowPerOwner": true, "maxRecords": 2000 }
```

## Output

A made-up row, to show the main columns:

```json
{
  "name": "Example Steps Learning Center",
  "type": "Child Care Center",
  "care_type": "Center",
  "phone": "(215) 555-0142",
  "email": "office@example.com",
  "contact_name": "Sample Rivera",
  "contact_title": "Director",
  "owner": "Example Steps LLC",
  "owner_locations": 4,
  "website": null,
  "address": "2900 Sample St",
  "city": "Philadelphia",
  "county": "Philadelphia",
  "state": "PA",
  "zip": "19130",
  "capacity": 120,
  "license_number": "CER-00000000",
  "license_status": null,
  "first_licensed": null,
  "expiration_date": "2027-05-01",
  "quality_rating": "STAR 4",
  "rating": 4,
  "rating_out_of": 4,
  "mailing_address": "PO Box 100, Philadelphia, PA 19101",
  "source_url": "https://data.pa.gov/d/ajn5-kaxt",
  "source_updated_on": "2026-12-18"
}
```

Names are in normal capitals, phones in one format, dates as YYYY-MM-DD. An empty value means the state does not publish it. `source_updated_on` is the day the state last updated its file, for the 11 states that say so. The state's own row stays in `raw`.
