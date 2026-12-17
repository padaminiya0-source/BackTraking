# Backtrack Navigation System (Django + Leaflet)

A beginner-friendly GPS breadcrumb demo. Uses Django + SQLite for saving journeys and Leaflet/OpenStreetMap for maps. No Google Maps API key required.


## Run on Windows
1. Install Python 3.10+ (make sure `python` works in PowerShell).
2. Extract this ZIP and open the `backtrack_project` folder in VS Code.
3. Open Terminal:
```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```
4. Open http://127.0.0.1:8000/ in Chrome or Edge.
5. Click **Start journey** and allow location access. Walk outdoors for better GPS signal; click **Stop & save** when done.
6. Saved routes appear in **Journeys**. A saved journey detail page can show the recorded route and start a GPS backtrack toward the recorded start.


## Important notes
- Browser GPS works on `localhost` for local testing. If you access the app from another phone over a LAN, browsers generally require HTTPS for geolocation. This demo is intended for laptop localhost first.
- Keep the browser tab open and screen awake while recording. Browsers can pause GPS callbacks when backgrounded.
- Map tiles and Leaflet load from the internet, so map display needs connectivity.
- This is a student demo, not a safety-certified navigation device. GPS can drift, and the route may be inaccurate. Do not use it as your sole navigation method in remote areas.
- Reverse navigation uses recorded GPS points in reverse order and live GPS distance to the original start. It does not provide road-aware voice instructions.
