#Input data
*Sampbias* calculates spatial bias in a species occurence dataset based on two input files:


1. A table of Species occurrence records
2. A set of geographical gazetteers

###Species occurrence records
Species occurrences can be provided to *sampbias* as an R `data.frame`, which can be loaded from any table format .txt file. The minimum input file needed to run *sampbias* is a table with species occurrences including three columns named "species", "decimallongitude", "decimallatitude". Sampbias can also directly work with data downloaded from the Global Biodiversity Information Facility data portal (GBIF). We will use the records of mammals from Borneo provided in the sampbias folder (originally downloaded from GBIF [REFERENCE]) as example file throughout the tutorial. The file is also included as example data set in the package.

Text files can easily be loaded into R as data.frame using the `read.table()` function. 

```{r}
#loading a text file to R
occ <- read.table()
head(occ)

```
**Note**: *Sampbias* evaluates the bias by comparing to a random sampling, meaning that the tool is not designed for single species data sets, as distribution of the records might then reflect ecological preferences, but rather for multi-species data sets. In general, the more species and the more records, the more reliable the results will be.

###Geographic gazetteers
The gazetteers can be provided as SpatialPointsDataframe or SpatialLinesDataframe as can be optained from any shape fiel vie the spe package. If no gazetteers are provided, sampbias will use large scale gazetteers for airport, city, river and road locations



#Running an analysis




#Output

##Format

##Understanding output

plotting and summary

