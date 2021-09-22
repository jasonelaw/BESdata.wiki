Welcome to the BESdata wiki! The BESdata R package gives users at the City of Portland's Bureau of Environmental Services access to environmental monitoring data resources distributed across several data systems. The BESdata API consists of functions that map to monitoring data resources available from these systems. Each function returns one or more objects, stored in a [tibble](https://tibble.tidyverse.org/), one object per row. Objects that represent the same resource are standardized so that they all have the same core set of attributes even though these systems rarely store the data with standard attributes.

# API
The BESdata API has the following core functions 
* `monitoring_project(x, ...)`
* `monitoring_location(x, ...)` returns one or more [[Monitoring Location|Monitoring-Location-Object]] objects
* `observation(x, ...)` 
* `timeseries(x, ...)` returns one or more [[Timeseries|Timeseries]] objects
* `samples(x, ...)` returns one or more [[Sample|Sample]] objects
* `analyses(x, ...)` returns one or more [[Analysis|Analysis]] objects
* `events(x, ...)` returns one or more [[Event|Event]] objectsns 

# Data Sources
The BESdata package allows access to data resources from these BES sources:
* [[Janus|Home#Janus]]
* [[Aquarius|Home#Aquarius]] 
* [[Neptune|Home#Neptune]]
* [[Watershed|Home#Neptune]]

# Resources by Data Source
## Janus
Janus is the system that stores analytical chemistry data and temporary flow monitoring data collected by the Field Operations team. The resources available from Janus include:
* `monitoring_projects` 
* `monitoring_locations` 
* `samples`
* `events`
* `analyses`
* `timeseries`

## Neptune
Neptune is the name of the data system that stores data from our collection system and rain gauge network collected by the DANS team. The functions available for interacting with Neptune include:
* `monitoring_locations` returns one or more [[Monitoring Location|Monitoring-Location-Object]] objects.
* `timeseries` returns one or more [[Time Series|Time-Series]] objects

## Watershed
* `events` returns one or more [[Event|Time-Series]] objects
* `occurrences` returns one or more [[Occurrence|Occurrence]] objects

## Aquarius
* `monitoring_locations` [[Monitoring Location|Monitoring-Location-Object]]
* `field_visit` (Event)
* `timeseries` (Time Series)

