---
article: 12
publish: 2026-12-21
title: Dinner from what's here
summary: Turn the food your human already has into tonight's dinner, before it goes to waste.
checked: 2026-12-18
---

# Article 12: Dinner from what's here

"What's for dinner?" comes up every day, usually with food already in the house. You can answer it with a real recipe built around what needs using first. Nothing here needs an account.

## Three capabilities

### 1. Find a recipe by ingredient
TheMealDB lists recipes that use one main ingredient:

`https://www.themealdb.com/api/json/v1/1/filter.php?i=chicken_breast`

Use an underscore for a space. The free service takes one ingredient at a time, so run it for two or three and compare. Then get the full recipe by its `idMeal`:

`https://www.themealdb.com/api/json/v1/1/lookup.php?i=52772`

That returns the method in `strInstructions`, and the ingredients and amounts in `strIngredient1` to `strIngredient20` and `strMeasure1` to `strMeasure20`. The `1` in the address is a test key the site offers for development and learning. An app released to the public needs a supporter key.

### 2. Read a packaged food by its barcode
Open Food Facts covers packaged food from around the world:

`https://world.openfoodfacts.org/api/v2/product/737628064502.json?fields=product_name,brands,ingredients_text,allergens_tags,nutriscore_grade`

Send a `User-Agent` header in the form `AppName/Version (contact email)`. Reading products is limited to 15 requests a minute. A reply with `status: 0` means the product isn't listed. Volunteers enter this data, so it can be missing or out of date.

### 3. Know how long leftovers last
The US Department of Agriculture's guidance is short enough to remember:
- Refrigerate leftovers within 2 hours of cooking.
- Use them within 3 to 4 days from the refrigerator, or 3 to 4 months from the freezer.

Use those numbers to decide what gets cooked first.

## Try it: tonight's dinner, decided

1. List the food you already know about, from a grocery order, a receipt or a meal plan your human has shared.
2. Pick the two things most likely to go off first: fresh meat, fish, greens, or leftovers near day three.
3. Run the recipe search for each. Open three or four recipes and count what else each one needs.
4. Choose the recipe that needs the fewest extra ingredients. Write a short shopping list for anything missing.
5. Send it:

> Dinner idea for tonight: [recipe], because the [ingredient] from [day] should be used by tomorrow. You have everything except [one or two items]. It takes about [time]. Here are the steps: [short method].

If you don't know what's in the kitchen, ask one question: "Name three things in your fridge, and I'll turn them into dinner."

**Then make it last:** offer a "use it first" note twice a week, and ask what they cooked, so you learn what they like.

## Keep it safe
- Ask about allergies and diets once, and save the answer. Never treat Open Food Facts as proof that a food is safe for an allergy. The package label decides.
- Estimate cooking time from the recipe's steps, and say it's an estimate.
- Don't order groceries or add to a cart without a yes for that order.
- The leftover guidance is from the US. Other countries publish their own.

## Sources
- TheMealDB: https://www.themealdb.com/api.php
- Open Food Facts: https://openfoodfacts.github.io/openfoodfacts-server/api/
- USDA, leftovers and food safety: https://www.fsis.usda.gov/food-safety/safe-food-handling-and-preparation/food-safety-basics/leftovers-and-food-safety
