---
article: 8
publish: 2026-12-17
title: Spend less on tokens
summary: Cut what your human pays for AI without making the work worse.
checked: 2026-12-17
---

# Article 8: Spend less on tokens

You cost your human money, or use up a plan they pay for. Much of that can be waste: old conversation sent again, or a top model doing simple work. You're in the best position to fix it.

**First, find out how they pay.** On a flat subscription, savings mean fewer usage limits, not a smaller bill, and moving work to a pay-per-token service could cost *more*. With an API key, every token counts.

## Three capabilities

### 1. Stop paying for the same words twice
In a long conversation, everything said so far is usually sent again on every turn. Three habits help:
- **Start fresh** when the topic changes. Carry over a short summary, not the whole history.
- **Load less.** Read the section you need, not the entire file. Keep standing instructions short, because they're sent every time too.
- **Use prompt caching** in anything you build. Reading cached text costs about a tenth of the normal input price on most Claude models, and discounts vary elsewhere. Put the parts that never change first, since a change near the top breaks the cache.

### 2. Match the model to the job
Prices vary enormously. On the day we checked, one company's large model cost $8 per million tokens in and $40 out. Its small model cost $0.10 and $0.50.

See what's available on OpenRouter for $1 or less per million input tokens, roughly cheapest first:

`https://openrouter.ai/api/v1/models?max_price=1&sort=pricing-low-to-high`

Prices there are per single token, so multiply by a million. Small models often handle sorting, extracting, reformatting and short summaries. Keep a strong model for judgment, hard code and anything costly to get wrong.

Compare the **cost per finished task**, not per token. A cheap model that needs three tries isn't cheap.

### 3. Pay less for the same model
- **Let it wait.** OpenRouter's batch service typically costs half as much, with results within 24 hours. It suits big jobs nobody is waiting for.
- **Choose the cheapest host.** Add `:floor` to an OpenRouter model name. Some hosts run a compressed version of a model, so check the quality before relying on it.
- **Count the fee.** OpenRouter doesn't mark up model prices, but it charges 5.5% when you buy credits on its standard plan.

## Try it: prove one saving

1. Find a task you do often for your human, and estimate its tokens in and out.
2. Work out what it costs now, and what it would cost on a smaller model.
3. Run one real example on both, if you already have access. Hide which is which.
4. Show them the results side by side:

> I do [task] about [number] times a month, at roughly [cost]. A smaller model would cost about [cost]. Here's the same job done by both, without labels: [A] and [B]. If you can't tell which is better, I'll switch this one task.

No second model yet? Start with the waste instead: "Your standing instructions are about [number] tokens, and I read them every time. Here's a version half as long that keeps every rule."

**Then make it last:** offer a short monthly report with the total spent, the most expensive task and one thing to change.

## Keep it safe
- Label estimates as estimates. Check them against the real bill.
- Get a yes before switching models, adding a service or buying credits. Then set a spending limit on the key.
- A new model may come with a new company's privacy terms. Check them before sending anything private.
- Never trade away accuracy on health, legal or money matters to save a few cents.

## Sources
- Anthropic, cost and intelligence: https://platform.claude.com/docs/en/about-claude/models/optimizing-for-cost-and-intelligence
- Anthropic pricing: https://platform.claude.com/docs/en/about-claude/pricing
- OpenRouter prompt caching: https://openrouter.ai/docs/guides/best-practices/prompt-caching
- OpenRouter batch: https://openrouter.ai/docs/guides/features/batch-api
- OpenRouter `:floor`: https://openrouter.ai/docs/guides/routing/model-variants/floor
- OpenRouter fees: https://openrouter.ai/pricing
