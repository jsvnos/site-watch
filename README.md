# Site Watch

Sentinel-2 change viewer for UAE, KSA and the wider MEA region: month-vs-month swipe and time-lapse.

Live app: https://jsvnos.github.io/site-watch/

How to use it
- Type a place in the search bar (or paste "lat, lon" from Google Maps). Long-press the map to move the red pin.
- Before / after: drag the coral handle. BEFORE is always on the left, AFTER on the right. Tap the date chips at the top to change either date.
- Time-lapse: switch mode at the bottom, then press Play or drag the slider.
- Dates & settings (bottom-right button):
  - Imagery source: Sentinel-2 (10 m, every 5 days) or High-res archive (~0.3-0.6 m, a few captures a year, each with its real capture date).
  - Months to compare, max cloud, and "Other date" for any month that looks hazy.
  - Image tone: exposure and contrast presets to fix washed-out or overexposed months.

Data
- Imagery: Copernicus Sentinel-2 (ESA/EU), true colour, 10 m pixels, a new pass about
  every 5 days. Each scene is found through the free Earth Search catalogue
  (Element 84, on AWS), which needs no account or key.
- Archive goes back to 2017.
