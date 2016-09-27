The shiny version of *sampbias* is an app that can either be downloaded locally from the "/app" directory, or be accessed at URL. The app has an easy to use graphical user interface, and is designed to give a overview on the sampling bias in a dataset. 

Figure 1 one shows the app interface with the most important elements. To run an analyses, just upload a .csv file with occurrence information via the drag menu (A). The app will automatically use the default gazetteers, for custom gazetteers, please refer to the R package. The radio buttons (B) allow to chose between among different analyses: showing number of occurrences per grid cell, number of species per gridcell, bias effect of airports, bias effect of cities, bias effect of rivers, bias effect of roads, average bias effect. The numeric input field, sets the resolution for the analyses (in decimal degrees lat/long). The results are displayed in the plot window (D). 







**Note:** The method is the same in the app as in the R package, but due to computational constraints the available options, the dataset size and the resolution in the app are limited. For large scale data sets and high resolution analyses the R-package is therefore preferable. Data upload is limited to 50MB