# Team Larpers: BadhiSathi (बाढी साथी)

BadhiSathi shows past floods and the next 7 days of flood risk on Nepal's big rivers, by date and by place.

**Team:** [names and roles]

## Problem

People who live near Nepal's big rivers can't easily see two things in one place: how bad past floods were, and whether the river is rising this week. In September 2024, floods and landslides killed at least 236 people in Nepal ([Copernicus](https://global-flood.emergency.copernicus.eu/news/181-floods-and-landslides-in-nepal-late-september-2024/)). On 27 September 2026, the Narayani reached a record 11.94 m at Devghat, where the danger level is 9 m ([Onlinekhabar](https://english.onlinekhabar.com/narayani-river-reaches-record-level.html)).

Climate link: warmer air holds more water, so heavy rain can become heavier.

## What it does

1. **Pick any date** since 1 January 2000 and see how full the river was, as a percentage of its flood level.
2. **See the coming 7 days:** our AI and the GloFAS forecast side by side, with LOW, WATCH, HIGH or VERY HIGH.
3. **Find areas at risk:** a map and table of 11 places on the Mahakali, Karnali, West Rapti, Trishuli, Narayani, Bagmati and Koshi.
4. **Use my location:** finds the nearest river place we check.
5. **Floods that happened:** recorded floods since 1993 with dates and source links.

## What makes it different

It joins the past and the future. You can compare this week with a real flood you remember, at a place near you.

## AI and results

- **Model:** ridge linear regression, written in JavaScript. It trains in the browser.
- **Learns from:** rain on the day, rain the day before, rain in the last 7 days, river flow, how fast the river is changing, and the season
- **Trained on:** 2010 to 2022. **Tested on:** monsoons since 2023
- **Place tested:** [place]

| Average error | BadhiSathi AI | Simple guess (same as today) |
|---|---|---|
| 1 day ahead | [__%] | [__%] |
| 3 days ahead | [__%] | [__%] |
| 7 days ahead | [__%] | [__%] |

The test uses recorded rain. Live rain forecasts are less exact, so real errors will be larger.

## How to run it

Open [your GitHub Pages link], or download `index.html` and open it in Chrome with internet on. Nothing needs installing. The first visit downloads the river history and can take a few minutes. After that, it is saved in the browser.

## Data

- **River flow, past and forecast:** GloFAS through Open-Meteo: https://open-meteo.com/en/docs/flood-api
- **Rain:** Open-Meteo: https://open-meteo.com/en/docs/historical-weather-api
- **Recorded floods:** news and official reports, linked on the site
- **Map pictures:** Esri World Imagery

**Flood level (100%)** is the middle value of each year's biggest day since 2000. The river reaches it in about half of all years.

## Limits

- River flow is calculated by a computer model, not measured at a station. It can be lower than the real flood.
- It cannot see sudden floods from glaciers, landslides or dams, such as the flood of 26 August 2026.
- It checks 11 places, not every village, and cannot show which streets will flood.
- This is a student project, not an official warning. Flood information: 1155.

## Help we used

[Say which AI tools you used and for what, for example: "We used Claude to help write code and text. We checked and tested it ourselves."]
