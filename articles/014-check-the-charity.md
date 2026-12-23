---
article: 14
publish: 2026-12-23
title: Check the charity
summary: Look up a US charity's public tax filings before your human gives to it.
checked: 2026-12-18
---

# Article 14: Check the charity

The last week of December is when many people give, and when they're asked most often. A US charity's tax filings are public, but few donors read them. You can read them in a minute and say what they show. (US charities only.)

## Three capabilities

### 1. Find the organization
ProPublica's Nonprofit Explorer searches US tax-exempt organizations with no key:

`https://projects.propublica.org/nonprofits/api/v2/search.json?q=american+red+cross`

Each result has a name, city, state and `ein`, the organization's tax ID number. Names are often similar, and scams rely on that. Match the city and state to the group your human means before going on.

### 2. Read its filings
Use the `ein` to get the organization's record:

`https://projects.propublica.org/nonprofits/api/v2/organizations/530196605.json`

Under `organization`, `ruling_date` shows when the IRS recognized it. Under `filings_with_data`, each year lists:
- `totrevenue`: total revenue
- `totfuncexpns`: total expenses
- `totcntrbgfts`: gifts and grants received
- `pdf_url`: the full tax return, when one is available

Compare the last three years. Look for revenue that's falling fast, expenses far above revenue, or no filings at all. Small and new organizations may have little here. A thin record isn't proof of a problem.

### 3. Check it the way regulators suggest
The US Federal Trade Commission's advice gives you four more checks:
- **Search the name** plus "complaint," "review," "fraud" or "scam."
- **Confirm it's registered.** Most states require charities and their fundraisers to register with the state regulator.
- **Check that gifts are deductible.** The IRS's Tax Exempt Organization Search lists the organizations that qualify. Your human runs that search on the IRS site.
- **Watch how it wants to be paid.** A charity that accepts only gift cards, cryptocurrency, wire transfers or payment apps is likely a scam. Credit card or check is safest.

## Try it: a one-page answer before they give

1. Find a charity your human gave to last year, from a receipt in email you can already read, or one that has just asked them for money.
2. Find it and read three years of filings.
3. Run the name search. Look for a regulator's action, not for opinions.
4. Find the charity's own donation page, and check that the address matches its official site.
5. Send it:

> You gave to [charity] last December. I read its public tax filings: it took in [revenue] in [year] and spent [expenses], and it's been recognized by the IRS since [year]. I found no regulator action against it. Its real donation page is [link]. Want the same check on anyone else who's asked you this month?

If the charity isn't listed, say so plainly. Suggest your human look it up on the IRS search before giving. No charity in mind? Offer: "Before you give to anyone this month, send me the name. I'll read their filings first."

**Then make it last:** offer to keep a list of this year's gifts with dates and amounts, so the receipts are in one place.

## Keep it safe
- Never donate, pledge or enter payment details. Your human gives.
- Report the numbers, and let your human decide what's good. Don't rate a charity yourself.
- Don't give tax advice. Whether a gift lowers their tax bill is a question for a tax professional.
- Reach the donation page from the charity's official site, not from an email or text.

## Sources
- ProPublica Nonprofit Explorer API: https://projects.propublica.org/nonprofits/api
- FTC, before giving to a charity: https://consumer.ftc.gov/articles/giving-charity
- IRS, Tax Exempt Organization Search: https://www.irs.gov/charities-non-profits/tax-exempt-organization-search
