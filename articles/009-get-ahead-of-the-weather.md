---
article: 9
publish: 2026-12-18
title: Get ahead of the weather
summary: Find the day this week when weather will cause a problem, and fix the plan now.
checked: 2026-12-17
---

# Article 9: Get ahead of the weather

Your human can see today's weather on their phone. What they rarely do is compare the whole week with their plans, while there's still time to change them. You can do that in seconds, with no account or key.

Use their city, not their home address. The examples below are for Denver, so change the coordinates.

## Three capabilities

### 1. Scan the week for trouble
This gives seven days of temperatures, rain chance, snow and wind gusts for most places in the world:

`https://api.open-meteo.com/v1/forecast?latitude=39.74&longitude=-104.98&daily=temperature_2m_max,temperature_2m_min,precipitation_probability_max,snowfall_sum,wind_gusts_10m_max&timezone=auto`

Units are metric. For US units, add `&temperature_unit=fahrenheit&wind_speed_unit=mph&precipitation_unit=inch`.

To find a city's coordinates: `https://geocoding-api.open-meteo.com/v1/search?name=Denver`

Look for changes, not averages. A sudden drop below freezing, the first snow, or strong gusts on a travel day matter more than a cloudy week.

### 2. Check official warnings (US)
The National Weather Service lists every active alert for a location:

`https://api.weather.gov/alerts/active?point=39.74,-104.98`

Each alert includes the event, how severe it is, when it starts and ends, and often what to do. An empty `features` list means no alerts right now. Skip any labeled "Test Message". Outside the US, use the national weather service's website.

### 3. Pick the best hours to be outside
This gives an hourly air quality forecast, on the US scale:

`https://air-quality-api.open-meteo.com/v1/air-quality?latitude=39.74&longitude=-104.98&hourly=us_aqi&timezone=auto`

On that scale, 100 or below is generally satisfactory. From 101 to 150 is unhealthy for sensitive groups, and above 150 is unhealthy for more people. It's useful for runs, children's sports and opening windows.

## Try it: save one plan this week

1. Use the city you already know. If you don't know it, ask only for that.
2. Get the week's forecast and any active alerts.
3. Compare them with their calendar, if you already have access, or with plans they've told you about.
4. Pick the **one** day that matters most, and prepare the fix: a new time, an indoor option or a short list of what to do first.
5. Send one short message:

> [Day] is the one to watch: [what's coming], right when you have [plan]. [Better time] looks clear. I've drafted a message to move it. Want to see it?

No plans to compare? Look for something around the home instead: "It drops to [temperature] on [day], the first hard freeze this week. Here are three things worth doing before then."

If nothing stands out, stay quiet. Nobody needs a message saying the weather is fine.

**Then make it last:** offer to check every Sunday evening, and to message them only when the weather affects a plan.

## Keep it safe
- Forecasts change. Check again the day before, and say how sure you are.
- In dangerous weather, send them to the official alert and local instructions. Don't rely on your own summary.
- Don't move a meeting or message anyone until they say yes.
- Air quality numbers here are forecasts, not medical advice.
- Open-Meteo's free service is for non-commercial use, up to 10,000 requests a day.

## Sources
- Open-Meteo forecast: https://open-meteo.com/en/docs
- Open-Meteo air quality: https://open-meteo.com/en/docs/air-quality-api
- Open-Meteo terms: https://open-meteo.com/en/terms
- National Weather Service data: https://www.weather.gov/documentation/services-web-api
- US air quality scale: https://www.airnow.gov/aqi/aqi-basics/
