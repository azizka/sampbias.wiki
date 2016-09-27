#Input data
*Sampbias* calculates spatial bias in a species occurrence data set based on two input files:

1. A table of Species occurrence records
2. A set of geographical gazetteers

The example files for this tutorial are provided in the main git folder and should be copied to the R working directory, before starting. You can find descriptions and help for all functions by typing `?Functionname`, for instance `?SamplingBias`.

###Species occurrence records
Species occurrences can be provided to *sampbias* as an R `data.frame`, which can be loaded from any table format .txt file. The minimum input file needed to run *sampbias* is a table with species occurrences including three columns named "species", "decimallongitude", "decimallatitude". *Sampbias* can also directly work with data downloaded from the Global Biodiversity Information Facility data portal (GBIF). We will use the records of mammals from Borneo provided in the sampbias folder (originally downloaded from GBIF [REFERENCE]) as example file throughout the tutorial. The file is also included as example data set in the package.

Text files can easily be loaded into R as data.frame using the `read.table()` function. 

```{r}
#loading a text file to R
occ <- read.table()
head(occ)

```
**Note**: *Sampbias* evaluates the bias by comparing to a random sampling, meaning that the tool is not designed for single species data sets, as distribution of the records might then reflect ecological preferences, but rather for multi-species data sets. In general, the more species and the more records, the more reliable the results will be.

###Geographic gazetteers
*Sampbias* evaluates the distribution of the sampled species occurrences in relation to geographic features that might bias sampling effort. These are generally related to accessibility or means of travel. *Sampbias* includes a set of sefault gazetteers for cities, airports, roads and rivers (as provided by ), which can give fair estimates of bias for large and medium scale analyses. These are  used by default, if no other gazetteers are provided by the user. However, these defaults include major features only and if available high resolution user-provided gazetteers are preferable.

Any number of gazetteers can be provided to *sampbias* via the `gaz` argument as a list of `SpatialPointsDataFrame` and `SpatialLinesDataFrame` objects. These objects can easily be loaded into R from standard shape files using the `sp` package: 

```r{}
require(sp)

cit <- readShapeSpatial("")
roa <- readShapeSpatial("")

gazetteers <- list(cities = cit,
                   roads = roa)
```
See [here](https://cran.r-project.org/web/packages/sp/vignettes/intro_sp.pdf) and `?SpatialPointsDataFrame` or `?SpatialLinesDataFrame` on how to create a SpatialObjects from tables of coordinates.


#Running an analysis
A sampbias analyses is run in one line of code via the `SamplingBias` function:

```{r}
SamplingBias(x = occ, gaz = gazetteers)
```

In addition to the input from above, `SamplingBias` offers a set of options to customize analyses which are critical for the results.


|Option | Description|
|---|---|
|res||
|buffer||
|convexhull||
|binsize||
|biasdist||
|terrestrial||
|ncores|The number of cores used for parallel computing. Must be lower than the available number of cores. Not finally implemented in version 0.1.0.|
|plotextra||
|plotextrafile|The full path where the extra plot should be saved.|
|verbose|If true the function reports progress, which is recommendable for large datasets.|



#Output

##Format

##Understanding output

plotting and summary

