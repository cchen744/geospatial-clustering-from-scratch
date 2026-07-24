# Geospatial Clustering & Vector Analysis

Geometric computing and spatial analysis in Python, featuring a **from-scratch
K-means implementation** applied to geotagged photo locations in New York City.

## Highlights

- **K-means built from scratch** — the complete assign/update loop, distance
  computation, and centroid recomputation written without `scikit-learn`, then run
  with k=3 on 500 geotagged photo locations
- **Vector geometry from first principles** — polygon area, centroid, and minimum
  bounding envelope derived directly from coordinate math
- **Shapely** — point/line/polygon construction and spatial predicates (within,
  intersects, contains, buffer, convex hull)
- **GeoPandas** — `GeoSeries`/`GeoDataFrame` operations, dissolves, and spatial joins

## What the clustering shows

Running the hand-written K-means on the NYC photo locations produces three spatially
coherent groups: one very compact cluster, one moderately compact, and one more
dispersed cluster with a few outliers — a clean demonstration that the from-scratch
algorithm recovers real spatial structure.

## Quick start

```bash
pip install -r requirements.txt
jupyter notebook spatial_clustering.ipynb
```

## Files

| Path | Purpose |
|------|---------|
| `spatial_clustering.ipynb` | Full analysis: vector geometry, Shapely, GeoPandas, K-means |
| `data/photo_locations_500.csv` | 500 geotagged photo locations (NYC) |
| `data/CityPop.csv` | World city population points used in the GeoPandas examples |

## Tech

Python · Shapely · GeoPandas · NumPy · pandas · matplotlib
