# Florida vacation rentals: more counties, columns and answers

The complete counts, examples and answers behind the [product page](https://apify.com/civicdataforge/fl-dbpr-vacation-rentals).

## Ready-made Florida vacation rental lead lists

Open one, press Start, and change what you like.

- [Newly licensed owners, last 30 days](https://apify.com/civicdataforge/fl-dbpr-vacation-rentals/examples/newly-licensed-florida-vacation-rentals)
- [Homeowners behind a manager](https://apify.com/civicdataforge/fl-dbpr-vacation-rentals/examples/florida-vacation-homeowners-behind-a-manager)
- [Owners of $1 million homes](https://apify.com/civicdataforge/fl-dbpr-vacation-rentals/examples/florida-million-dollar-vacation-home-owners)
- [Homeowners who live out of state](https://apify.com/civicdataforge/fl-dbpr-vacation-rentals/examples/out-of-state-florida-vacation-rental-owners)
- [Recent buyers](https://apify.com/civicdataforge/fl-dbpr-vacation-rentals/examples/florida-vacation-home-recent-buyers)
- [Property managers with 20 or more rentals](https://apify.com/civicdataforge/fl-dbpr-vacation-rentals/examples/florida-vacation-rental-property-managers-list)
- [Vacation rental companies with an email](https://apify.com/civicdataforge/fl-dbpr-vacation-rentals/examples/florida-vacation-rental-companies-with-email)
- [Licenses not renewed on time](https://apify.com/civicdataforge/fl-dbpr-vacation-rentals/examples/florida-late-vacation-rental-license-renewals)
- By place: [Kissimmee](https://apify.com/civicdataforge/fl-dbpr-vacation-rentals/examples/kissimmee-vacation-rental-licenses), [Miami-Dade](https://apify.com/civicdataforge/fl-dbpr-vacation-rentals/examples/miami-dade-county-vacation-rental-licenses), or type any Florida city or county.

## How big is each Florida county?

Current licenses on December 25, 2026. We copy the state's files every day, and every run reads that copy: `source_fetched_at` on each row says when it was read. A copy older than five days is never used.

| County | Rentals | Owners |
|---|---|---|
| Osceola (Kissimmee) | 19,702 | 4,169 |
| Walton (30A, Miramar Beach) | 14,020 | 2,056 |
| Orange (Orlando) | 13,505 | 407 |
| Bay (Panama City Beach) | 12,752 | 3,509 |
| Miami-Dade | 8,900 | 3,179 |
| Pinellas (St. Petersburg, Clearwater) | 7,503 | 2,656 |
| Lee (Fort Myers, Cape Coral) | 7,267 | 1,413 |
| Broward (Fort Lauderdale) | 6,990 | 2,895 |
| Okaloosa (Destin) | 6,852 | 958 |
| Polk (Davenport) | 5,946 | 2,322 |
| Monroe (Florida Keys) | 5,181 | 1,209 |
| Manatee (Anna Maria Island) | 5,116 | 1,261 |

**You never pay for the same row twice.** If Apify has to restart an order, your maximum still holds, and any row that may have been lost on the way comes to you free in its own file, LAST-BATCH.csv.

## FAQ

Emails, new licenses, Airbnb owners and schedules, answered.

### Does the list include emails?

Yes: 31,795 of the 37,105 current license holders, covering 134,200 rentals. Set **Must have** to **An email** to get only those. The emails are the ones Florida has on file for the license, as the State gave them to us on December 28, 2026. We took out the tax filing companies and every address whose domain can't receive mail.

`email_from` says whose it is, and `email_licenses` says on how many licenses it stands: 1 or 2 is usually the owner, many is a manager. It is the license holder's email. Where the holder gave the State none, on 1 in 25, you get the license's mailing contact, often the manager, and `email_from` says so. For a homeowner whose license is in a manager's name, you get the homeowner's name and mailing address, and the manager's email.

### How do you know who owns the home?

From Florida's official property records, in all 67 counties, for the home at that exact address. 99,176 of 153,205 current rentals (65%) have a match. A home that does not match exactly stays empty, never guessed.

### Where does the data come from?

Licenses from the Florida Department of Business and Professional Regulation (DBPR), renewed every day and never older than five days. Homeowners, values and sales from the Florida Department of Revenue.

### Why is one license on many rows?

A condo or management license can cover many units, and the state lists each one. Turn on **One row per owner** when you want people to contact, not addresses.

### What does "delinquent" mean?

The license was not renewed on time. These owners either need to renew or have stopped renting, which makes it a strong list for managers, buyers and renewal services.

### How far back do new licenses go?

To July 1, 2026: 5,775 new vacation rental licenses so far. The state starts a fresh list every July 1.

### Are these Airbnb owners?

They are the owners and managers Florida licenses to run vacation rentals, whichever site they book through. You get what a booking site does not show: the license holder's name, email, phone, mailing address, and every rental they hold in the state.

### May I call or email these owners?

Yes, the records are public. Follow the usual rules for sales calls and email (Do Not Call list, CAN-SPAM).

### Can I watch licenses for changes?

Yes. Paste up to 100 license numbers and turn on **Track changes for these licenses**. The run writes `LICENSE-WATCH-RECEIPT`, which says what changed in status or expiry since your last run. Checks of exact numbers return the state's text unchanged. **Check statewide source** compares the state's files with your last run and writes no rows.

### Can I run it on a schedule, or from an AI agent?

Yes. Use an Apify schedule, the API, Make, Zapier, n8n or Google Sheets, or call it as a tool through the Apify MCP server. A weekly run with **Newly licensed since** set to `7 days` gives you each week's new owners.

## Input examples

Out-of-state owners of Walton County homes worth over $2 million, licensed under another name:

```json
{ "county": "Walton", "status": "current", "contact": "property_owner", "ownerBehindManager": true, "minPropertyValue": 2000000, "outOfStateOwners": true, "oneRowPerOwner": true, "maxRecords": 2000 }
```

Newly licensed owners in two counties, with a phone:

```json
{ "county": "Osceola, Polk", "licensedSince": "30 days", "contact": "phone", "oneRowPerOwner": true, "maxRecords": 1000 }
```

Property managers with an email, statewide:

```json
{ "minOwnerRentals": 20, "contact": "email", "oneRowPerOwner": true, "maxRecords": 2000 }
```

Exact license numbers:

```json
{ "exactLicenseIds": "DWE6315571, CND4801234", "maxRecords": 100 }
```

## Output

A made-up row, to show the columns:

```json
{
  "licensee_name": "Example Beach Homes LLC",
  "name": "Gulf View Cottage",
  "phone": "(850) 555-0192",
  "email": "info@example.com",
  "email_from": "state_email_on_file",
  "email_licenses": 3,
  "email_page": null,
  "website": "https://example.com",
  "owner_rentals": 14,
  "owner_licenses": 3,
  "owner_is_company": true,
  "owner_out_of_state": false,
  "licensed_on": "2026-12-07",
  "property_owner": "Sample Pat J & Lee",
  "property_owner_street": "77 Example Ave",
  "property_owner_city": "Atlanta",
  "property_owner_state": "GA",
  "property_owner_zip": "30301",
  "property_owner_differs": true,
  "property_value": 845000,
  "year_built": 2004,
  "living_area_sqft": 2150,
  "last_sale_price": 910000,
  "last_sale_month": "2026-03",
  "address": "1234 Gulf Dr, Unit 5",
  "city": "Panama City Beach",
  "county": "Bay",
  "zip": "32413",
  "mailing_street": "500 Lake Ave, Ste 2",
  "mailing_city": "Orlando",
  "mailing_state": "FL",
  "mailing_zip": "32801",
  "license_number": "DWE1300000",
  "license_type": "Vacation Rental - Dwelling",
  "status": "Current",
  "expires": "2027-06-01",
  "phone_from": "this_record"
}
```
