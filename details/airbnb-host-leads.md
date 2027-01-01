# Airbnb host leads: every list, count and date

The complete counts, examples and answers behind the [product page](https://apify.com/civicdataforge/str-permit-registry).

## What you get

**Airbnb host leads, counted on December 28, 2026:** 86,189 owners and managers of short-term rentals, 64,537 with a phone and 45,805 with an email. Tick a box to add 141,671 long-term landlords (138,650 with a mailing address, 19,318 with a phone) and 25,617 rental and property management companies (23,368 with an email).

Lists that print permit dates, expiry dates and mailing addresses fill those columns too. What a list does not print stays empty.

Each row is one owner or manager:

- **Who**: name, company, and whose contact it is (owner, license holder, host, manager, agent, local contact, rental office and so on)
- **How to reach them**: phone, email, mailing address. `email_from` says where the email stands: on the official list, on the company's own website, or in an open business directory. A directory email counts only when the entry shows the host's own phone, the company's exact name in the same town, or the rental's own address. `email_page` links the page where there is one
- **What they run**: how many rentals they have and in which cities, plus one rental address
- **Which kind**: short-term rental, long-term rental, rental company, or hotel or other lodging
- **Permit**: status, number, permit date, first permit date, expiry date
- **The home**: bedrooms, maximum guests, units and map point, where the official list prints them (table below)
- **Listing**: the Airbnb or Vrbo number or link, where the official list prints it (Door County, WI and Cook County, MN)
- **Where it comes from**: the official list, a link to it, the day it was last changed, and the publisher's own record in `raw`, without the emergency contact when the row is about somebody else

Every run also writes these files:

- `LEADS.xlsx`: an Excel file with every row, a sheet for mail merge and a sheet that explains the columns (up to 60,000 rows)
- `LEADS-READY.csv`: every row, for any program
- `MAIL-MERGE.csv`: the hosts with a mailing address, with first name, last name, full name, company, street, city, state and ZIP. First and last name are filled where the official list keeps them apart; the full name is there for every person
- `REPORT.html`: a clean call sheet to search, print or save as PDF

## How to use it

1. Leave **Host leads** selected at the top.
2. Type your **Cities or counties**, one per line, or pick **States**.
3. Choose the **Kind of rental**: short-term, long-term, companies, or several of them.
4. Choose what each row **Must have**: an email, a phone, both, or any contact.
5. Add filters if you want them: new permits in the last days, at least this many rentals, bedrooms or guests, owners who live out of state, companies or people, hosts who still wait for their permit.
6. Leave out hosts you already have (see below), if you want.
7. Set **Maximum rows** and press **Start**.

### Hosts you already have

You never have to pay twice for a host.

- **Leave out contacts I already have**: paste emails, phones, permit numbers or addresses, one per line, in any format. For an address give the street, the unit and the city or ZIP. A permit number that stands on two lists needs its city, like `2081, Ruidoso, NM`. Lines that could not be used are named at the end.
- **Only hosts I have not received before**: tick it from your first order on, and later orders bring only new hosts. The memory is kept in your own Apify account as codes, with no names, phones or emails, until you delete it. Give each client or campaign its own **Saved name**. If an order is stopped in the middle, the next one with that name gives you the last part again, free, as `LAST-BATCH.csv`. Two orders with the same saved name never overlap: the second waits up to three minutes and then stops without charge.

Hosts that are left out are not charged, the order is filled with others, and the last message says how many were left out.

An order for several places is shared evenly between them, newest permits first. If a site is down, you get the rest and the message names the one that is missing.

## Coverage

Counted on December 28, 2026 (long-term rentals and companies on December 24 and 25): contacts with a current permit or registration, one row per owner or manager. Someone who stands on two lists is counted once.

### Short-term rentals

This is what you get unless you ask for more.

| Place | Contacts | With email | With phone | With mailing address |
|---|---|---|---|---|
| Florida, statewide | 35,142 | 28,316 | 29,414 | 33,966 |
| Wisconsin, statewide (lodging licenses) | 9,213 | 9,124 | 8,152 | 23 |
| Ocean City, MD | 7,137 | 217 | 7,014 | 7,120 |
| San Diego, CA | 5,626 | 237 | 5,626 | 1 |
| Nashville, TN | 4,543 | 20 | 4 | 4,542 |
| Texas, statewide | 3,307 | 291 | 3 | 3,307 |
| San Bernardino County, CA | 3,271 | 176 | 3,271 | 1 |
| San Francisco, CA (hotel tax register) | 2,207 | 7 |  | 2,207 |
| New Orleans, LA | 1,501 | 1,497 | 1,496 | 4 |
| Door County, WI | 1,241 | 493 | 1,241 | 3 |
| Summit County, UT | 1,203 | 566 | 565 | 1,160 |
| Corpus Christi, TX | 1,135 |  | 1,047 | 436 |
| Bend, OR | 1,116 | 6 |  | 1,116 |
| Minneapolis, MN | 945 | 907 | 771 | 942 |
| Louisville, KY | 765 | 749 | 755 | 3 |
| Steamboat Springs, CO | 746 | 45 | 405 | 344 |
| Virginia Beach, VA | 588 | 6 |  | 588 |
| Philadelphia, PA | 579 |  |  | 579 |
| Sacramento, CA (business tax) | 530 | 17 | 530 | 5 |
| Tillamook County, OR | 504 | 468 | 502 | 1 |
| Green Bay, WI | 473 | 467 | 262 | 332 |
| Washington, DC | 398 |  |  | 398 |
| Key West, FL | 348 | 189 | 213 | 282 |
| Cook County, MN | 332 | 332 | 332 | 184 |
| Sacramento, CA | 269 | 14 | 269 |  |
| Los Angeles, CA (business register) | 265 | 1 |  | 265 |
| Saugatuck, MI | 260 | 260 | 260 | 1 |
| Indian Rocks Beach, FL | 237 | 31 | 237 |  |
| Newport, OR | 235 | 226 | 235 |  |
| Deerfield Beach, FL | 205 | 196 | 203 | 195 |
| Clear Creek County, CO | 185 | 172 | 185 |  |
| Warren County, VA | 176 | 20 | 176 |  |
| Ventura, CA | 160 | 160 | 159 |  |
| Lauderdale-By-The-Sea, FL | 123 | 120 | 122 | 97 |
| Orlando, FL | 118 | 94 | 94 | 97 |
| Norfolk, VA | 116 | 7 | 116 |  |
| Covington, KY | 115 | 115 | 115 | 102 |
| Alpine, TX | 111 |  | 111 |  |
| Ruidoso, NM | 100 | 98 | 98 |  |
| Gearhart, OR | 93 | 6 | 93 |  |
| Long Lake Township, MI | 90 | 13 | 90 |  |
| Avalon, CA | 83 | 6 | 83 |  |
| Lake County, MN | 66 | 1 |  | 66 |
| Los Angeles County, CA | 58 |  | 58 |  |
| Placentia, CA | 56 | 1 | 56 |  |
| Suttons Bay, MI | 44 |  |  | 44 |
| Missouri, statewide (lodging licenses) | 31 | 23 | 31 |  |
| Grand Beach, MI | 26 | 26 | 26 |  |
| St. Helena, CA | 23 | 23 | 23 |  |
| Durango, CO | 22 | 18 | 22 | 1 |
| Michiana, MI | 21 | 21 | 21 |  |
| Redington Beach, FL | 17 | 3 | 17 | 2 |
| Trinidad, CA | 16 | 2 | 16 |  |
| Fairplay, CO | 9 | 9 | 9 |  |
| Northampton, MA | 9 | 9 | 9 | 9 |
| **All** | **86,189** | **45,805** | **64,537** | **58,423** |

3,581 of these hosts have five rentals or more, and 18,806 have a mailing address in another state.

### What the lists say about the home

Out of 86,548 short-term rows, counted on December 25, 2026. Everything comes from the official list. We work out no map points and read no booking site.

| Column | Rows filled | Where it comes from |
|---|---|---|
| `bedrooms` | 3,063 | New Orleans, Bend, Clear Creek County, Norfolk, Ruidoso, Grand Beach, Michiana, Fairplay |
| `max_guests` | 7,163 | San Bernardino County, New Orleans, Bend, Tillamook County, Saugatuck, Clear Creek County, Norfolk, Gearhart, Long Lake Township, Michiana, Fairplay |
| `units` | 37,659 | Florida, Door County, Minneapolis, Northampton |
| `latitude`, `longitude` | 30,292 | Ocean City, San Diego, Nashville, San Bernardino County, San Francisco, New Orleans, Summit County and 20 more |
| `listing` | 1,438 | Door County, Cook County |
| `rental_type` | 86,548 | every list |
| `permit_date` | 28,465 | lists that print the day of the permit |
| `expires` | 56,899 | lists that print the end date |
| `first_name`, `last_name` | 16,831 | lists that keep the two apart |

Bedrooms and guests are what the permit or the list says, in New Orleans the most the permit allows. Units are the homes or rooms under one license.

### Long-term rentals

Landlords, apartment owners and rental offices. Tick **Long-term rentals** under **Kind of rental**.

| Place | Contacts | With email | With phone | With mailing address |
|---|---|---|---|---|
| New York City, NY (landlords) | 82,833 | 1 | 1 | 82,833 |
| Washington, DC (landlords) | 29,215 |  |  | 29,215 |
| Minneapolis, MN (landlords) | 15,792 | 13,465 | 13,689 | 15,633 |
| Cleveland, OH (landlords) | 5,229 |  | 168 | 5,196 |
| Bloomington, IN (landlords) | 2,301 |  |  | 2,301 |
| San Diego County, CA (apartment and hotel permits) | 1,323 | 1,153 | 1,315 |  |
| Covington, KY | 1,106 | 1,101 | 1,106 | 901 |
| Fayetteville, AR (landlords) | 902 | 902 | 893 | 677 |
| Los Angeles, CA (business register) | 667 |  |  | 667 |
| Sacramento, CA (business tax) | 621 |  | 588 | 166 |
| Oxford, OH (landlords) | 594 | 548 | 589 | 577 |
| Montgomery County, MD (rental offices) | 513 | 192 | 513 |  |
| Faribault, MN (landlords) | 277 | 267 | 277 | 267 |
| Orlando, FL (business tax) | 217 | 41 | 123 | 217 |
| Rockville, MD (apartment buildings) | 46 | 45 | 21 |  |
| Shelbyville, IN (landlords) | 35 |  | 35 |  |
| **All** | **141,671** | **17,715** | **19,318** | **138,650** |

New York City and Cleveland are lists for letters. New York's register names the owner, the officer or the managing agent of each building with a business address, and no phone or email; co-op and condominium buildings are left out. Name a borough to get only that one: Manhattan, the Bronx, Brooklyn, Queens or Staten Island. Cleveland gives a phone only where an agent or a manager put one down. Only finished registrations are counted for Cleveland. Tick **Include expired, delinquent and closed permits** and you also get the owners whose registration is incomplete or closed, with the status on the row.

### Rental and property management companies

Firms whose own entry in a state register or a city tax list says that they rent out or manage homes. Tick **Rental and property management companies**. No single rental is named for them, so the rental columns stay empty. In Connecticut the phone is that of the company's registered agent, and `contact_type` says so. A filing service's or an accountant's email is not given as the company's. When one email serves three or more companies, the row says "contact of several companies" and `owner_names` lists the first five; if none of them stands for that email, the row names no company.

| Register | Contacts | With email | With phone | With mailing address |
|---|---|---|---|---|
| Connecticut, statewide (company register) | 24,972 | 23,086 | 18,432 | 24,207 |
| Virginia, statewide (licensed firms) | 307 | 227 |  | 306 |
| Orlando, FL (business tax) | 105 | 13 | 61 | 104 |
| Los Angeles, CA (business register) | 95 |  |  | 95 |
| Sacramento, CA (business tax) | 63 |  | 62 | 51 |
| West Virginia, statewide (licensed brokers) | 42 | 42 |  | 42 |
| Delaware, statewide (trade names) | 33 |  | 33 | 33 |
| **All** | **25,617** | **23,368** | **18,588** | **24,838** |

### How the counting works

Two entries become one row only when they share an email, a phone and name, or a name and mailing address. Permits past their date that the city has not closed count as current, and `permit_status` says "renewal due". Florida licenses more than 60 days past their date are left out unless you include expired permits; delinquent ones then say "delinquent". Permits whose status the publisher calls incomplete or on hold, or whose end date is no date or lies far off, are left out the same way. Hotels, inns with ten units or more and campgrounds are left out unless you tick them. Lake Pleasant, NY publishes a list by the year, and the one of 2026 to 2027 is not up yet, so its 26 rentals come with expired permits only. The 15 licenses of Hudson, WI ended on September 30, 2026 and come the same way.

## Permit lookup

Choose one of the lookups at the top of the form.

- **Check addresses**: 1 to 25 addresses in one city. Each comes back as found, not found or needs a look, with the official source.
- **Permit records**: every published field for the cities you pick. Names and contacts of people are not passed on for Arizona, Kansas, Nevada and Washington, nor for Breckenridge, Burlington, Carlsbad, College Station, Greensboro, Pearland and Yucca Valley. **Monitor changes** compares a full list with your last run. Permits we see for the first time only because we started to read another list of the same city are counted apart (`newlyRead`), not as new at the city.
- **Compare your own listing data**: match listings you have the right to use with a permit list.

### Places in the permit lookup

<!-- COVERAGE:START (generated by scripts/gen_schema_readme.mjs — do not edit by hand) -->
**198 jurisdictions available for selection (200 sources).** Florida counties are state lodging licenses, not city approvals.

- AR: Little Rock
- AZ: Coconino County, Lake Havasu City, Paradise Valley, Scottsdale, Sedona, Tempe
- CA: Avalon, Big Bear Lake, Carlsbad, Huntington Beach, Indio, Los Angeles County, Marin County, Napa, Placentia, Placer County, Sacramento, San Bernardino County, San Diego, San Luis Obispo County, South Lake Tahoe, St. Helena, Trinidad, Ventura, Yucca Valley
- CO: Boulder County, Boulder, Breckenridge, Clear Creek County, Denver, Durango, Fairplay, Jefferson County, Lake City, Lake County, Ouray County, Snowmass Village, Steamboat Springs, Summit County
- DC: Washington
- FL: Alachua County, Bay County, Bradford County, Brevard County, Broward County, Charlotte County, Citrus County, Clay County, Collier County, Columbia County, Deerfield Beach, DeSoto County, Dixie County, Duval County, Escambia County, Flagler County, Franklin County, Gadsden County, Gilchrist County, Glades County, Gulf County, Hallandale Beach, Hamilton County, Hardee County, Hendry County, Hernando County, Highlands County, Hillsborough County, Holmes County, Indian River County, Indian Rocks Beach, Jackson County, Jefferson County, Key West, Lafayette County, Lake County, Lauderdale-By-The-Sea, Lee County, Leon County, Levy County, Manatee County, Marion County, Martin County, Miami-Dade County, Monroe County, Nassau County, Okaloosa County, Okeechobee County, Orange County, Orlando, Osceola County, Palm Beach County, Pasco County, Pinellas County, Polk County, Putnam County, Redington Beach, Santa Rosa County, Sarasota County, Seminole County, St. Johns County, St. Lucie County, Sumter County, Suwannee County, Taylor County, Union County, Volusia County, Wakulla County, Walton County, Washington County, St. Johns County (county registrations)
- GA: Alpharetta, Athens-Clarke County, Baldwin County, Columbus
- HI: Honolulu, Kauai County, Honolulu (approved NUCs)
- IL: Belleville, Chicago, Fox Lake
- KS: Merriam
- KY: Boone County, Covington, Louisville
- LA: New Orleans, Shreveport
- MA: Cambridge, Northampton
- MD: Ocean City
- ME: Falmouth
- MI: Charlevoix, Ferndale, Grand Beach, Long Lake Township, Michiana, Pentwater, Saugatuck, South Haven, Suttons Bay, Traverse City
- MN: Cook County, Crosslake, Lake County, Minneapolis, Red Wing, Shoreview
- MO: Independence, Kansas City
- NC: Asheville, Greensboro
- NH: Freedom, Jackson
- NM: Albuquerque, Ruidoso
- NV: Clark County, Las Vegas, Mesquite, North Las Vegas
- NY: Lake Pleasant, New York City
- OK: Grove, Stillwater
- OR: Bend, Gearhart, Newport, Rockaway Beach, Tillamook County
- PA: Kennett Square, Philadelphia
- RI: Rhode Island (statewide registrations)
- SD: Deadwood
- TN: Chattanooga, Nashville
- TX: Alpine, Arlington, Austin, Bedford, Belton, Burleson, College Station, Corpus Christi, Houston, Lakeway, New Braunfels, Pearland
- UT: Logan, Millcreek, Summit County, Washington City
- VA: Norfolk, Virginia Beach, Warren County
- VT: Burlington
- WA: Seattle
- WI: Door County, Green Bay, Hudson
- WY: Cody
<!-- COVERAGE:END -->

Denver direct feed: City of Denver Open Data Catalog, [Short Term Rental-Licenses Active or Pending Renewal](https://www.arcgis.com/home/item.html?id=ba0b9ead7684496a95614954750184d7), [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/); fields selected and dates reformatted.

### List dates

Every row carries `source_updated_at` when the publisher gives a date. Good to know about single lists (read on December 24 and 25, 2026):

| List | What to know |
|---|---|
| Florida state licenses; Bloomington, IN (landlords); Door County, WI; Redington Beach, FL | Kept up to date every day. The date of the list is the publisher's, and `last_verified_at` is the time of our last reading |
| Towns that put up a PDF or a web page, such as Durango, CO or St. Helena, CA | Read from the town at the moment of your order. When a town's site does not answer, the page we read there in the last five days stands in: the message of the run says so, and `last_verified_at` is the time of that reading. A town that closes its site to programs is left out and named |
| Tempe, AZ | Last updated December 30, 2025. Many of its licenses have ended since |
| Hallandale Beach, FL | Last updated June 25, 2026. All its licenses ran to September 30, 2026 and come out as expired |
| Mesquite, NV; Lake County, MN; Kennett Square, PA | Last updated November and December 2025 |
| Los Angeles County, CA | Unincorporated areas only, last updated April 1, 2026. Certificates past their date come out as expired |
| Snowmass Village, CO; Northampton, MA | One row per yearly permit, older years included |
| St. Johns County, FL (county registrations) | Only homes the county calls validly registered |
| Rhode Island | The state's own list of active registrations, for every town. Use **Towns** to get only some of them. A state registration does not say that the town allows the rental too |
| Steamboat Springs, CO | The city's list of October 2026, exported September 29, 2026 |
| Traverse City, MI | Vacation home licenses. All of them end on December 31, so after that day they come out as expired until the city puts up the new year |
| Lakeway, TX | The city calls these rentals active although most of the permit dates have passed. Those rows are marked for a look |
| Marin County, CA | From the county's own PDF, "Short Term Rental License Status as of 12.1.2026", linked on its [license status page](https://www.marincounty.gov/departments/cda/planning/long-range-planning-initiatives/short-term-rental-str/what-status-my-str-license). The newest one is dated December 1, 2026; every row gives the date of its list in `source_updated_at`. It gives license number, parcel and status; the address is the county's parcel address |
| Little Rock, AR; Key West, FL; Ruidoso, NM | Last updated August 6, August 5 and August 10, 2026. These are the newest lists they publish |
| Newport, OR; Ferndale, MI | Last updated January 15 and June 5, 2026 |
| Virginia Beach, VA | Short-term rental business licenses, not zoning permits, one row for a property. Homes run by a real estate firm are not on it |
| New Braunfels, TX; Belleville, IL | The city does not say which permits are active, so `status_normalized` is OTHER |
| Ocean City, MD | Short-term classes of the town's rental license file, last changed December 16, 2026. The town explains its codes nowhere: AC is read as active, IN as inactive, VO as void, the rest stays OTHER. No permit dates |
| Tillamook County, OR | The county's registry of October 19, 2026: homes outside the cities. Street names stand there without Street or Avenue |
| Wisconsin, statewide (lodging licenses) | The state's file of December 14, 2026, renewed every three months: homes rented to tourists ("tourist rooming houses") and bed and breakfasts. Licenses for ten homes or more come with the hotels. It has no permit dates, no end dates and no mailing addresses. Milwaukee and Dane counties, with Madison, license their own rentals: the state's list does not include those, and an order for them says so |
| Door County, WI | The Tourism Zone Commission's report of December 9, 2026, put up twice a year. Resorts and inns are on it too. Homes that the Commission marks HOLD are not called active |
| Saugatuck, MI | The city's list of September 28, 2026, put up every three months |
| Kauai County, HI | Homestays and older vacation rentals, updated August 26, 2026. The renewal date is a day without a year, so there is no expiry date |
| Boulder, CO | Rental licenses that allow short stays: short-term rentals and festival lodging |
| Rockaway Beach, OR; Freedom, NH | Lists of September 10 and November 25, 2026 |
| Jackson, NH; Deadwood, SD | Lists of October 8, 2025 and February 2026. Jackson's rows carry no status, because the list is over a year old |
| Lake Pleasant, NY | Registrations of October 2025 to September 2026: they come out as expired until the town puts up the new year |
| Hardee and Union counties, FL | One and two state licenses, all past their date |
| Indian Rocks Beach, FL | The city's registry of December 21, 2026, put up every month. Homes without a registration number are on it too, and they are not called active |
| Avalon, CA | The city's master list of July 16, 2026, with a 24-hour contact. Homes without a business license number are not called active |
| Durango, CO; Michiana, MI | The city's running table of permitted vacation rentals, which carries no date, and the village's list for 2026 |
| Grand Beach, MI; Ouray County, CO | Lists of December 22 and December 14, 2026 |
| Napa, CA; Fairplay, CO; Falmouth, ME | The city's list of fall 2026 (rentals without a host on site only), October 1 and August 4, 2026 |
| Trinidad, CA; St. Helena, CA; Athens-Clarke County, GA; Crosslake, MN | Lists of May 26, April, April 1 and March 26, 2026 |
| Suttons Bay, MI | The village's list for 2027, with the year of renewal and not the day |
| Lake City, CO; Lake County, CO; Pentwater, MI | Lists for the year 2026. Lake County's covers the homes outside the city of Leadville |
| Athens-Clarke County, GA | Homes that were rented before the rules of 2023 and may go on. It is not a list of permits, so there is no status |
| Jefferson County, CO | Permits and applications outside the cities, from the county's own rental map |
| Fox Lake, IL | Special use permits with the day the board approved them. A permit ends when the home is sold, so there is no status |
| Hudson, WI | All 15 licenses ended on September 30, 2026 and come out as expired until the city puts up the new year |
| Fayetteville, AR (landlords) | Host leads only, the city's public search of rental homes, read on December 25, 2026. The city calls the person an emergency contact, and so does `contact_type`, unless it is the owner; `owner_names` gives the owner. No permit numbers and no dates |
| Oxford, OH (landlords) | Host leads only, the city's rental certificates, last changed December 9, 2026. Owner and agent are both on it, each with their own phone and email |
| New York City, NY (landlords); Cleveland, OH (landlords) | Host leads only, read from the city's own open data on every order. Only registrations that run today. For Cleveland, `permit_status` follows the city's own word for each registration |

Every date is written YYYY-MM-DD. A date the city wrote in a way that cannot be read for certain is left as published and marked in `field_notes`. The city's own text is always in `raw`.

When a county's map server stops answering, the run stops asking it, delivers the permits without the fields it would have added, and says so in the final message.

### Credits

- Denver, CO: City of Denver Open Data Catalog, [Short Term Rental-Licenses Active or Pending Renewal](https://www.arcgis.com/home/item.html?id=ba0b9ead7684496a95614954750184d7), [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/); fields selected and dates reformatted.
- Tempe, AZ: [Short Term Rentals](https://www.arcgis.com/home/item.html?id=2899e48b9ad7483cb81e0786c55a5eb7), City of Tempe, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); fields renamed and joined.
- Marin County, CA: County of Marin, Community Development Agency, Short Term Rental License Status as of December 1, 2026.
- Rhode Island: Department of Business Regulation, State of Rhode Island.
- Boulder, CO: [Rental Housing Licenses](https://www.arcgis.com/home/item.html?id=92f70ea894ef47a582bb0d656aa4aa7d), City of Boulder, [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).
- Washington, DC: [Basic Business Licenses](https://opendata.dc.gov/datasets/85bf98d3915f412c8a4de706f2d13513), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); fields renamed.
- Ventura, CA: a product of the City of San Buenaventura, California.
- Connecticut: Business Registry, Connecticut Secretary of the State. San Francisco: Registered Business Locations, City and County of San Francisco.
- Cleveland, OH: [Rental Registrations](https://www.arcgis.com/home/item.html?id=700c7244cd1f4ffa894ae53b2b22dbaa), City of Cleveland, Department of Building and Housing, [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Rows from this list may be shared again on the same terms; the credit is in `raw`.
- New York City, NY (landlords): Department of Housing Preservation and Development, [Multiple Dwelling Registrations](https://data.cityofnewyork.us/d/tesw-yqqr) and [Registration Contacts](https://data.cityofnewyork.us/d/feu5-w2e2), NYC Open Data.
- Virginia Beach, VA: "The data made available here has been modified for use from its original source, which is the City of Virginia Beach. Neither the City of Virginia Beach nor the Office of the Chief Information Officer (CIO) makes any claims as to the completeness, timeliness, accuracy or content of any data contained in this application; makes any representation of any kind, including, but not limited to, warranty of the accuracy or fitness for a particular use; nor are any such warranties to be implied or inferred with respect to the information or data furnished herein. The data is subject to change as modifications and updates are complete. It is understood that the information contained in the web feed is being used at one's own risk."

## FAQ

Short answers about owners, contacts and permits.

### Are these really the owners?

`contact_type` says who it is on every row. San Diego, Newport and St. Helena publish a local contact for some or all homes, Long Lake Township and Indian Rocks Beach an emergency contact; those rows say so, and `owner_names` gives the owner where the list prints it. Avalon and Trinidad name the manager who answers around the clock, Michiana the local agent. Tillamook County calls everybody a contact: owners and managers stand in one column there. When a city lists one email under three or more owners, the row says manager. When three or more license holders give the same phone and post address and none of them holds more than half of the licenses, the row names none of them as the contact: `contact_type` says "contact of several license holders", and `owner_names` begins with the holder of the license on that row. The phone and the post box of a tax filing service are not given as the host's. Owners who share only a phone stay separate rows, and `owners_on_phone` says how many there are: three or more is usually a manager's office.

### Where do the hosts come from?

From official permit lists, so you reach hosts on Airbnb, on Vrbo and on their own sites. Where the official list prints the listing, you get it in `listing`. Florida's emails are the ones the State has on file, as of December 28, 2026. A manager's address is not printed beside each owner. Not affiliated with Airbnb.

### Why do most Texas rows have no phone?

From the State's hotel tax permits, for the whole state, with the owner. They carry no phones or emails; Corpus Christi and Alpine publish phones. Apartments and hotels are left out unless you ask for them.

### Why is my city missing?

Many cities publish no contacts. Arizona, Idaho, Kansas, Montana, Nevada and Washington are left out of host leads because of their public-records laws. The permit lookup still covers the places it has there, without the names and contacts of people. We offer no lists from South Carolina. Some places are left out because of what they say about the use of their data, or because their website turns programs away.

### Can I email and call these people?

You are responsible for following the email, calling and texting rules that apply to you, such as CAN-SPAM and the National Do Not Call Registry. Do not use the data to decide on anyone's credit, insurance, job or housing.

### Does "new permits" include renewals?

In cities that issue a new permit every year, yes. `first_permit_date` shows the earliest permit found for that host. Ocean City, Tillamook County, Door County, Wisconsin's state list and a few others print no permit dates, so their hosts are not in a list of new permits; the message says how many were left out.

## Input examples

New Orleans and Louisville hosts with an email:

```json
{ "outputMode": "host_leads", "hostCities": ["New Orleans, LA", "Louisville, KY"], "hostContact": "email", "maxLeads": 500 }
```

Every short-term host in Ocean City, Maryland with a phone:

```json
{ "outputMode": "host_leads", "hostCities": ["Ocean City, MD"], "hostContact": "phone", "maxLeads": 8000 }
```

Florida managers with 20 rentals or more, with a phone:

```json
{ "outputMode": "host_leads", "hostStates": ["FL"], "hostContact": "phone", "minRentals": 20, "maxLeads": 1000 }
```

Property management companies and landlords registered in Connecticut in the last 90 days, with email and phone:

```json
{ "outputMode": "host_leads", "hostStates": ["CT"], "rentalKinds": ["companies"], "hostContact": "email_and_phone", "newInLastDays": 90, "maxLeads": 500 }
```

New Orleans hosts who have applied and wait for their permit, next to those who have one:

```json
{ "outputMode": "host_leads", "hostCities": ["New Orleans, LA"], "includePendingApplications": true, "hostContact": "email", "maxLeads": 1000 }
```

Homes in New Orleans and Bend with four bedrooms or more, only hosts not received before:

```json
{ "outputMode": "host_leads", "hostCities": ["New Orleans, LA", "Bend, OR"], "hostContact": "any", "minBedrooms": 4, "onlyNewHosts": true, "hostListName": "cleaning offer", "maxLeads": 500 }
```

New Texas hosts from the last 30 days, for a mailing:

```json
{ "outputMode": "host_leads", "hostStates": ["TX"], "hostContact": "any", "newInLastDays": 30, "maxLeads": 200 }
```

## Output

One full row:

```json
{
  "name": "Kiwanda Coastal Properties",
  "company": "Kiwanda Coastal Properties",
  "contact_type": "contact",
  "phone": "(503) 965-7212",
  "email": "rentals@kiwandacoastalproperties.com",
  "second_phone": "(503) 801-4396",
  "second_email": "owners@kiwandacoastalproperties.com",
  "rentals": 93,
  "rental_places": "Pacific City, OR; Tierra Del Mar, OR; Neskowin, OR; Tillamook County, OR",
  "rental_address": "6005 Holly",
  "rental_city": "Tierra Del Mar",
  "rental_county": "Tillamook County",
  "rental_state": "OR",
  "rental_type": "Short Term Rental",
  "rental_use": "short-term rental",
  "permit_status": "active",
  "permit_number": "851-24-000037-STVR",
  "is_company": true,
  "source": "Tillamook County, OR",
  "source_url": "https://www.tillamookcounty.gov/1131/Short-Term-Rental-Online-Registry",
  "source_updated": "2026-10-19"
}
```
