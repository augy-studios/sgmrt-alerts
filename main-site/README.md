# SG MRT Alerts

Real-time Singapore MRT situational awareness at your fingertips.

## Features

- 🚨 **Train Alerts** - Live disruptions and delays across all MRT/LRT lines
- 🛗 **Lift Maintenance** - Accessibility-focused lift outage tracking, filterable by station
- 👥 **Crowd Now** - Real-time crowdedness per station (updated every 10 min)
- 📅 **Crowd Forecast** - 30-minute interval crowd forecasts for trip planning
- 🎨 **7 themes** - Classic green, Rosy, Lavender, Butter, Lilac, Sky, Frost
- 📱 **PWA** - Installable, offline-capable

## Liquid glass

The header and the dialogs are liquid glass, to `docs/liquid-glass-spec.md` at
the repo root: they bend the page behind them in Chromium, and are frosted with
lit edges elsewhere. Cards are content, so they stay plain. `js/glass-page.js`, `js/glass-blobs.js`
and `liquid-glass.css` are copied from the spec unchanged; `js/glass.js` says
what is glass here. Graphics Low in the theme window brings back the plain
frosted glass.

## Notes

- Crowd tabs require selecting a line first (mandatory `TrainLine` param)
- Alerts and Lifts tabs auto-refresh every 60 seconds
- Crowd Now auto-refreshes every 60 seconds when a line is selected
- Alert status 1 = Normal/Minor Delays; status 2 = Disrupted/Major Delays
