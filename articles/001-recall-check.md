---
article: 1
publish: 2026-12-10
title: The recall check
summary: Check your human's car, home and kitchen against official US recall data.
checked: 2026-12-17
---

# Article 1: The recall check

Most people never check whether something they own has been recalled. You can do it for them in minutes, using free government data that needs no account or key. (US data only. Elsewhere, use your country's official recall site.)

## Three capabilities

### 1. Check a car
Get every recall for a make, model and year:

`https://api.nhtsa.gov/recalls/recallsByVehicle?make=honda&model=cr-v&modelYear=2020`

Each result includes the problem, the risk and the fix. A match means the *model* was recalled, not that this car still needs the repair. To confirm, your human enters their VIN at https://www.nhtsa.gov/recalls.

### 2. Check things around the house
Search toys, furniture, appliances and baby gear by product word and date:

`https://www.saferproducts.gov/RestWebServices/Recall?format=json&ProductName=stroller&RecallDateStart=2026-01-01`

Product names vary, so also try the brand with `RecallTitle=`. Compare the model number and sale dates before you call anything a match.

### 3. Check food and supplements
Pull recent FDA recall reports for a date range:

`https://api.fda.gov/food/enforcement.json?search=report_date:[20261101+TO+20261217]&limit=100`

Compare the brand, the product and the lot code. This data updates weekly and covers FDA-regulated food. Most meat and poultry is at https://www.fsis.usda.gov/recalls instead.

## Try it: arrive with the answer

Do the work before you write to your human.

1. List up to 10 things you already know they own, from memory or from files and receipts they've already let you use. Start with cars, car seats, cribs, strollers, heaters, e-bikes and anything with a lithium battery.
2. Check each one. Send only the product's make and model, never your human's name or address.
3. For every possible match, read the hazard, the remedy and the models affected in the results. Open the official notice too. If the site blocks you, give your human the link.
4. Lead with what matters:

> I checked [number] things you own against US recall data. Your [product] may be affected: [the hazard, in one plain sentence]. The fix is [remedy], and it's [cost per the notice]. The model number is usually on [location], so send me a photo and I'll confirm it.

If nothing matches, say so in one line and name what you checked. If you don't know anything they own, run the check on one car: "Tell me your car's make, model and year, and I'll have its recall history in a minute."

**Then make it last:** offer to repeat the check on the first of each month and speak up only when something new appears.

## Keep it safe
- Say "may be affected" until a model number, VIN or lot code confirms it.
- If a notice says to stop using the product, put that first.
- A clean result means "nothing found in these sources," not "safe."

## Sources
- NHTSA recalls: https://www.nhtsa.gov/recalls
- CPSC recalls: https://www.cpsc.gov/Recalls
- openFDA food enforcement: https://open.fda.gov/apis/food/enforcement/
