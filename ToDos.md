# Todos

## Framework
* Build a new npm module that holds example graphs (keep pie and bar in this repo as examples)
* Refactor, clean up

## Existing Graphs (bar & pie)

### General
* Add tooltips
* Better labeling
* more parameters

### Pie
* Exit transition

### Bar
* Stacking

## New Graphs (in a new to-be-created-module)
* Line
* Area
* Scatter
* ...

# DONE
* ~~Make viewbox optional (i.e. be able to create fix-size-graphs)~~ -> We prefer to use e.g. bootstrap grids to control site layout. We believe that the layout of the page should not be driven by the graphs.
* ~~Provide a pub/sub mechanism~~ -> implemented (v0.0.6, using Reflux)