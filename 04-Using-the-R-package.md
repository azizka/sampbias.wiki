#Installing sampbias
To install the *sampbias* R-package, you can either download the latest build version from the gitHub folder:

```r{}
install.packages("sampbias_0.1.0.zip", repos = NULL)
library(sampbias)
```

or use the `devtools` package to install directly from R:

```r{}
require(devtools)
install_github(repo = "azizka/sampbias")
library(sampbias)

#Input data
*Sampbias* calculates spatial bias in a species occurrence data set based on two input files:

1. A table of Species occurrence records
2. A set of geographical gazetteers

The example files for this tutorial are provided in the example_data folder and should be copied to the R working directory, before starting. You can find descriptions and help for all functions by typing `?Functionname`, for instance `?SamplingBias`.

##Species occurrence records
Species occurrences can be provided to *sampbias* as an R `data.frame`, which can be loaded from any table format .txt file. The minimum input file needed to run *sampbias* is a table with species occurrences including three columns named "species", "decimallongitude", "decimallatitude". *Sampbias* can also directly work with data downloaded from the Global Biodiversity Information Facility data portal (GBIF). We will use the records of mammals from Borneo provided in the sampbias folder (originally downloaded from GBIF [REFERENCE]) as example file throughout the tutorial. The file is also included as example data set in the package.

Text files can easily be loaded into R as data.frame using the `read.table()` function. 

```{r}
#loading a text file to R
occ <- read.table("mammals_borneo.csv", sep = "\t")
head(occ)
```
**Note**: *Sampbias* evaluates the bias by comparing to a random sampling, meaning that the tool is not designed for single species data sets, as distribution of the records might then reflect ecological preferences, but rather for multi-species data sets. In general, the more species and the more records, the more reliable the results will be.

##Geographic gazetteers
*Sampbias* evaluates the distribution of the sampled species occurrences in relation to geographic features that might bias sampling effort. These are generally related to accessibility or means of travel. *Sampbias* includes a set of sefault gazetteers for cities, airports, roads and rivers http://www.naturalearthdata.com/downloads/, which can give fair estimates of bias for large and medium scale analyses. These are  used by default, if no other gazetteers are provided by the user. However, these defaults include major features only and if available high resolution user-provided gazetteers are preferable.

Any number of gazetteers can be provided to *sampbias* via the `gaz` argument as a list of `SpatialPointsDataFrame` and `SpatialLinesDataFrame` objects. These objects can easily be loaded into R from standard shape files using the `maptools` package: 

```r{}
require(maptools)

cit <- readShapeSpatial("Borneo_major_cities.shp")
roa <- readShapeSpatial("Borneo_major_roads.shp")

gazetteers <- list(cities = cit,
                   roads = roa)
```
See [here](https://cran.r-project.org/web/packages/sp/vignettes/intro_sp.pdf) and `?SpatialPointsDataFrame` or `?SpatialLinesDataFrame` on how to create a SpatialObjects from tables of coordinates.

#Running an analysis
A sampbias analyses is run in one line of code via the `SamplingBias` function:

```{r}
bias.out <- SamplingBias(x = occ, gaz = gazetteers)
```

In addition to the input from above, `SamplingBias` offers a set of options to customize analyses, of which the most important ones are shown in Tbale 1. See `?SamplingBias` for a detailed description of all options.


|Option | Description|
|---|---|
|res|the raster resolution for the distance calculation to the geographic features and the data visualization in decimal degrees. The default is to one degree, but higher resolution will be desirable for most analyses. Res together with the extent of the input data determine computation time and memory requirements.|
|convexhull|logical. If TRUE, the empirical distribution (and the output maps) is restricted to cells within a convex hull polygon around \code{x}. If FALSE a rectangle around \code{x} is used.  Default = FALSE.|
|terrestrial|logical. If TRUE, the empirical distribution (and the output maps) are restricted to terrestrial areas.  Default = TRUE.|
|biasdist|numerical.  A vector indicating the distance at which the average bias should be calculated for the output table (in meters). Can also be a single number. Default = c(0, 10000).|

#Output
The output of `SamplingBias` is a list of different R objects. 

|Object|Description|
|---|---|




The package includes summary and plot methods for an easy exploration of the results.

```r{}
summary(bias.out)
plot(bias.out)
```
The plot function creates a set of publication level plots using the `ggplot2` package, including the number of occurrence per gridcell, the number of species per gridcell, a visualization of the bias for all gazetteers provided and the average bias of all gazetteers. To write the plots to a file, use `pdf` and `dev.off`:

```r{}
pdf("Your_file_name.pdf")
plot(bias.out)
dev.off()
```
#References
Example Occurrences:
Default gazetteers:



