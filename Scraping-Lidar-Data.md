This wiki page is a work in progress, please update and add to it as needed. You can find help in the ["Processing LiDAR data for Equator"](https://discord.com/channels/798304474769784853/1032325983270879352/1032325983270879352) thread in the dev forum on the [Equator Mapping Community Discord server](https://discord.gg/PczvevS4nw)). This page contains a series of tutorials that demonstrate how to scrape a variety of LiDAR data sources. While we don't require it, we encourage using JavaScript where possible.

A "v1" script downloads LiDAR data. At "v2", the script should check if new data exists and replaces/updates the old data.

## Basic Process:
These steps are in a roughly logical order, they can be rearranged or skipped as you see fit.

**Can the data be downloaded easily? Some "geospatial data portals" offer easy 1-click downloads, FTP, or other methods that facilitate bulk downloading.**

**See if anyone has done it. Is there any code on the internet that scrapes this data already? Can we reuse any of it?**
example: a minecraft project pulls LiDAR DSM tiles for the city of London: https://github.com/cgutteridge/geocraft/blob/master/lib/Elevation/UKDEFRA.pm

**Where does the data come from? Is it more easily available from another data source?**
example: USGS LiDAR tiles are accessible via the USGS entwine project in a format that we can use as-is: https://usgs.entwine.io/

**Ask for the data. Is there a contact e-mail? Technical support? Phone number? See if you can reach out to the data provider. Explain to them that you are working on a project that requires all of their LiDAR data, and see if there's anything you can do on your end to make the process easier.**
example: in the past we have launched FTP servers and mailed hard drives to acquire data.

**Can we find an index containing all of the tiles/links?**
example: The Guadalajara LiDAR portal keeps all of the tiles in a simple to use json: https://lidar.guadalajara.gob.mx/pointclouds/index/sources.json

**Can we write a basic JavaScript script to download this list without interacting with a portal or manipulating APIs?**

**If not, can we write a basic automation script to manipulate the API/portal into providing all of the tiles over time?**


### London - status: it appears that the API will allow us to request data in chunks. We should reach out to the data provider (Defra?) to see if they can give us a "full download" account on their portal. Alternatively, we can write a script to chunk the country into a grid and request the data in batches.

The London LiDAR data is hosted at https://environment.data.gov.uk/dataset/094d4ec8-4c21-4aa6-817f-b7e45843c5e0
There appears to be a WMS layer, pulling it into QGIS lets us query tiles and retrieve file names:
`TF6012nw_P_12533_20220205_20220205.laz	TF6012nw	05/02/2022	05/02/2022	7203337	0	Yes	0	Yes	GPS ABSOLUTE TIME	OSTN'15	OSGM'15	.\LAZ_Point_Archive\P_12500_12999\P_12533\TF6012nw_P_12533_20220205_20220205.laz	2022	230461	Polygon	249990.0001	1999.96	01/09/2022	Yes	P_12533`

There is a WMS client for nodejs that may allow us to interface with this: https://www.npmjs.com/package/wms-client

The portal for downloading tiles is here:
https://environment.data.gov.uk/DefraDataDownload/?Mode=survey

After defining an area, the portal generates links for the downloads which likely expire:
https://environment.data.gov.uk/UserDownloads/interactive/b98170ab278e4aa6ba3fac97ca1c5bec195096/LIDARPC/LIDAR-LAZ-2017-TR15ne.zip
https://environment.data.gov.uk/UserDownloads/interactive/b98170ab278e4aa6ba3fac97ca1c5bec195096/LIDARPC/LIDAR-LAZ-2017-TR16se.zip
https://environment.data.gov.uk/UserDownloads/interactive/b98170ab278e4aa6ba3fac97ca1c5bec195096/LIDARPC/LIDAR-LAZ-2017-TR16sw.zip
etc

we try to brute force the download by changing the file name:
https://environment.data.gov.uk/UserDownloads/interactive/b98170ab278e4aa6ba3fac97ca1c5bec195096/LIDARPC/LIDAR-LAZ-2017-TR15se.zip

this results in a 404 as the portal did not generate download links for these assets.

So it looks like we will need to create a request to generate the list of download links first.

Looking at the network tab, we can see how the app works:

A "submitJob" request is made containing a shape that encompasses our requested tiles:
`https://environment.data.gov.uk/arcgis/rest/services/gp/DataDownload/GPServer/DataDownload/submitJob?f=json&SourceToken=&OutputFormat=0&RequestMode=SURVEY&AOI=%7B%22geometryType%22%3A%22esriGeometryPolygon%22%2C%22features%22%3A%5B%7B%22geometry%22%3A%7B%22rings%22%3A%5B%5B%5B601464.4297779363%2C162716.7351377539%5D%2C%5B607682.1505467113%2C163140.06931775558%5D%2C%5B607708.6089329614%2C157107.55725273144%5D%2C%5B601993.5975029385%2C156710.68145897985%5D%2C%5B601464.4297779363%2C162716.7351377539%5D%5D%5D%2C%22spatialReference%22%3A%7B%22wkid%22%3A27700%2C%22latestWkid%22%3A27700%7D%7D%7D%5D%2C%22sr%22%3A%7B%22wkid%22%3A27700%2C%22latestWkid%22%3A27700%7D%7D`

This request results in a job ID:
`{"jobId":"j45747055b49b498ab5c54b11b68fff44","jobStatus":"esriJobExecuting","messages":...`

Which is then polled via:
`https://environment.data.gov.uk/arcgis/rest/services/gp/DataDownload/GPServer/DataDownload/jobs/j45747055b49b498ab5c54b11b68fff44?f=json&dojo.preventCache=1666293485139`

until  `jobStatus = esriJobSucceeded`

Then the list of tiles is retrieved via:
`https://environment.data.gov.uk/arcgis/rest/services/gp/DataDownload/GPServer/DataDownload/jobs/j45747055b49b498ab5c54b11b68fff44/results/OutputResult?f=json&dojo.preventCache=1666293485317`

Which gives us a json file:
`https://environment.data.gov.uk/arcgis/rest/directories/arcgisjobs/gp/datadownload_gpserver/j45747055b49b498ab5c54b11b68fff44/scratch/results.json`
which contains the links to the lidar data.

Next steps:
* ~~Find out if we can request *all* of the data through this API~~ not possible: `The area you have selected is too large to be processed. Please select a smaller area, or do a Full download (if enabled).`
* ~~Brute force "this.canExtractFull" variable discovered in code.~~ didn't work, API checks user permissions and prevents full data request. we will likely need to write a script to 'scan' the map...
* Figure out how the datasets are divided/separated
* Write a script to download each dataset.

### Guadalajara v1 - current status: data has been downloaded, processed, and added to the database.

* Find the Guadalajara LiDAR data portal using google: https://lidar.guadalajara.gob.mx/
* Open Chrome developer tools, and observe the network tab while reloading the page.
* See if any of the loaded resources contain the data we're looking for.
* Tile names are found in sources.json
* Inspect code or use app to see if we can figure out where the tiles are stored.
* Discover that they are downloadable by combining "https://lidar.guadalajara.gob.mx/pointclouds/index/source/" + tile_name

```
const fs = require('fs');

//launch curl to download the sources.json index
require('child_process').execSync(
    'curl https://lidar.guadalajara.gob.mx/pointclouds/index/sources.json --output sources.json',
    {stdio: 'inherit'}
);

var data=fs.readFileSync('sources.json', 'utf8');
var words=JSON.parse(data);

//iterate through each object in sources.json
Object.entries(words.sources).forEach(obj => {
        //and launch curl to download each lidar file
        require('child_process').execSync(
                'curl https://lidar.guadalajara.gob.mx/pointclouds/index/source/' + obj[1].name + ' --output ' + obj[1].name,
                {stdio: 'inherit'}
        );
});

console.log(words.sources[0].name);
```

### Australia - status: the data provider has offered to provide the data via requestor-pays S3 buckets. we should try and take advantage of this by the end of the year!