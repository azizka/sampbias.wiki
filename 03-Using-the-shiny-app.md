The shiny version of *sampbias* is an app that can be accessed at https://azizka.shinyapps.io/sampbias/, or be downloaded locally from  "/app" in the main folder. The app has an easy to use graphical user interface which and is designed to give a overview on the sampling bias in a dataset and includes the main function of the Rpackage. 

Figure 1 one shows the app interface with the most important elements. To run an analyses, just upload a .csv file with occurrence information via the "File Input" drag menu (A), and the gazetteers using the "Gazetteer Input" menu (B). The occurrence file must be tab separated and include the column headers "species", "decimallongitude" and "decimallatitude", as for instance files downloaded from www.gbif.org. Currently only the default gazetteers available at https://github.com/azizka/sampbias/tree/master/shiny are implemented, for custom gazetteers, please refer to the R package. 

Once the input dataset and the gazeteers are loaded, the plot panel 1 (C) will show a rasterized image of the number of occurrence records, and plot panel 2 (D) will show a rasterized map of the number of species.






The radio buttons (B) allow to chose between among different analyses: showing number of occurrences per grid cell, number of species per gridcell, bias effect of airports, bias effect of cities, bias effect of rivers, bias effect of roads, average bias effect. The numeric input field, sets the resolution for the analyses (in decimal degrees lat/long). The results are displayed in the plot window (D). 







**Note:** The method is the same in the app as in the R package, but due to computational constraints the available options, the dataset size and the resolution in the app are limited. For large scale data sets and high resolution analyses the R-package is therefore preferable. Data upload is limited to 50MB