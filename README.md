# MOCK//PROJECTOR

A local-first JEE Main mock score projector.

## Run locally
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
```

## Data
Mock records are stored in this browser's local storage. Use **Settings → Export JSON** regularly to back them up. Importing a backup replaces the current dataset after validation.

## Scoring
Each subject uses +4 for correct, -1 for wrong, and 0 for unattempted. Accuracy is correct / attempted. Overall percentile is manually entered and is never predicted.

## Projection
The five scenario curves start at the latest actual mock and extend five mocks ahead. The statistical engine uses the latest five mocks, score trend, attempt trend, accuracy trend, and residual variability. Future percentile is deliberately not estimated.