# glottolog-distances

Julia script to compute all between-languages great circle distances
in [Glottolog](https://glottolog.org/).

Version 5.4 of Glottolog is used (the latest version at the time of
this writing). Other versions can be used by a trivial modification
to the code: simply replace the URL of the languoid file.


## Requirements

- Julia 1.12.6
- internet connection (to download Glottolog)
- sufficient RAM (at least 16 GB recommended)
- about 3 GB of disk space


## Usage

```
cd jl
julia +1.12.6 distances.jl
```

This takes on the order of 5 minutes, depending on hardware,
assuming sufficient RAM is to hand. Speedups could in principle
be obtained by parallelizing the code. The normal use case, however,
is to compute the distances once rather than online, so the somewhat
slow execution is probably not an issue in practice.


## Output

There are 8,312 languages with geographical coordinates in Glottolog
(version 5.4). Thus there are 69,081,032 distances to compute. The output
is written by default into file `glottolog-distances.csv`. This
is about 2.7 GB large (!) and so is .gitignored. Smaller subsets are
provided for convenience:

- `glottolog-distances-under1000km.csv.gz`: all distances at most 1000 kilometres, as a gzipped CSV file
- `glottolog-distances-500closest.csv.gz`: distances to the 500 nearest neighbours, as a gzipped CSV file


## Output format

The output is a `DataFrame` with the following columns:

- `language_ID`: focal language's ID
- `neighbour_ID`: neighbouring language's ID
- `distance`: distance between focal and neighbour
- `rank`: distance-rank of the neighbour within the focal's set of neighbours


## Reading the output

Once the distances have been computed, they can be read into a Julia
session, e.g.:

```julia
using CSV, DataFrames
distances = CSV.read("../glottolog-distances.csv", DataFrame)
dist500 = CSV.read("../glottolog-distances-500closest.csv.gz", DataFrame)
```


