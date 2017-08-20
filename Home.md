Welcome to the Advanced-Databases-Project-using-Simba wiki!

The main goal of this project is to understand and implement spatial queries using [Simba](http://www.cs.utah.edu/~dongx/simba/): an Apache Spark framework extended with spatial capabilities.  

Description of datasets
The first dataset [POIs.tar.gz](http://www.cs.ucr.edu/~acald013/public/CS236/POIs.tar.gz) are Point-of-Interest (POI) locations around Beijing. The dataset was extracted from OpenStreetMap and it collects diverse amenities and shops around the city.  It shows the identification, longitude, latitude and a brief description of each POI.  

The second dataset [trajectories.tar.gz](http://www.cs.ucr.edu/~acald013/public/CS236/trajectories.tar.gz) are trajectories of moving entities around Beijing.  It was extracted from the GeoLife Project.  It collects the trajectory identification, sequence identification, longitude, latitude and time of each measurement.


The project has three parts.  
First, to get familiar with Simba and its R-tree implementation. 
A sample of the Beijing dataset (around 10% of the data) is used to create a R-tree index.  Then the bounding box of each partition are extracted. These represent each MBR and plot its associate rectangle.

For the second part, will answer the next spatial queries:  

A)Retrieve all the shops located inside the 3rd road ring of the city.  The coordinates which you should use are (-332729.310,4456050.000) and (-316725.862,4469518.966). 

B)How many objects (in average) are around 5 Km of the Beijing Capital International Airport (-302967.241,4481467.241) on Friday nights (between 8:00PM and 11:59PM). 

C)Using the same area of A, extract all the trajectory points inside the 3rd road ring. Then compute the aggregate per cell in a 500x500-meters grid which covers that area.  

D)During weekends, which are the top-10 more popular POIs in 2009.  Count as popular those POIs with objects around 100 meters.  The more objects around, more popular the place. 

For the third part, you will take the last two queries (C and D) and measure the Scaleup (execution time using increasing number of cores) and Speedup (execution time using N cores over execution time using 1 core) of them.  For C, you should use different values for the size of the grid (from 100 to 1000 meters).  For D, you should change the distance to each POI (from 10 to 100 meters).


