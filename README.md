# NetworkShift

NetworkShift is a browser-based transport accessibility simulator. It demonstrates how regional travel-time improvements can change migration patterns and population distribution over time.

## Features

- Interactive regional network with editable travel times
- Baseline and upgraded-route population projections
- Adjustable projection period and annual migration rate
- Population trend chart and town-level outcome table
- No dependencies or build step

## Run locally

Open `index.html` directly in a browser, or serve the directory:

```sh
python3 -m http.server 4173
```

Then visit `http://localhost:4173`.

## Model assumptions

The model uses the shortest travel time through the network to calculate each town's accessibility. It combines destination population with travel distance and applies a simplified annual migration factor. The baseline run uses the original route times; the upgraded run applies the selected route improvement.
