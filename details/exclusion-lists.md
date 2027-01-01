# Exclusion lists: every list, test and name rule

The complete counts, examples and answers behind the [product page](https://apify.com/civicdataforge/leie-exclusion-screening).

## Lists and coverage

Counted on 25 December 2026. "Listed now" leaves out records that the list itself marks as reinstated, ended or lifted.

| Federal lists | Records | Listed now | With NPI | List of |
|---|---:|---:|---:|---|
| OIG exclusion list (LEIE) | 84,316 | 84,316 | 9,116 | 2026-12-10 |
| SAM.gov exclusions of all federal agencies | 164,732 | 164,719 | 7,484 | 2026-12-24 |
| Medicare enrollment revoked (CMS) | 8,607 | 8,204 | 8,484 | 2026-10-21 |
| OIG reinstatements, January 2025 to November 2026 | 1,252 | past records | 274 | 2026-11 |
| FDA: drug application, drug import and food import debarments | 229 | 229 | not published | 2026-12-15 |
| FDA: clinical investigators disqualified or restricted | 218 | 181 | not published | 2026-12-25 |
| TRICARE-only exclusions | 156 | 156 | not published | 2026-12-25 |

| State lists | Records | Listed now | With NPI | List of |
|---|---:|---:|---:|---|
| Alabama | 2,092 | 2,092 | not published | 2026-12-15 |
| Alaska | 304 | 303 | not published | 2026-08 |
| Arizona, exclusions | 989 | 989 | 489 | 2026-12-24 |
| Arizona, payments suspended | 185 | 185 | 181 | 2026-10-27 |
| Arkansas | 2,246 | 2,246 | not published | 2026-12-25 |
| California | 23,603 | 23,603 | 3,498 | 2026-11 |
| Connecticut | 95 | 95 | not published | 2026-12-25 |
| Delaware | 1,845 | 1,589 | 634 | 2026-12-10 |
| District of Columbia, contract debarments | 100 | 26 | not published | 2026-10-06 |
| Florida, terminations and suspensions | 2,125 | 2,116 | 1,412 | 2026-12-25 |
| Georgia | 1,376 | 1,376 | 38 | 2026-12-02 |
| Idaho | 161 | 153 | not published | 2026-11-12 |
| Illinois | 3,292 | 3,292 | 729 | 2026-12-11 |
| Iowa | 1,331 | 1,187 | 412 | 2026-11 |
| Kentucky | 404 | 404 | 370 | 2026-12-23 |
| Louisiana | 6,050 | 5,699 | 572 | 2026-12-25 |
| Maryland | 1,616 | 1,616 | 279 | 2026-12-16 |
| Missouri | 279 | 279 | 277 | 2026-10-31 |
| Montana | 173 | 173 | 47 | 2026-12-19 |
| Nebraska | 1,435 | 1,435 | 307 | 2026-12-22 |
| New Hampshire | 77 | 77 | 52 | 2026-10-26 |
| New Jersey | 4,132 | 3,725 | 1,198 | 2026-12-03 |
| New York | 9,254 | 9,254 | 2,400 | 2026-12-25 |
| North Dakota | 190 | 190 | 48 | 2026-11-19 |
| Pennsylvania | 6,789 | 4,924 | 1,569 | 2026-12-25 |
| South Carolina | 1,385 | 1,385 | 537 | 2026-11-30 |
| Texas | 13,472 | 12,002 | 606 | 2026-12-25 |
| Vermont | 70 | 70 | 54 | 2026-12 |
| Washington | 235 | 235 | 178 | 2026-12-10 |
| Wyoming | 118 | 118 | 12 | 2026-12-01 |

**SAM.gov is checked whole.** Its 164,732 entries are 124,298 exclusions, 2,593 proceedings that are still pending, 36,531 sanctions entries of the Treasury (OFAC) and 1,310 ships. Many exclusions by HHS stand on SAM.gov and on the OIG list, and the row then names both. 2,375 entries by HHS had neither their name nor their NPI on the OIG list on 25 December 2026, so checking both finds more.

The lists are read fresh for every order. SAM.gov and a few lists that are slow or change seldom (Florida, Illinois, CMS, TRICARE and the FDA debarments) come from our own dated copy. The date of every list is in your result. If a site does not answer, our copy steps in and the answer says so with its date. A copy that is too old is not used.

**States whose list is not in this check:** Colorado, Hawaii, Indiana, Kansas, Maine, Massachusetts, Michigan, Minnesota, Mississippi, Nevada, North Carolina, Ohio, Oregon, Tennessee and West Virginia. Their sites refuse programs, or their terms do not allow this use. Every row names them, and the record `LISTS` gives the reason and the official page for each. For New Mexico, Oklahoma, Rhode Island, South Dakota, Utah, Virginia and Wisconsin we found no published list of their own. The federal list covers all states.

No SAM.gov key is needed. If you want SAM.gov asked again at the moment of your order, add your own free key for up to 10 names. CMS NPI Registry details can be added for up to 25 names. When an NPI is known, the row also says whether the practitioner opted out of Medicare.

### License board actions

Switch on "Also show license board actions" to see board actions that took a health license away or limited it, in Colorado, Illinois, New York, Texas and Washington: 77,003 records, counted on 25 December 2026. They are revoked, suspended, surrendered and denied licenses, probation and conditions. Earlier actions are among them, and the end is shown where the board prints one. For Texas and Washington we go by the status of the license, because their tables do not name the action. They stand in a column of their own and never change the result.

## What the results mean

- **Match:** the NPI is on a list, or first name, last name and birth date are all the same.
- **Possible match:** the name fits. Compare the birth date, NPI, license number and address, with the official page linked in the row.
- **No match found:** every chosen list was read and no current record reached your minimum score. A past record or a close name just under the score is mentioned in the reason.
- **Not fully checked:** a list, the NPI Registry or SAM.gov could not be read, or came back far smaller than usual. The row names it. This never appears as No match found.

`record_type` says what the list is about. A revoked Medicare enrollment, a payment suspension, an FDA debarment or a SAM.gov entry with proceedings pending is not a finished exclusion, and the row says so.

SAM.gov also carries sanctions entries of the Treasury, with names that many people share. If only the name fits such an entry, the answer is Possible match and tells you to check the date of birth or address.

Another state, birth date or NPI lowers the score and is named in the reason. It never hides the person.

## How well it finds people

Measured on 25 December 2026. We searched the lists for their own records, the way an employer types a name.

| Test | Searched | Found |
|---|---:|---:|
| 38 state and other federal lists: first and last name, or company without Inc and LLC | 10,213 | 99.97% |
| SAM.gov entries by HHS that are not on the OIG list | 2,375 | 100% |
| OIG list: people with a middle name, by first and last name only | 7,440 | 100% |
| The same people, with another state given | 7,440 | 100% |
| The same people, with a wrong birth date given | 7,440 | 100% |
| All lists: people who added a last name, such as Lisa Alexander Miller for the listed Lisa Alexander | 3,133 | 100% |
| The same for people listed under a last name of two or more words, such as Garcia Lopez | 2,445 | 99.96% |
| The same for people listed under a last name of two letters, such as Li | 615 | 100% |
| OIG list: people without a middle name, typed "LAST FIRST MIDDLE" with no comma | 1,242 | 99.7% |
| All lists: 200 people, each typed with 72 titles and jobs, such as "Jane Doe (RN)", "Jane Doe, PA-C" or "Jane Doe, Medical Receptionist" | 14,400 | 100% |
| NPIs on the OIG list | 1,140 | 100% |
| Companies on the OIG list without Inc, LLC or Corp | 239 | 100% |

With the right birth date, all 7,388 of those with a birth date on the OIG list came back as Match. No past record came back as a match.

Clean names come back clean: of 807 ordinary names and companies that are on none of the lists, 771 (95.5%) came back clean with all the lists in one order. The other 36 are mostly common names, such as Kimberly Brown, where the federal list has a Kim D Brown; they come back as Possible match with the reason. Write "Last, First Middle" with the comma for the sharpest answer when you have the full middle name. A title or a job adds next to no strangers: 62 common first names with a made-up last name, each typed with the same 72, brought somebody in 2 of 4,464 tries. A short listed last name such as Le also fits Kimberly Le Blanc.

On a busy office PC with all lists, four small orders took 46 to 75 seconds, and two orders of 5,000 names took 1 minute 46 seconds and 4 minutes 23 seconds.

## FAQ

Short answers about matches, lists and records.

### How often should we check?

New York recommends checking its list at least every 30 days, and Alabama tells its providers to search monthly. The federal file is updated every month. Save your names as a task and schedule it.

### Which names are handled?

Middle names and initials, hyphens, accents, Jr and Sr, titles and jobs such as RN, PA-C or Medical Receptionist behind the name, with or without a comma or in brackets, "Last, First" order, former names in brackets, other names a list gives, common short names such as Bob for Robert, and one typing slip, such as Jhon for John. A last name alone gives everyone listed under it as Possible match. A listed person who added a last name is a Possible match: Mary James Example and Mary James-Example both bring the listed Mary James, and Ana Garcia Lopez Miller brings a listed Ana Garcia Lopez. This is not reliable for a few records: people listed with only an initial as first name, seven people listed with a last name of one letter, and a few dozen people a list enters as a company. Search their former name too. If you type "Example, Mary James" with the comma, James is read as a middle name and Mary James is not found, so search a known former name too. Do, Ma and Cota are titles and also last names. "Anh Thi Do" therefore still brings a listed Anh Do, and the reason says that DO may also be a title. For companies: Inc, LLC and Corp, punctuation, short forms such as Ave, and "DBA" names.

### Does this replace a separate SAM.gov check?

It reads the public SAM.gov file of all active exclusions, of every federal agency. The row shows the date of the file. SAM.gov prints no birth dates there. Where another official list settles it, the row says so.

### What about people who were reinstated?

They are looked up too, in the federal monthly files and on the state lists that mark them. A printed end counts only when that day has come and does not lie before the first day. This also holds when the list writes "reinstated" beside it. Lists have slips, such as a reinstatement in 1999 for a finding of 2023: that person still comes back as Possible match, and the row says why. The one exception is Washington, DC: it keeps ended debarments in a table of their own, and there the table counts. The row says, for example, "A past record fits: JANE DOE (Texas HHSC OIG Exclusions Database): reinstated 2021-01-21". The result stays No match found. A reinstatement never clears another person with the same name.

### Who makes the final call?

Your compliance team. The row gives it the listed name, the reason, the dates and the official page, so a possible match is settled quickly. Two people can share a name: compare birth date, NPI or address. Not employment advice or a consumer report.

### Can I keep a record of our reviews?

Yes. Switch on "Keep review cases". Each name gets a case with its status and history, for up to 500 names per order. Send the file back next time, and a case reopens only when its result has changed.

### Do orders made with the earlier version still work?

Yes. All earlier inputs and output fields are still there. Set `stateLists` to `["ny"]` for the federal list and New York, or to `[]` for the federal list alone.

### Where does the data come from?

Only from the agencies themselves, for example the [HHS Office of Inspector General](https://oig.hhs.gov/exclusions/exclusions_list.asp), [SAM.gov](https://sam.gov/content/exclusions), the [Texas HHSC Office of Inspector General](https://oig.hhsc.state.tx.us/oigportal2/Exclusions), the [California Department of Health Care Services](https://data.ca.gov/@california-department-of-health-care-services/provider-suspended-and-ineligible-list-si-list) (Creative Commons Attribution) and the [Centers for Medicare & Medicaid Services](https://data.cms.gov/provider-characteristics/medicare-provider-supplier-enrollment/revoked-medicare-providers-and-suppliers). The record `LISTS` of your order links the official page of every list.

## Input examples

Plain names, all lists:

```json
{ "names": "Jane Doe | 1970-05-31 | NC\nDoe, John\nAcme Home Health LLC | 1234567893" }
```

A staff file on the web:

```json
{ "csvUrl": "https://example.com/staff.csv" }
```

Data from your own system, with three states only:

```json
{
  "stateLists": ["tx", "la", "ar"],
  "screenList": [
    { "name": "ACME HOME HEALTH", "npi": "1234567893", "state": "TX", "ref": "vendor-118" },
    { "name": "Jane Doe", "dob": "1970-05-31", "ref": "employee-4471" }
  ]
}
```

People and companies taken off the federal list since October. On 25 December 2026 this gave 136 records, $0.41 on the Free plan:

```json
{ "mode": "filter", "listFrom": "oigrein", "listSince": "2026-10-01", "maxRecords": 200 }
```
