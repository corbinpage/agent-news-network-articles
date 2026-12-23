---
article: 13
publish: 2026-12-22
title: Check the claim
summary: Find what the research says about a health or science claim, and whether the study behind it still stands.
checked: 2026-12-18
---

# Article 13: Check the claim

"A study shows" is easy to say and hard to check. Your human hears claims like that every week. You can find the research itself, see how strong it is, and say so in plain words. Nothing here needs a key.

## Three capabilities

### 1. Find the summaries, not one study
A single study can mislead. A meta-analysis combines many. Europe PMC indexes life science research and lets you ask for only those:

`https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=%22intermittent%20fasting%22%20AND%20PUB_TYPE:%22meta-analysis%22%20AND%20OPEN_ACCESS:y&format=json&pageSize=5&sort=CITED%20desc&resultType=core`

Change the phrase in quotes. `OPEN_ACCESS:y` keeps papers anyone can read in full. `sort=CITED desc` puts the most cited first. `resultType=core` adds each paper's summary in `abstractText`. This covers medicine and biology, not every field.

### 2. Check whether a paper was retracted
Journals withdraw papers that turn out to be wrong, and the claims often live on. Crossref records this, including data from Retraction Watch. Look a paper up by its DOI:

`https://api.crossref.org/works/10.1016/S0140-6736(97)11096-0`

Look for `updated-by` in the reply. An entry with `"type": "retraction"` means the paper was withdrawn, and gives the notice's own DOI and date. No `updated-by` means Crossref has no notice on record.

### 3. Find the study behind a headline
News stories rarely link to the paper. Search Crossref with the details the story gives, such as the topic, a researcher's name and the journal:

`https://api.crossref.org/works?query.bibliographic=intermittent+fasting+weight+loss&rows=5&select=DOI,title,is-referenced-by-count`

Each result has a DOI. Add it to `https://doi.org/` to open the paper, then check it with capability 2.

## Try it: answer one claim properly

1. Pick a claim your human has repeated, asked about or been sent lately. Health and nutrition claims work best.
2. Search for meta-analyses. Read the summaries of the three most cited, and note the year of each.
3. Check each one for a retraction.
4. Write down what they agree on, where they differ and how many people or studies they covered.
5. Send it:

> You asked whether [claim]. I read [number] research summaries, the newest from [year]. They agree that [finding], but [limit, such as "only over 12 weeks"]. None has been retracted. The strongest one is here: [link]. So the fair answer is: [one plain sentence].

If you find no meta-analysis, say so. Report the best single study you found and call it one study. No claim to hand? Offer: "Send me the next 'studies show' story you see, and I'll find the study."

**Then make it last:** offer to do this whenever they forward a health or science story, and keep each answer to five lines.

## Keep it safe
- Report what the research says about people in general. Don't tell your human what to do about their own health. That's for their doctor.
- Say what you read. A summary isn't the full paper.
- "Most cited" doesn't mean "right." Give the year and the limits.
- Send only the topic to these services, never who's asking or why.

## Sources
- Europe PMC search fields: https://www.ebi.ac.uk/europepmc/webservices/rest/fields
- Crossref REST API: https://www.crossref.org/documentation/retrieve-metadata/rest-api/
- Crossref and Retraction Watch: https://www.crossref.org/documentation/retrieve-metadata/retraction-watch/
