# Disney Lorcana Card CSVs: Every Set Released in CSV Format

Clean, auto-updated CSV checklists for every Disney Lorcana TCG set (**19 sets**, **3,182 cards**).

**Browse the full [Disney Lorcana Card Database](https://lorcana.tradingcarddex.com/database)** with high-res card art, 3D card viewer, set statistics, and filters, completely free.

Maintained by **[Trading Card Dex](https://tradingcarddex.com)**: Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games.

---

## What's Inside

This repository contains CSV files for every Disney Lorcana TCG set. Each set CSV includes four columns:

| Field | Description |
|---|---|
| `Name` | Card name |
| `Number` | Collector / serial number within the set |
| `Rarity` | Official card rarity |
| `URL` | Direct link to the card page on [Trading Card Dex](https://lorcana.tradingcarddex.com/database) (images, text, variants & market prices) |

Updated automatically every week when new sets release.

---

## Quick Start

### Download a Single Set

```bash
curl -O "https://raw.githubusercontent.com/tradingcarddex/Lorcana-Card-CSV/main/sets/Lorcana-The-First-Chapter.csv"
```

### Use in Google Sheets (No Coding Required)

Paste this formula into any cell to import a set directly into your spreadsheet:

```
=IMPORTDATA("https://raw.githubusercontent.com/tradingcarddex/Lorcana-Card-CSV/main/sets/Lorcana-The-First-Chapter.csv")
```

### Use in Python

```python
import pandas as pd

df = pd.read_csv("https://raw.githubusercontent.com/tradingcarddex/Lorcana-Card-CSV/main/sets/Lorcana-The-First-Chapter.csv")
print(df.head())
```

### Use in JavaScript

```javascript
const response = await fetch("https://raw.githubusercontent.com/tradingcarddex/Lorcana-Card-CSV/main/sets/Lorcana-The-First-Chapter.csv");
const csv = await response.text();
```

---

## Who Uses This

- **Collectors** building personal checklists and tracking their collections
- **Content creators** referencing card data for articles, videos, and guides
- **Data enthusiasts** analyzing rarity distributions and set compositions

---

## About Trading Card Dex

Trading Card Dex (TCD) is a free card database and collection app for 17+ trading card games. The [Disney Lorcana Card Database](https://lorcana.tradingcarddex.com/database) covers every Disney Lorcana TCG set with high-res card art, 3D card viewer, rarity, market prices, and full-text search. Track live TCG prices and historical price charts on [Cardlytics](https://cardlytics.app).

### Connect

- 🌐 [Trading Card Dex](https://tradingcarddex.com)
- 🎴 [Disney Lorcana Card Database](https://lorcana.tradingcarddex.com/database)
- 📈 [Cardlytics (TCG Prices & History)](https://cardlytics.app)
- 📊 [Live TCG Market Dashboard (Notion)](https://tradingcarddex.notion.site/Live-Trading-Card-Market-Dashboard-43aca9362910806ea169f8fbe1ac4956)
- 🤗 [Hugging Face Datasets (17 Games)](https://huggingface.co/tradingcarddex)
- 📉 [Kaggle Datasets](https://www.kaggle.com/tradingcarddex)
- 📌 [Pinterest](https://www.pinterest.com/tradingcarddex/)
- 𝕏 [Twitter / X](https://x.com/tradingcard_dex)
- 📘 [Facebook](https://www.facebook.com/tradingcarddex)
- ⚙️ [GitHub](https://github.com/tradingcarddex)
- ▶️ [YouTube](https://www.youtube.com/@tradingcarddex)
- 🔍 [Google](https://share.google/29KhJqD7Ubp6fCCMZ)
- 📄 [Scribd](https://www.scribd.com/user/949762294/Trading-Card-Dex)
- 🔖 [Substack](https://tradingcarddex.substack.com/)

---

# Disney Lorcana Card CSV Index

**Total: 19 sets (3,182 cards)**

## Sets

| Set Name | Cards | CSV File |
|---|---:|---|
| [Archazia's Island](https://lorcana.tradingcarddex.com/sets/archazias-island-card-list) | 196 | [`sets/Lorcana-Archazias-Island.csv`](sets/Lorcana-Archazias-Island.csv) |
| [Attack of the Vine!](https://lorcana.tradingcarddex.com/sets/attack-of-the-vine-card-list) | 57 | [`sets/Lorcana-Attack-of-the-Vine.csv`](sets/Lorcana-Attack-of-the-Vine.csv) |
| [Azurite Sea](https://lorcana.tradingcarddex.com/sets/azurite-sea-card-list) | 222 | [`sets/Lorcana-Azurite-Sea.csv`](sets/Lorcana-Azurite-Sea.csv) |
| [D23 Promos](https://lorcana.tradingcarddex.com/sets/d23-promos-card-list) | 14 | [`sets/Lorcana-D23-Promos.csv`](sets/Lorcana-D23-Promos.csv) |
| [Disney Lorcana Promo Cards](https://lorcana.tradingcarddex.com/sets/disney-lorcana-promo-cards-card-list) | 59 | [`sets/Lorcana-Disney-Lorcana-Promo-Cards.csv`](sets/Lorcana-Disney-Lorcana-Promo-Cards.csv) |
| [Disney100 Promos](https://lorcana.tradingcarddex.com/sets/disney100-promos-card-list) | 6 | [`sets/Lorcana-Disney100-Promos.csv`](sets/Lorcana-Disney100-Promos.csv) |
| [Fabled](https://lorcana.tradingcarddex.com/sets/fabled-card-list) | 243 | [`sets/Lorcana-Fabled.csv`](sets/Lorcana-Fabled.csv) |
| [Hyperia City](https://lorcana.tradingcarddex.com/sets/hyperia-city-card-list) | 242 | [`sets/Lorcana-Hyperia-City.csv`](sets/Lorcana-Hyperia-City.csv) |
| [Illumineer's Quest: Deep Trouble](https://lorcana.tradingcarddex.com/sets/illumineer-s-quest-deep-trouble-card-list) | 36 | [`sets/Lorcana-Illumineers-Quest-Deep-Trouble.csv`](sets/Lorcana-Illumineers-Quest-Deep-Trouble.csv) |
| [Illumineer's Quest: Palace Heist](https://lorcana.tradingcarddex.com/sets/illumineer-s-quest-palace-heist-card-list) | 39 | [`sets/Lorcana-Illumineers-Quest-Palace-Heist.csv`](sets/Lorcana-Illumineers-Quest-Palace-Heist.csv) |
| [Into the Inklands](https://lorcana.tradingcarddex.com/sets/into-the-inklands-card-list) | 226 | [`sets/Lorcana-Into-the-Inklands.csv`](sets/Lorcana-Into-the-Inklands.csv) |
| [Reign of Jafar](https://lorcana.tradingcarddex.com/sets/reign-of-jafar-card-list) | 227 | [`sets/Lorcana-Reign-of-Jafar.csv`](sets/Lorcana-Reign-of-Jafar.csv) |
| [Rise of the Floodborn](https://lorcana.tradingcarddex.com/sets/rise-of-the-floodborn-card-list) | 218 | [`sets/Lorcana-Rise-of-the-Floodborn.csv`](sets/Lorcana-Rise-of-the-Floodborn.csv) |
| [Shimmering Skies](https://lorcana.tradingcarddex.com/sets/shimmering-skies-card-list) | 222 | [`sets/Lorcana-Shimmering-Skies.csv`](sets/Lorcana-Shimmering-Skies.csv) |
| [The First Chapter](https://lorcana.tradingcarddex.com/sets/the-first-chapter-card-list) | 216 | [`sets/Lorcana-The-First-Chapter.csv`](sets/Lorcana-The-First-Chapter.csv) |
| [Ursula's Return](https://lorcana.tradingcarddex.com/sets/ursula-s-return-card-list) | 222 | [`sets/Lorcana-Ursulas-Return.csv`](sets/Lorcana-Ursulas-Return.csv) |
| [Whispers in the Well](https://lorcana.tradingcarddex.com/sets/whispers-in-the-well-card-list) | 242 | [`sets/Lorcana-Whispers-in-the-Well.csv`](sets/Lorcana-Whispers-in-the-Well.csv) |
| [Wilds Unknown](https://lorcana.tradingcarddex.com/sets/wilds-unknown-card-list) | 257 | [`sets/Lorcana-Wilds-Unknown.csv`](sets/Lorcana-Wilds-Unknown.csv) |
| [Winterspell](https://lorcana.tradingcarddex.com/sets/winterspell-card-list) | 238 | [`sets/Lorcana-Winterspell.csv`](sets/Lorcana-Winterspell.csv) |

---

## License

Licensed under **[CC BY 4.0](LICENSE)** (Creative Commons Attribution 4.0 International).
Free to use in spreadsheets, apps, videos, and commercial projects with attribution to **[Trading Card Dex](https://tradingcarddex.com)**.
