# 🌱 Team Kishan: KrishiSathi

**Farm advice from the weather forecast.** A free farming helper for Nepal that turns the forecast into simple advice: when to water, how likely disease is, when heat or drought is coming, and when to sow. It runs entirely in the browser with no server needed, in English and Nepali.

Built for the Himalayan White House Pre-Hackathon: AI for Climate Change (Theme: Farming), with LetsLearn.

**🔗 Live demo:**
**→ [https://specktom.github.io/Krishi-Sathi/](https://specktom.github.io/Krishi-Sathi/)**

## 👥 Team

| Role | Name |
|---|---|
| Leader | Kritagya Thapa |
| Researcher | Abhijit Thapa |
| Coder | Neil Niraj Ghimire |
| Presenter | Adhyan Singh Bam |

## 🎯 Problem

Farmers in Nepal have to decide every week whether to water, when to sow, and whether disease or heat is coming. Weather forecasts exist, but they are not turned into simple advice for a specific crop and soil. A wrong guess wastes water, damages seed or lets disease spread.

**Who has this problem:** small farmers growing rice, maize, wheat, tomato and potato.

## ✨ What it does

The farmer shares a location (or picks or speaks a town), then chooses a crop and soil type. The app reads the 7-day forecast for that place and gives:

- 💧 **Water or wait:** uses the 7-day rain forecast, the crop and the soil type to say whether to irrigate and roughly how many mm to add.
- 🍃 **Disease risk forecast:** rates the risk of a likely disease for each crop day by day, from temperature, humidity and rain, before symptoms show.
- 🔥 **Heat and drought alerts:** warns about heat stress and dry spells, and adjusts the irrigation advice.
- 🌾 **Planting date advice:** says whether to sow now, wait, or when the best window starts.
- 📷 **Leaf photo check (demo):** gives a disease guess and a confidence score from the leaf's colors.
- 📋 **Combined action plan:** all of the above in one short list.
- 🗣️ **Nepali and voice:** English/नेपाली switch, speak a town name, and listen to the plan read aloud (depends on the browser and device).
- 🎛️ **Interactive:** tap any day for details, drag a "what if rain changes" slider, and copy the plan as text.
- 🌧️ **Offline fallback:** if the forecast cannot be loaded, enter this week's rain by hand.

## ⚙️ How it works

- **Locate:** the browser gives coordinates, or the user picks or speaks a town. For a typed town, the Open-Meteo geocoding API finds it. The position is only sent to Open-Meteo to look up the forecast.
- **Forecast:** the free Open-Meteo API returns 7 days of rain, temperature, evaporation, humidity and soil moisture.
- **Rules:** simple, explainable rules turn the forecast into advice:
  - *Irrigation:* weekly water need (per crop, adjusted for soil type and evaporation) minus 80% of forecast rain. A day with 25 mm or more of rain means wait.
  - *Disease risk:* a daily score from temperature, humidity and rain (45% / 35% / 20%), averaged over the 3 riskiest days. Below 35% is Low, 35–59% Moderate, 60% and above High.
  - *Heat and drought:* alert if any day reaches the crop's heat limit, or if there are 5 or more dry days in a row, or evaporation exceeds rain by more than 30 mm.
  - *Planting:* needs a suitable average temperature, no day above the heat limit and under 20 mm of rain. Sow now if 5 or more of 7 days qualify.
- **Leaf photo:** a demo color check counts green and brown pixels to guess *healthy*, *early blight* or *late blight*.
- **Voice and language:** browser speech recognition listens for a town name and speech synthesis reads the plan aloud.

| Crop | Water need (mm/week) | Heat limit (°C) | Disease tracked |
|---|---|---|---|
| Rice | 50 | 35 | Rice blast |
| Maize | 30 | 35 | Gray leaf spot |
| Wheat | 25 | 30 | Wheat rust |
| Tomato | 35 | 32 | Late blight |
| Potato | 28 | 29 | Late blight |

Soil factor on water need: sandy ×1.2, loam ×1.0, clay ×0.85.

## 🚀 How to run it

1. Download or clone this repo.
2. Open `index.html` in Chrome or Edge (recommended for voice features). Or use the live demo link above.
3. Pick a town (or click **Use my location**), choose a plant and soil, then click **Check forecast and advise**.
4. Optionally upload a leaf photo and click **Listen** to hear the plan.

No installation needed. An internet connection is required to load the forecast.

## 📊 Data

- **Weather forecast:** [Open-Meteo](https://open-meteo.com/) free forecast API (daily rain, max and min temperature, evaporation; hourly humidity and soil moisture), fetched live when the user presses the button.
- **Town lookup:** [Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api), restricted to Nepal.
- **Town coordinates:** 14 built-in towns (Kathmandu, Pokhara, Biratnagar, Birgunj, Bharatpur, Butwal, Nepalgunj, Dhangadhi, Janakpur, Hetauda, Surkhet, Jumla, Dhankuta, Ilam).
- **Crop water needs, disease temperature ranges and heat limits:** rough assumptions written by the team into the code, not official agriculture data.

## 🔌 APIs used

**External services (free, no API key)**
- **[Open-Meteo Forecast API](https://open-meteo.com/):** 7-day forecast for the town or GPS position. Daily values: rain total, maximum and minimum temperature, and evaporation (FAO ET₀). Hourly values: relative humidity and soil moisture (3–9 cm), averaged per day.
- **[Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api):** Turns a typed or spoken town name (limited to Nepal) into coordinates.
- **[Google Fonts](https://fonts.google.com/):** Mukta and Yatra One fonts.

**Browser APIs (built into the browser, nothing to install)**
- **Fetch API:** Calls Open-Meteo.
- **Geolocation API:** The "Use my location" button, matched to the nearest listed town.
- **Web Speech API:** Speech recognition to say a town name, and speech synthesis to read the plan aloud in English or Nepali. This depends on the browser and the voices installed on the device.
- **Canvas API:** Reads the pixels of the leaf photo for the demo color check.
- **File and Drag-and-Drop APIs:** Choose or drop a leaf photo. The photo stays in the browser and is never uploaded.
- **Clipboard API:** The "Copy plan" button.
- **IntersectionObserver and matchMedia:** Fade-in on scroll, plus automatic dark mode and reduced-motion support.



## 🛠️ Tools used

- HTML, CSS and JavaScript only. No frameworks or backend.
- Open-Meteo forecast and geocoding APIs
- Browser Web Speech API (speech recognition and speech synthesis)
- Google Fonts (Mukta, Yatra One)
- AI tools: Claude AI

## ⚠️ Limitations

- The leaf photo check is a color-based demo, not a trained model.
- Disease risk, alerts and planting advice are simple rules with assumed thresholds.
- Open-Meteo gives model forecasts, which can be off in mountain areas.
- Nepali speech needs a Nepali or Hindi voice installed on the device.
- Advice is guidance only. Confirm with a local agriculture technician before big decisions.

## 🔮 Prototype vs full version

| Part | In the prototype | In the full version |
|---|---|---|
| Weather | Open-Meteo forecast for your coordinates | Same API plus local station data and SMS alerts |
| Risk and alerts | Hand-written rules with assumed thresholds | Thresholds checked with agriculture experts, or a model trained on local disease records |
| Disease detection | Color-based demo guess | MobileNetV2 on PlantVillage, exported to TensorFlow Lite, running on the phone |
| Voice | Browser speech recognition and speech synthesis | A dedicated Nepali speech service for phones without a Nepali voice |

Also planned: more regional languages.

# THE CODE WAS WRITTEN USING CLAUDE AI.

# THANK YOU
