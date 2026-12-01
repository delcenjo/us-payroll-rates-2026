# U.S. payroll rates, 2026

Three small datasets compiled from official government sources by [PaycheckGauge](https://paycheckgauge.com). Each one is available as CSV and JSON.

| File | Rows | What it contains |
|---|---|---|
| `data/state-unemployment-tax-2026` | 51 | Taxable wage base, lowest and highest employer rates, and new-employer rate for every state and D.C. |
| `data/state-bonus-withholding-2026` | 51 | How state income tax is withheld from a bonus paid separately from regular wages, for the states checked so far |
| `data/city-minimum-wages-2026-2027` | 5 | Minimum wage in Seattle, Denver, Chicago, Minneapolis and the Portland metro area, with the next rate where it has been announced |

## What is and isn't included

- **Unemployment tax:** from the U.S. Department of Labor's *Significant Provisions of State Unemployment Insurance Laws* (July 2026). `new_employer_basis` is `industry_average` in the seven states where the document gives an industry average instead of a single rate, so `new_employer_rate_pct` is empty. State surcharges and separate employer funds are not included. `notes` lists the higher wage base that applies to some employers in Michigan, Nebraska and Rhode Island.
- **Bonus withholding:** 15 states have been checked against their own withholding documents: 12 have a flat rate, two have none and Maryland's depends on the county. Nine states have no income tax on wages. **The other 27 rows (26 states and D.C.) are marked `not_verified` and left blank.** Many flat rates are optional for the employer; see `how_it_works`.
- **City minimum wages:** this is not a complete list of U.S. local minimum wages. Each rate links to the city's page or, for the Portland metro area, to Oregon's.

## Last checked

- Unemployment tax and city minimum wages: November 17, 2026.
- Bonus withholding documents: November 30, 2026. The California, Illinois and New Jersey rules were added to the site in November 2026 and were not checked again on that date.

Rates change. Check the linked source before relying on a figure. This is not tax or legal advice. Corrections are welcome, with a link to an official source.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit **PaycheckGauge** with a link to https://paycheckgauge.com.

Related calculators: [payroll tax](https://paycheckgauge.com/payroll-tax-calculator/), [bonus tax](https://paycheckgauge.com/bonus-tax-calculator/) and [minimum wage by state](https://paycheckgauge.com/minimum-wage-by-state/).
