This page details how crossovers are identified and retrieved using with the OPS system. 

## views.py
### createPath()
The createPath() view is used to insert new flight-lines into the database. As part of this process, self and non-self intersecting crossovers are found.

### getCrossovers()
The getCrossovers() view is used to retrieve crossover data from the database.

### getCrossoversReport() 
The getCrossoversReport() view is used to generate a report with crossover information as a csv file that can be downloaded from the server. 

## Geoserver

### arctic/antarctic_app_crossover_errors Layers
There are 8 layers in Geoserver that have SQL views defined for crossover errors: (arctic,antarctic)_(rds,kuband,snow,accum)_crossover_errors.

### arctic/antarctic_crossover_errors Styled Layer Descriptors (SLD)
There are two .sld files that define the crossover_errors layers' style (one for each workspace: arctic and antarctic).

### More
* More to come!