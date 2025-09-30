# Tips & Tricks 

During much work with pyGETM both in relation to development but also making actual setups we run into issues/problems. This page is meant to be a collection of such issues/problems with solutions. 
The page is by definition work in progress and as such might start rather 'thin' - we hope it will expand in the future.

The page will divided into a number of topics and specific issues will be sorted accordingly.

### External dependencies for realistic setups

#### ERA5 and very low performance
ERA5 does not officially support download of data in NetCDF format (as of September 2025) but label it as experimental. During a major update of CDS the format changed and was moved from scale/offset shorts to compressed, chunked floats. Chunking is a topic of its own and it can have a very big impact on how data are read from disk - and hence on performance. We don't know how chunking is done at CDS - but for ERA5 data covering a fairly large part of the North Atlantic the simulation deterioated as getting data from disk took in the order of 80% of the total runtime.
A simple fix was to re-chunk the data:
```
nccopy -c valid_time/1,latitude/201,longitude/341 in.nc out.nc
```
Here the numbers 1, 201, 341 corresponds to the dimensions in the downloaded file. The resulting file will provide optimal access to the data on disk.
