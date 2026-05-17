# Raw data folder

The raw data files are not included in the repo because of their size
(around 700 MB combined). You need to download them yourself from
[Inside Airbnb](https://insideairbnb.com/).

## Files I used (Madrid, snapshot of 14 September 2025)

| File | Size | Link |
|------|------|------|
| `listings.csv` (main file) | ~50 MB | [listings.csv.gz](https://data.insideairbnb.com/spain/comunidad-de-madrid/madrid/2025-09-14/data/listings.csv.gz) |
| `neighbourhoods.geojson` | ~400 KB | [neighbourhoods.geojson](https://data.insideairbnb.com/spain/comunidad-de-madrid/madrid/2025-09-14/visualisations/neighbourhoods.geojson) |
| `reviews.csv` (optional) | ~340 MB | [reviews.csv.gz](https://data.insideairbnb.com/spain/comunidad-de-madrid/madrid/2025-09-14/data/reviews.csv.gz) |
| `calendar.csv` (optional) | ~325 MB | [calendar.csv.gz](https://data.insideairbnb.com/spain/comunidad-de-madrid/madrid/2025-09-14/data/calendar.csv.gz) |

The `.gz` files need to be unzipped before use. On Mac/Linux you can use
`gunzip filename.csv.gz`. On Windows you can use 7-Zip.

Put the unzipped files in this folder (`data/raw/`).

## Note about the snapshot date

Inside Airbnb updates the data every few months. The snapshot date in the
URLs above (`2025-09-14`) is the one I used for this project. If you want to
reproduce the analysis with the exact same numbers, please use this same date.
If you want fresher data, check the current snapshot at
[insideairbnb.com/get-the-data](https://insideairbnb.com/get-the-data/) and
update the URLs.
