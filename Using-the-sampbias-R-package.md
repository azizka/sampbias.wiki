#Input data
##Species Occurrences
*Sampbias* calculates spatial bias based on an a data set of species occurrence points and geographical gazetteers. The minimum input file needed to run *sampbias* is a table with species occurrences including three columns named "species", "decimallongitude", "decimallatitude". A example file ("XXX") is provided in the main gitHub folder. 

```{r}
#loading 
occ <- read.csv()

head(occ)

```

Note: *Sampbias* evaluates the bias by comparing to a random sampling, meaning that the tool is not designed for single species data sets, as distribution of the records might then reflect ecological preferences, but rather for multi-species data sets. In general, the more species and the more records, the more reliable the results will be.


#Geographic gazetteers
Sampbias can directly work with data downloaded from the Global Biodiversity Information Facility data portal. The gazetteers can be provided as SpatialPointsDataframe or SpatialLinesDataframe as can be optained from any shape fiel vie the spe package. If no gazetteers are provided, sampbias will use large scale gazetteers for airport, city, river and road locations



#Running an analysis




#Output

##Format

##Understanding output

plotting and summary

