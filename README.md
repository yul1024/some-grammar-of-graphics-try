# The Grammar of Graphics

$$
Graph = \{Data, Trans, Scale, Coord, Geom, Stat, \}
$$

$$
Visual = f(Data, Mapping)
$$


## Separation of Concerns

Data Logic

Presentation Logic

immutability and idempotence


## Pipeline

raw --pre-processing--> tidy data (long format) --statistical transformation--> ready-to-plot

- input: tidy data
- binding
- transformation
- rendering


## GG Layer

- Data
- Aesthetics
- Geometries
- Facets
- Statistics
- Coordinates
- Themes


## Implementation

- ggplot (r)
- plotnine
- lets-plot
- altair (vega-lite)
- seaborn object
- observable plot (js)

