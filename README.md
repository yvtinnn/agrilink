# AgriLink

A planting almanac for Caribbean farmers. AgriLink helps you decide **what to plant now**, builds a dated roadmap from planting to harvest, lets you **check a sick plant from a photo**, and connects you to a parish problem board and farmer chat.

**Live app:** https://timely-marshmallow-9054ac.netlify.app

Built by high-school students in Jamaica. Free, no account, and works offline once installed.

## What is in this project folder

| Folder | What it holds |
|---|---|
| `index.html`, `css/`, `js/` | The app itself: plain HTML, CSS and JavaScript, no build step |
| `backend/` | FastAPI server: weather, climate history, crop database and recommendations |
| `models/plant-disease/` | The on-device plant-disease model (`model.onnx` + `config.json`) |
| `vendor/ort/` | ONNX Runtime Web, which runs the model in the browser |
| `tests/` | A browser smoke test for the photo model, with public sample photos |

## Run the app

The frontend is static, so any simple web server works:

```bash
python -m http.server 8080
```

Then open `http://localhost:8080`.

To run the API as well:

```bash
pip install -r backend/requirements.txt
uvicorn backend.main:app --reload
```

Then open `http://localhost:8000`. The server also serves the frontend when it sits next to `backend/`, and interactive API docs are at `http://localhost:8000/docs`.

## Crop photo check

The scan button opens the photo check. A real plant-disease model runs **on the phone**, not on a server:

- Model: **Sarox Plangton 2.0** (`sarang-sketch/sarox-agriDetect`, Apache-2.0), pinned to revision `de3c41680441e3a4ba2be7398a338a87fc976e16`.
- 133 conditions across 26 crops, in a 19.5 MB ONNX file.
- Inference uses ONNX Runtime Web (WebAssembly), so the photo is never uploaded.
- The first photo check downloads about 33 MB (model + runtime). The service worker saves it, so later checks work offline.
- The model is allowed to say **"not sure"** or **"no plant recognised"** instead of guessing.

### Crops the app can check today

| App crop | Model crop | What is covered |
|---|---|---|
| Tomato | `tomato` | Leaf and fruit conditions, including early blight, late blight, bacterial spot, leaf mold, septoria, target spot, spider mites, viruses and fruit problems |
| Sweet Pepper | `pepper_bell` | Leaf: bacterial spot and healthy |
| Scotch Bonnet | `chilli` | **Fruit only**: anthracnose and healthy |
| Corn | `maize` | Leaf: rust, gray leaf spot, blight, armyworm, grasshopper, beetle, leaf spot, streak virus and healthy |
| Pumpkin | `squash` | **Powdery mildew only** |
| Cucumber | `squash` | **Powdery mildew only** (same squash class as pumpkin; the model was not trained on cucumber leaves, so it may say it does not recognise the photo) |
| Watermelon | `squash` | **Powdery mildew only** (same squash class as pumpkin; may say it does not recognise the photo) |
| Cassava | `cassava` | Leaf: bacterial blight, brown spot, green mite, mosaic and healthy. **Weak spot:** on public field photos from a different cassava dataset the model abstained on all 6 test photos |
| Banana | `banana` | Leaf and whole-plant conditions, including sigatoka, cordana, moko and Panama wilt |

That is 9 of the planner's 24 crops. Other crops are marked **"Not covered yet"** in the photo screen. The app says so plainly instead of guessing from leaf colour. The model's remaining 19 crops (apple, blueberry, brinjal, cashew, cherry, citrus, coconut, cotton, grape, groundnut, mango, peach, potato, raspberry, rice, soybean, sugarcane, strawberry, wheat) are not in the planner yet.

The model's own held-out test set reports 94.59% top-1 accuracy over 13,882 labelled photos (10,787 field photos, 3,095 lab photos). That is the model author's result, not a guarantee for every phone photo.

### Test the photo model

```bash
python -m http.server 8080
```

Open `http://localhost:8080/tests/photo-model-test.html`. It runs the same browser code as the app on 24 public photos and prints a pass/abstain/wrong table. See [`tests/README.md`](tests/README.md) for the measured result, photo sources and how to add your own local crop photos.

The short version of our smoke test: **17 of 24 photos matched exactly, 0 wrong, and 7 were honestly rejected as "not sure" or "unknown"** (1 squash powdery-mildew lab photo and all 6 cassava photos). Tomato, corn, sweet pepper, scotch bonnet and banana were all recognised correctly. Cassava is a known weak spot on public field photos: the model abstained rather than guessing, so treat cassava answers with caution. A test like this is not an accuracy benchmark; it checks that the model loads and behaves sensibly in a browser.

### Why this model and not a newly trained one

We checked whether we could train a better replacement for AgriLink. The current model is already trained on 22 public datasets (about 13,882 held-out test photos, 94.59% top-1 from the model author), and the open alternatives on Hugging Face cover only 4 to 14 crops (PlantVillage-style) and none adds any of the 15 planner crops the app cannot check yet. Training a stronger replacement would need those 22 datasets again (Kaggle downloads, tens of GB) plus a GPU training pipeline and the author's training code, which is not published (only the ONNX file is). Swapping in a narrower model would make the app worse, so we kept Sarox Plangton 2.0 and tested it on more public photos instead. The honest path to a better model is more labelled Caribbean field photos for the crops the app covers, especially cassava.

## API

| Endpoint | Returns |
|---|---|
| `GET /api/parishes` | all 126 regions across 14 countries, grouped by country, with coordinates |
| `GET /api/farm-data/{country}/{region}` | live 7-day forecast and ten-year climate history (e.g. `/api/farm-data/Jamaica/Clarendon`) |
| `GET /api/crops` | crop database with planting windows and growth stages (24 crops) |
| `GET /api/recommend/{country}/{region}?crop=Corn` | scored planting recommendation |
| `GET /api/problems` | reference dataset of common crop problems |

The old one-name routes (`/api/farm-data/{parish}`, `/api/recommend/{parish}`) still work for Jamaica parishes.

Other backend features:

- **Rate limiting:** per-IP sliding window on the weather endpoints (they trigger about 11 upstream calls each), with `X-RateLimit-*` headers and `429` responses.
- **Caching:** farm data is cached for 10 minutes per region.
- **Static hosting:** the server mounts the parent directory, so it can serve the frontend in one command.

## Community data

Farmer chat and the problem board use **Firebase Realtime Database** when `js/firebase-config.js` holds a real config. The frontend talks to Firebase directly, so farmers see each other's posts live. Without a config, both features fall back to local-only storage on the phone.

Weather and climate history come from [Open-Meteo](https://open-meteo.com) (free, no key needed).

## Countries and regions covered

**126 regions across 14 Caribbean countries**, defined in `backend/main.py` (`LOCATIONS`):

| Country | Regions |
|---|---|
| Jamaica | 14 parishes |
| Barbados | 11 parishes |
| St. Kitts & Nevis | 13 parishes (St. Kitts + Nevis) |
| Dominican Republic | 11 regions |
| Haiti | 10 departments |
| St. Lucia | 10 districts |
| Dominica | 10 parishes |
| Trinidad & Tobago | 9 areas incl. Tobago |
| Guyana | 7 regions |
| Antigua & Barbuda | 6 parishes + Barbuda |
| Belize | 6 districts |
| Bahamas | 6 islands |
| Grenada | 6 parishes |
| St. Vincent & the Grenadines | 6 parishes + the Grenadines |

Region names repeat across countries (several have a "Saint George"), so the API always keeps the country with the region. Every response includes both, and the app labels locations "Town, Region, Country".

## App flow

How a farmer moves through the app, from first launch to the community board:

![AgriLink app flow chart](docs/agrilink-app-flow-chart.svg)

## How the planting score works

1. **Season:** is this one of the crop's best months?
2. **Climate history:** the 10-year average rainfall for this month in the farmer's area.
3. **Live forecast:** rain and temperature for the next 7 days.

Each signal shows as a plus or minus, so the score is easy to read.

## Credits and licences

- **Plant-disease model:** [Sarox AgriDetector / Sarox Plangton 2.0](https://huggingface.co/sarang-sketch/sarox-agriDetect) by `sarang-sketch`, Apache-2.0.
- **ONNX Runtime Web:** Microsoft, MIT licence. See `vendor/ort/LICENSE`.
- **Test photos:** [PlantVillage](https://github.com/spMohanty/PlantVillage-Dataset) (CC BY-SA 3.0), plus the model author's public demo examples for chilli fruit.
- **Weather:** [Open-Meteo](https://open-meteo.com).

The photo check is a guide, not a lab test. For a spreading outbreak, call your local RADA extension officer.
