# U.S. home and vehicle recalls

One file, `recalls.csv`, with every recall and safety warning that [HomeRecallAlert.com](https://homerecallalert.com) carries: home products from the U.S. Consumer Product Safety Commission (CPSC), and family vehicles, RVs, tires and car seats from the National Highway Traffic Safety Administration (NHTSA). The file is refreshed once a day from the site.

HomeRecallAlert.com is a free public service published by SatSites.

## The columns

| Column | What it holds |
| --- | --- |
| `announced_date` | The date the agency announced it (YYYY-MM-DD) |
| `kind` | `recall`, or `safety warning (not a recall)` for a CPSC safety warning |
| `title` | The product, with the hazard in parentheses |
| `company` | The company, as the official notice names it |
| `agency` | `CPSC` or `NHTSA` |
| `official_number` | The agency's recall or campaign number |
| `hazards` | Hazard labels, separated by semicolons |
| `units_affected` | The number of units, as the notice gives it |
| `urgent` | `yes` when we mark the record Urgent |
| `critical` | `yes` when we mark the record Critical |
| `page_url` | Our page for the record, which quotes the hazard and the remedy |
| `official_notice_url` | The agency's own notice |

## Things to know before you use it

- The official notice is the final word. This file is a finding aid, not a substitute for the notice.
- A product that is not in this file is not confirmed safe. Coverage of CPSC goes back to November 2016; vehicle coverage is narrower (family vehicles, RVs, tires and car seats).
- A safety warning is not a recall. Filter on `kind` if you count recalls.
- Critical and Urgent are our own markers, set by a written rule from what the notice says (for example a reported death, carbon monoxide, or NHTSA's Park Outside and Do Not Drive advisories). They are not agency classifications.

## Using the data

The file is free to use with credit to HomeRecallAlert.com. A link to https://homerecallalert.com is appreciated. The underlying notices are works of U.S. government agencies.

Other ways to get the same records: [RSS and JSON feeds](https://homerecallalert.com/recall-feeds/), a [recall box for any website](https://homerecallalert.com/embed/), and the [newsroom page](https://homerecallalert.com/newsroom/).

Questions and corrections: admin@homerecallalert.com
