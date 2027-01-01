# Texas daycares: every column, example and answer

The complete counts, examples and answers behind the [product page](https://apify.com/civicdataforge/texas-childcare-licensing).

## Look up your own list

Paste up to 5,000 lines: daycare names, directors, operation numbers, phones or emails, one per line. You get today's State record for each daycare found, and a file with an answer for every line. Each answer has the line number of your own list, blank lines counted, and the license that matched. Lines without a match are free, and a box without any name or number in it stops the order at no charge. Initials count: `J Smith` does not find A Smith. When a name fits more than 10 daycares, add the city after a comma: `Sunny Days, Plano`.

## Get only what is new

Give an order a name, such as `houston-centers`. The first order gives the whole list. The next one with that name gives only daycares that are new or changed: a new director, phone, email, address, capacity, rating or permit, or a new violation. The row says what it was before and what it is now. Daycares that left the State's file come in a free list of their own.

## FAQ

Sources, new daycares, shared owners, inspections and schedules, answered.

### Where does the data come from?

From three State files, read fresh on every run: [daycare licenses](https://data.texas.gov/d/bc5r-88dy) and [inspections](https://data.texas.gov/d/m5q4-3y3d) from Texas Health and Human Services, and [Texas Rising Star ratings](https://data.texas.gov/d/wmur-pmzc) from the Texas Workforce Commission. Emails marked `daycare_website` come from the daycare's own site.

### How do you know a daycare is new?

By the kind of permit. A center's first permit is an "initial" one; the full permit follows later, often about a year on. A list sorted by permit date alone mixes in daycares that have been open for a long time. This one counts first permits only: 115 in the last 30 days, 389 in the last 90.

### How do you know which daycares share an owner?

They give the State the same website, the same company email or the same owner's email address. Free mail providers like Gmail never count as a company. `group_locations` counts every Texas location of the group.

### Can I get inspection details?

Yes, for any list. Turn on **Add inspections and violations**: each daycare gets every visit and every violation of about the last five years, with the rule, the risk, what the inspector wrote and the correction date, plus counts for the last two years. A second spreadsheet has one line for each violation. Notes are checked for names of children, parents and workers. A note is shown only when all its words are ordinary words; otherwise it is left out, `note_withheld` says so, and you still get the date, rule, risk and correction date. On December 25, 2026 that kept 118,965 of the State's 130,787 notes. Every digit in a shown note is replaced by `[number]`, so no date or phone number is left in it, and email addresses are taken out. Rule, risk and dates have columns of their own. If the State's own files do not agree about a daycare on a day, its violation boxes are left empty, `checked_in_full` is `false` on the row, and the closing message says so. The [visits](https://data.texas.gov/d/m5q4-3y3d) and [violations](https://data.texas.gov/d/tqgd-mf4x) are the State's own files.

For the sections checked at each inspection, put up to 50 operation IDs in **Exact operation IDs** and turn on **Add inspection history**.

### May I call or email these daycares?

Yes, the records are public. Follow the usual rules for sales calls and email (Do Not Call list, CAN-SPAM).

### Can I run it on a schedule, or from an AI agent?

Yes. Use an Apify schedule, the API, Make, Zapier, n8n or Google Sheets, or call it as a tool through the Apify MCP server. A weekly run with **Newly permitted since** set to `7 days` gives you each week's new daycares, and an order with a name gives you every change.

## Input examples

New daycares of the last 90 days, with a phone:

```json
{ "permittedSince": "90 days", "contact": "phone", "maxRecords": 1000 }
```

Independent centers in two counties, for 50 children or more, with an email:

```json
{ "county": "Harris, Fort Bend", "operationType": "centers", "maxLocations": 1, "minCapacity": 50, "contact": "email", "maxRecords": 2000 }
```

Two directors and a brand, by name:

```json
{ "name": "Maria Garcia, Jane Smith, Montessori", "maxRecords": 1000 }
```

Every center in Harris County with all of its violations, and only news from the second order on:

```json
{ "county": "Harris", "operationType": "centers", "includeViolations": true, "rememberAs": "harris-centers", "maxRecords": 5000 }
```

Owners and chains with 3 or more locations, one row each:

```json
{ "minLocations": 3, "oneRowPerGroup": true, "maxRecords": 1000 }
```

## Output

A made-up row, to show the columns:

```json
{
  "name": "Example Steps Learning Center",
  "director": "Sample Rivera",
  "contact_name": "Sample Rivera",
  "contact_is": "Director",
  "phone": "(713) 555-0142",
  "email": "office@example.com",
  "email_from": "daycare_website",
  "email_page": "https://example.com",
  "website": "https://example.com",
  "type": "Licensed Center",
  "capacity": 120,
  "group": "example.com",
  "group_locations": 4,
  "rising_star": 4,
  "rising_star_until": "2028-05-31",
  "first_permit_on": null,
  "street": "2900 Sample St",
  "city": "Houston",
  "zip": "77002",
  "county": "Harris",
  "mailing_street": "PO Box 100",
  "mailing_city": "Houston",
  "mailing_state": "TX",
  "mailing_zip": "77001",
  "ages_served": ["Infant", "Toddler", "Pre-Kindergarten"],
  "hours": "06:30 AM-06:00 PM",
  "accepts_subsidies": true,
  "last_inspection": "2026-11-13",
  "total_inspections": 14,
  "deficiencies_high": 1,
  "reports_investigated": 2,
  "state_file_updated": "2026-12-25",
  "violations_2_years": 1,
  "violations": [
    {
      "on": "2026-02-04",
      "standard": "746.3407 - Maintenance of Building, Grounds and Equipment",
      "risk": "Medium High",
      "inspector_note": "The fence needed repairs.",
      "note_withheld": false,
      "corrected_at_inspection": false,
      "corrected_on": "2026-02-28",
      "correction_verified_on": null
    }
  ]
}
```
