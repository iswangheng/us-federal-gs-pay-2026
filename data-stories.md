# Three data stories you can quote (2026 GS tables)

Every number below is computed from `gs-pay-2026.csv` in this folder, which is OPM's 2026 General Schedule workbook. Percentages are against the Rest of the U.S. table, which itself carries a 17.06% locality rate, so they are not "distance from the national base".

## 1. The same GS-13 job pays $26,623 more in San Francisco than in the Rest of the U.S.

- San Francisco (San Jose-San Francisco-Oakland): GS-13 step 1 = **$133,060**
- Rest of the U.S.: GS-13 step 1 = **$106,437**
- Difference: **$26,623**, +25.0%
- San Francisco's rate is **46.34%**, the highest of the 58 areas; Rest of the U.S. is **17.06%**

Quotable: *"In 2026 a GS-13 step 1 pays $133,060 in San Francisco and $106,437 in the Rest of the U.S., a $26,623 gap for identical work."*

## 2. Washington, DC is not the best-paying locality, and the gap is smaller than people guess

- DC (Washington-Baltimore-Arlington): GS-13 step 1 = **$121,785**, rate **33.94%**
- Rest of the U.S.: **$106,437**
- Difference: **$15,348**, +14.4%
- Houston (35.00%) and Los Angeles (36.47%) both pay more at the same grade and step

Quotable: *"DC's 33.94% locality rate puts a GS-13 step 1 at $121,785, $15,348 above the Rest of the U.S. but below Houston and Los Angeles."*

## 3. A new SES member can earn less than a San Francisco GS-15 step 1

- San Francisco GS-15 step 1 = **$184,950**
- 2026 SES floor (120% of GS-15 step 1 on the base table) = **$151,661**
- Difference: **$33,289**
- SES pay is set by the agency within a certified range, so the floor is a floor, not an offer

Quotable: *"The 2026 SES pay floor is $151,661, $33,289 below a San Francisco GS-15 step 1, so a promotion into the SES can cost money in the most expensive locality."*

Source for the SES floor: 5 CFR part 534 and the SES page at `/tools/ses-pay/`; it is not in the GS workbook.

## Bonus: where the $197,200 cap bites

97 of the 8,700 locality cells (1.1%) sit at the 2026 cap. 95 are GS-15 steps; the only GS-14 cells at the cap are San Francisco steps 9 and 10. San Francisco GS-15 reaches the cap at **step 3**, New York at **step 5**, DC and Houston at **step 6**.

Quotable: *"In San Francisco a GS-15 hits the $197,200 cap at step 3, so steps 4 to 10 are worth $0 in salary."*

## How to check these yourself

```bash
# GS-13 step 1, every area, highest first
python3 -c "import csv;r=[x for x in csv.DictReader(open('gs-pay-2026.csv')) if x['grade']=='13' and x['step']=='1'];r.sort(key=lambda x:-int(x['annual_usd']));[print(x['locality_code'],x['locality_name'],x['annual_usd']) for x in r[:5]]"

# every capped cell
python3 -c "import csv;print(sum(1 for x in csv.DictReader(open('gs-pay-2026.csv')) if x['annual_usd']=='197200'))"
```
