# Site Watch

Sentinel-2 change viewer for UAE, KSA and the wider MEA region: month-vs-month swipe and time-lapse.

Live app: https://jsvnos.github.io/site-watch/

How to use it
- Pick a place from the list, or paste coordinates from Google Maps
  (long-press the site in Google Maps and copy the "25.xxxx, 55.xxxx" numbers).
- Pan the map until the red cross sits on your site.
- Choose months: tap the quick sets (e.g. "Jan · Jun · Nov 2026") or pick months yourself.
- Tap "Find images". The app picks the clearest Sentinel-2 image in each month.
- Before / after: choose the left and right dates, then drag the white handle across the map.
- Time-lapse: tap Play, or drag the slider to step through the months.
- "Other date" swaps in the next-clearest image for a month, useful if dust or haze spoils one.
- "Hi-res ref" switches the background to Esri's high-resolution photo map for orientation.
  That background is not dated, so judge change only from the Sentinel layers.

Data
- Imagery: Copernicus Sentinel-2 (ESA/EU), true colour, 10 m pixels, a new pass about
  every 5 days. Each scene is found through the free Earth Search catalogue
  (Element 84, on AWS), which needs no account or key.
- Archive goes back to 2017.
