The first question to address is - *"what is the greenest city in the USA?"*. After that of course comes more questions, like *"what is the least green city in the USA?"*. After identifying these I can make a map of the NDVI data so that the picture can be filled out, more so than just the mean NDVI value.

Having the NDVI data for 2013 also allows me to see about changes in 'greenness' over the last 5 years. The change in NDVI can be calculated, see what cities have increased or decreased in 'green'. Looking at the cities that had the biggest increase and decrease might show something interesting.

Looking at the greenest cities I can also see how they changed from 2013. That will be interesting.

## Maps

It would be nice to have maps of all the cities for 2018 green. That might be a good deal of work, maybe just the top 3 to start would be good.

Some sort of interactive map would be good for showing the change in green from 2013 to 2018. Kind of like forest loss, but green loss/gain. Perhaps a slider or animation.

A static map of change could be done with per pixel calculation of change. Again that is like forest loss maps.

## Precipitation

Rain is a cause of greenness, so it might be good to know if 2013 or 2018 were anomaly years for precipitation. An unusually low amount of precipitation would lead to reduced NDVI, as opposed to land conversion. This could be fetched per city. It could also be compared to the 30-year mean from PRISM climate data. So I would need - 
- PRISM mean precipitation
- 2013 annual
- 2018 annual