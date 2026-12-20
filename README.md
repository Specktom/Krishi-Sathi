# Team Kishan : KrishiSathi

**Farm advice from the weather forecast** · Himalayan White House Pre-Hackathon: AI for Climate Change (Theme: Farming)

## Team

| Role | Name |
|---|---|
| Leader | Kritagya Thapa |
| Researcher | Abhijit Thapa |
| Coder | Neil Niraj Ghimire |
| Presenter | Adhyan Singh Bam |

## Problem

Farmers in Nepal have to decide every week whether to water, when to sow, and whether disease or heat is coming. Weather forecasts exist, but they are not turned into simple advice for a specific crop and soil. A wrong guess wastes water, damages seed or lets disease spread.

**Who has this problem:** small farmers growing rice, maize, wheat, tomato and potato.

## What it does

KrishiSathi is a one-page web app. The farmer shares a location (or picks or speaks a town), then chooses a crop and soil type. The app reads the 7-day forecast for that place and gives:

1. **Irrigation advice:** water or wait, and roughly how many mm to add.
2. **Leaf disease check:** upload a leaf photo to get a disease guess and confidence score (demo).
3. **Disease risk forecast:** a daily risk percentage rated Low, Moderate or High.
4. **Heat and drought alerts:** days above the crop's heat limit and long dry spells.
5. **Planting date advice:** sow now, wait, or the start of the best sowing window.
6. **Combined action plan:** all of the above in one short list, which can be read aloud.

The page works in **English and Nepali** (toggle in the top bar), supports **speaking a town name**, and has a **manual rain entry** if the forecast cannot be loaded.

## How it works

- **Locate:** the browser gives coordinates, or the user picks or speaks a town. For a typed town, the Open-Meteo geocoding API finds it. The position is only sent to Open-Meteo to look up the forecast.
- **Forecast:** the free Open-Meteo API returns 7 days of rain, temperature, evaporation, humidity and soil moisture.
- **Rules:** simple, explainable rules turn the forecast into advice:
  - *Irrigation:* weekly water need (per crop, adjusted for soil type and evaporation) minus 80% of forecast rain. A day with 25 mm or more of rain means wait.
  - *Disease risk:* a daily score from temperature, humidity and rain (45% / 35% / 20%), averaged over the 3 riskiest days. Below 35% is Low, 35–59% Moderate, 60% and above High.
  - *Heat and drought:* alert if any day reaches the crop's heat limit, or if there are 5 or more dry days in a row, or evaporation exceeds rain by more than 30 mm.
  - *Planting:* needs a suitable average temperature, no day above the heat limit and under 20 mm of rain. Sow now if 5 or more of 7 days qualify.
- **Leaf photo:** a demo colour check counts green and brown pixels to guess *healthy*, *early blight* or *late blight*.
- **Voice and language:** browser speech recognition listens for a town name and speech synthesis reads the plan aloud.

| Crop | Water need (mm/week) | Heat limit (°C) | Disease tracked |
|---|---|---|---|
| Rice | 50 | 35 | Rice blast |
| Maize | 30 | 35 | Gray leaf spot |
| Wheat | 25 | 30 | Wheat rust |
| Tomato | 35 | 32 | Late blight |
| Potato | 28 | 29 | Late blight |

Soil factor on water need: sandy ×1.2, loam ×1.0, clay ×0.85.

## Prototype and full version

| Part | In the prototype | In the full version |
|---|---|---|
| Weather | Open-Meteo forecast for your coordinates | Same API plus local station data and SMS alerts |
| Risk and alerts | Hand-written rules with assumed thresholds | Thresholds checked with agriculture experts, or a model trained on local disease records |
| Disease detection | Color-based demo guess | MobileNetV2 on PlantVillage, exported to TensorFlow Lite |
| Voice | Browser speech recognition and speech synthesis | A dedicated Nepali speech service for phones without a Nepali voice |

## How to run it

1. Download or clone this repo.
2. Open `index-en.html` in a web browser (Chrome or Edge recommended for voice features).
3. Pick a town (or click **Use my location**), choose a plant and soil, then click **Check forecast and advise**.
4. Optionally upload a leaf photo and click **Listen** to hear the plan.

No installation is needed. An internet connection is required to load the forecast. If it is unavailable, use **Enter rain yourself** to try the app offline.

## Data

- **Weather forecast:** [Open-Meteo](https://open-meteo.com/) free forecast API (daily rain, max and min temperature, evaporation; hourly humidity and soil moisture), fetched live when the user presses the button.
- **Town lookup:** [Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api), restricted to Nepal.
- **Town coordinates:** 14 built-in towns (Kathmandu, Pokhara, Biratnagar, Birgunj, Bharatpur, Butwal, Nepalgunj, Dhangadhi, Janakpur, Hetauda, Surkhet, Jumla, Dhankuta, Ilam).
- **Crop thresholds:** assumed values written by the team. They have not been checked with agriculture experts. **Source: [add your reference links here]**

## Tools used

- HTML, CSS and JavaScript 
- Open-Meteo forecast and geocoding APIs
- Browser Web Speech API (speech recognition and speech synthesis)
- Google Fonts (Mukta, Yatra One)
- AI tools: Claude AI

## Limits and caution

- Open-Meteo gives model forecasts, which can be off in mountain areas.
- All thresholds are rough assumptions, and the disease risk is a simple rule, not a trained model.
- The leaf photo check is a demo based on colours, not a trained model.
- Nepali speech needs a Nepali or Hindi voice installed on the device.
- Advice is guidance only. Confirm results with a local agriculture technician before big decisions.

## Built for

Himalayan White House Pre-Hackathon: AI for Climate Change, with LetsLearn.

# Team Kishan : KrishiSathi

**Farm advice from the weather forecast** · Himalayan White House Pre-Hackathon: AI for Climate Change (Theme: Farming)

## Team

| Role | Name |
|---|---|
| Leader | Kritagya Thapa |
| Researcher | Abhijit Thapa |
| Coder | Neil Niraj Ghimire |
| Presenter | Adhyan Singh Bam |

## Problem

Farmers in Nepal have to decide every week whether to water, when to sow, and whether disease or heat is coming. Weather forecasts exist, but they are not turned into simple advice for a specific crop and soil. A wrong guess wastes water, damages seed or lets disease spread.

**Who has this problem:** small farmers growing rice, maize, wheat, tomato and potato.

## What it does

KrishiSathi is a one-page web app. The farmer shares a location (or picks or speaks a town), then chooses a crop and soil type. The app reads the 7-day forecast for that place and gives:

1. **Irrigation advice:** water or wait, and roughly how many mm to add.
2. **Leaf disease check:** upload a leaf photo to get a disease guess and confidence score (demo).
3. **Disease risk forecast:** a daily risk percentage rated Low, Moderate or High.
4. **Heat and drought alerts:** days above the crop's heat limit and long dry spells.
5. **Planting date advice:** sow now, wait, or the start of the best sowing window.
6. **Combined action plan:** all of the above in one short list, which can be read aloud.

The page works in **English and Nepali** (toggle in the top bar), supports **speaking a town name**, and has a **manual rain entry** if the forecast cannot be loaded.

## How it works

- **Locate:** the browser gives coordinates, or the user picks or speaks a town. For a typed town, the Open-Meteo geocoding API finds it. The position is only sent to Open-Meteo to look up the forecast.
- **Forecast:** the free Open-Meteo API returns 7 days of rain, temperature, evaporation, humidity and soil moisture.
- **Rules:** simple, explainable rules turn the forecast into advice:
  - *Irrigation:* weekly water need (per crop, adjusted for soil type and evaporation) minus 80% of forecast rain. A day with 25 mm or more of rain means wait.
  - *Disease risk:* a daily score from temperature, humidity and rain (45% / 35% / 20%), averaged over the 3 riskiest days. Below 35% is Low, 35–59% Moderate, 60% and above High.
  - *Heat and drought:* alert if any day reaches the crop's heat limit, or if there are 5 or more dry days in a row, or evaporation exceeds rain by more than 30 mm.
  - *Planting:* needs a suitable average temperature, no day above the heat limit and under 20 mm of rain. Sow now if 5 or more of 7 days qualify.
- **Leaf photo:** a demo colour check counts green and brown pixels to guess *healthy*, *early blight* or *late blight*.
- **Voice and language:** browser speech recognition listens for a town name and speech synthesis reads the plan aloud.

| Crop | Water need (mm/week) | Heat limit (°C) | Disease tracked |
|---|---|---|---|
| Rice | 50 | 35 | Rice blast |
| Maize | 30 | 35 | Gray leaf spot |
| Wheat | 25 | 30 | Wheat rust |
| Tomato | 35 | 32 | Late blight |
| Potato | 28 | 29 | Late blight |

Soil factor on water need: sandy ×1.2, loam ×1.0, clay ×0.85.

## Prototype and full version

| Part | In the prototype | In the full version |
|---|---|---|
| Weather | Open-Meteo forecast for your coordinates | Same API plus local station data and SMS alerts |
| Risk and alerts | Hand-written rules with assumed thresholds | Thresholds checked with agriculture experts, or a model trained on local disease records |
| Disease detection | Color-based demo guess | MobileNetV2 on PlantVillage, exported to TensorFlow Lite |
| Voice | Browser speech recognition and speech synthesis | A dedicated Nepali speech service for phones without a Nepali voice |

## How to run it

1. Download or clone this repo.
2. Open `index-en.html` in a web browser (Chrome or Edge recommended for voice features).
3. Pick a town (or click **Use my location**), choose a plant and soil, then click **Check forecast and advise**.
4. Optionally upload a leaf photo and click **Listen** to hear the plan.

No installation is needed. An internet connection is required to load the forecast. If it is unavailable, use **Enter rain yourself** to try the app offline.

## Data

- **Weather forecast:** [Open-Meteo](https://open-meteo.com/) free forecast API (daily rain, max and min temperature, evaporation; hourly humidity and soil moisture), fetched live when the user presses the button.
- **Town lookup:** [Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api), restricted to Nepal.
- **Town coordinates:** 14 built-in towns (Kathmandu, Pokhara, Biratnagar, Birgunj, Bharatpur, Butwal, Nepalgunj, Dhangadhi, Janakpur, Hetauda, Surkhet, Jumla, Dhankuta, Ilam).
- **Crop thresholds:** assumed values written by the team. They have not been checked with agriculture experts. **Source: [add your reference links here]**

## Tools used

- HTML, CSS and JavaScript 
- Open-Meteo forecast and geocoding APIs
- Browser Web Speech API (speech recognition and speech synthesis)
- Google Fonts (Mukta, Yatra One)
- AI tools: Claude AI

## Limits and caution

- Open-Meteo gives model forecasts, which can be off in mountain areas.
- All thresholds are rough assumptions, and the disease risk is a simple rule, not a trained model.
- The leaf photo check is a demo based on colours, not a trained model.
- Nepali speech needs a Nepali or Hindi voice installed on the device.
- Advice is guidance only. Confirm results with a local agriculture technician before big decisions.

## Built for

Himalayan White House Pre-Hackathon: AI for Climate Change, with LetsLearn.
