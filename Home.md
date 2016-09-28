#What is sampbias?

*Sampbias* is a statistical method to evaluate and visualize geographic sampling biases in species distribution datasets, implemented as an R package and graphical-user-interface shiny app (https://azizka.shinyapps.io/sampbias/).

#Description

Species occurrence data sets derived from biological collections or human observations are widely used in biological sciences, including ecology, conservation, systematics and evolution. However, such data are often geographically biased, with remote areas being strongly undersampled. Although spatial and taxonomic biases are widely recognised by the scientific community, few attempts have been made to quantify its strength and to discern among different sources of biases. The implications of not considering biases in biodiversity research have not yet been thoroughly assessed, but are likely to be substantial.   

*Sampbias* is a method and tool to 1) visualize the distribution of occurrence records and species in any user-provided data set, 2) quantify the biasing effect of geographic features related to human accessibility, such as proximity to airports, cities, rivers or roads, and 3) create publication-level graphs of these biasing effects in space.

*Sampbias* evaluates the biasing effect of geographic features by comparing the statistical distance distribution observed in a user-provided data set to a simulated distribution expected under random sampling. The method is scale independent, and any multi-species occurrence records can be tested against any set of geographic gazetteers (reliability increases with increasing data set size). Default large-scale gazetteers for airports, cities, rivers and roads are provided with the package. Species Occurrence data as downloaded from the data portal of the Global Biodiversity Information Facility (GBIF) can be directly used as input data for *sampbias*. The output of the package includes measures of bias effect, comparable between different gazetteers (e.g. comparing biasing effect of roads and rivers), different taxa (e.g. birds vs. flowering plants) and different data sets (e.g. specimens vs human observations).

The results of *sampbias* can be used to identify priority for further collection or digitization efforts, provide bias surfaces for species distribution modelling, or assess the reliability of scientific results based on publicly available species distribution data.

#Examples

Example datasets for the R package are provided in the example_data folder. Further explanations on how to use *sampbias* and the theoretical background can be found on the gitHub wiki page. A build version of the package can be downloaded form the repository, or directly from R using the code shown in the wiki and below. The graphical-user-interface-based shiny app can be accessed at (https://azizka.shinyapps.io/sampbias/).


#For the impatient

```{r}
#install the package
install.packages("devtools")
require("devtools")
install_github("azizka/sampbias")

#reading a csv file as downloaded from GBIF and provided in the example data folder
example.in <- read.csv("example_data/mammals_borneo_0008817-160822134323880.csv",sep = "\t")

#using the default gazetteers
example.out <- SamplingBias(x = example.in)

summary(example.out)
plot(example.out)

```