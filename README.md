
# 🚲 Toronto Bike Share Station Finder

An interactive web app that helps Toronto Bike Share users find the nearest station to rent or return a bike — with real-time availability, live routing, and filtering by bike type.

---

## Features

- **Live station data** — pulls real-time availability from the Toronto Bike Share GBFS API
- **Find a bike** — enter your address and get routed to the closest station with bikes available
- **Find a dock** — returning a bike? Locate the nearest station with open docks
- **Filter by bike type** — choose between eBike, mechanical, or both
- **Interactive map** — color-coded station markers (green / yellow / red based on availability)
- **Routing** — walking/driving directions via OSRM with estimated travel time

---

## Tech Stack

| Layer | Tools |
|---|---|
| App framework | [Streamlit](https://streamlit.io/) |
| Mapping | [Folium](https://python-visualization.github.io/folium/) + `streamlit-folium` |
| Geocoding | [GeoPy](https://geopy.readthedocs.io/) (Nominatim) |
| Routing | [OSRM](http://project-osrm.org/) |
| Data | Toronto Bike Share [GBFS API](https://tor.publicbikesystem.net/ube/gbfs/v1/en/) |
| Language | Python 3 |

---

## Getting Started

### 1. Clone the repo

```bash
git clone https://github.com/maggieindata/bikeshare-webapp.git
cd bikeshare-webapp
```

### 2. Install dependencies

**Option A — pip**
```bash
pip install -r requirements.txt
```

**Option B — Conda**
```bash
conda env create -f environment.yml
conda activate <env-name>
```

### 3. Run the app

```bash
streamlit run bikeshare_app.py
```

The app will open at `http://localhost:8501`.

---

## How to Use

1. Open the app in your browser
2. In the **sidebar**, select whether you want to **Rent** or **Return** a bike
3. Enter your street address (city defaults to Toronto, Canada)
4. If renting, optionally filter by bike type (eBike or mechanical)
5. Click **Find me a bike!** or **Find me a dock!**
6. The map updates with your location (blue pin), the recommended station (red pin), and your route

---

## Project Structure

```
bikeshare-webapp/
├── bikeshare_app.py   # Main Streamlit app
├── helpers.py         # Helper functions (geocoding, routing, availability logic)
├── requirements.txt   # pip dependencies
└── environment.yml    # Conda environment
```

---

## Data Sources

- **Station status** (live): `https://tor.publicbikesystem.net/ube/gbfs/v1/en/station_status.json`
- **Station locations** (live): `https://tor.publicbikesystem.net/ube/gbfs/v1/en/station_information`

---

## Notes

- Geocoding uses OpenStreetMap's Nominatim — address input should be reasonably specific (e.g. `"100 Queen St W"`)
- Routing calls the public OSRM API; rate limits may apply under heavy use
- Station data is cached per Streamlit session to reduce API calls

---

## License

MIT
