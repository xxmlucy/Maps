<div align="center">

# Maps

Restaurant clustering and rating prediction on Yelp data from Berkeley, CA

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Course](https://img.shields.io/badge/UC%20Berkeley-CS%2088-003262)
![Term](https://img.shields.io/badge/Fall-2021-FDB515)

<img src="docs/images/voronoi.png" alt="Voronoi diagram of Berkeley restaurants grouped into k-means clusters" width="600">

</div>

## Overview

Maps is a restaurant recommendation visualizer built on a Yelp dataset of 135
Berkeley restaurants. It groups restaurants by location with **k-means
clustering** and draws the result as a **Voronoi diagram** on a map, coloring
each region by a user's (actual or predicted) rating. I implemented the
clustering, the data abstractions and the search/rating pipeline in Python as
Project 1 of UC Berkeley's CS 88 (Fall 2021).

## Features

- **Data abstractions** for users, reviews and restaurants (`abstractions.py`),
  e.g. a restaurant's location, categories, price, ratings and mean rating.
- **k-means clustering** of restaurants by latitude/longitude: assign each
  restaurant to its closest centroid, recompute centroids, repeat until stable
  (`find_closest`, `group_by_centroid`, `find_centroid`, `k_means`).
- **Category search** (`-q Thai`, `-q Pizza`, ...) to restrict the map to one
  cuisine.
- **Rating prediction** (`-p`): fits a one-feature least-squares regression for
  each candidate feature (mean rating, price, number of ratings, latitude,
  longitude) and keeps the feature with the highest R². See the note below.
- **Interactive map**: results are written to `visualize/voronoi.json` and
  served on `localhost:8000` as a D3 Voronoi overlay.

## Demo

The image above shows restaurants around the UC Berkeley campus split into
k-means clusters; each dot is a restaurant, colored by cluster, and each cell
is the Voronoi region of a restaurant.

## How it works

1. `data/` loads `restaurants.json`, `reviews.json` and `users.json` (JSON Lines)
   into restaurant and user abstractions; `users/*.dat` hold sample user profiles.
2. `k_means` picks `k` random restaurants as initial centroids and alternates
   between grouping restaurants by nearest centroid and moving each centroid to
   the mean location of its cluster (at most 100 updates).
3. `best_predictor` / `rate_all` choose the regression feature with the best R²
   for a user and fill in ratings for restaurants the user hasn't reviewed.
4. `visualize.draw_map` assigns every restaurant to its nearest centroid, writes
   the JSON, and opens `visualize/voronoi.html` in a browser.

> **Note:** `find_predictor` (Question 7) is only partly implemented: it
> computes the sums Sxx, Syy and Sxy, but the coefficients `b`, `a` and R²
> are still the skeleton placeholders (`0`). So `-p` currently predicts 0 for
> every unreviewed restaurant. Clustering and search work fully.

## Project Structure

```
Maps/
├── maps/
│   ├── recommend.py      # k-means, rating prediction, search, CLI entry point
│   ├── abstractions.py   # user / review / restaurant data abstractions
│   ├── utils.py          # helpers: distance, mean, zip, enumerate, ...
│   ├── ucb.py            # course utility decorators (main, trace)
│   ├── data/             # Yelp JSON data + loader
│   ├── users/            # sample user profiles (*.dat)
│   └── visualize/        # D3 Voronoi map (HTML/JS) + local web server
├── docs/images/          # README images
└── archive/              # original autograder files, bytecode, old README
```

## Getting Started

Requires Python 3 (no third-party packages). Run from inside `maps/`, because
the program loads `data/`, `users/` and `visualize/` by relative path.

```bash
cd maps
python3 recommend.py -h                 # list options
python3 recommend.py -r                 # print all restaurant names
python3 recommend.py -u likes_southside -k 5     # cluster that user's restaurants into 5 groups
python3 recommend.py -q Thai -k 3       # cluster only Thai restaurants
```

Drawing a map starts a server on `localhost:8000` and opens the Voronoi page in
your browser. Sample users: `test_user`, `likes_everything`, `likes_expensive`,
`likes_southside`, `one_cluster`.

**Python version:** the CLI uses `random.sample` on a set, which Python 3.11+
rejects. Use Python 3.10 or earlier (e.g. `python3.10 recommend.py ...`). The
library functions themselves (`import recommend`) work on newer versions.

The base map loads the Google Maps JavaScript API without an API key, so the
map tiles may not render today; the D3 Voronoi overlay is drawn separately.

## Tech Stack

Python 3 (standard library only), D3.js, Google Maps JavaScript API.

## Acknowledgments

Built for **UC Berkeley CS 88 (Computational Structures in Data Science), Fall 2021**,
Project 1: Yelp Maps. Skeleton code, data, the visualization front end and the
demo image were provided by course staff; I implemented the project questions
in `utils.py`, `abstractions.py` and `recommend.py`.
