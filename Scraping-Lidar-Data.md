A series of tutorials that demonstrate how to scrape a variety of LiDAR data sources.

While we don't require it, we encourage using JavaScript where possible.

These scripts help us download, process, and provide LiDAR data. If possible, these scripts should check if new data exists before proceeding.


## Process:
**See if anyone has done it. Is there any code on the internet that scrapes this data already? Can we reuse any of it?**
example: a minecraft project pulls LiDAR DSM tiles for the city of London: https://github.com/cgutteridge/geocraft/blob/master/lib/Elevation/UKDEFRA.pm

**Where does the data come from? Is it more easily available from another data source?**
example: USGS LiDAR tiles are accessible via the USGS entwine project in a format that we can use as-is: https://usgs.entwine.io/

**Can we find an index containing all of the tiles/links?**
example: The Guadalajara LiDAR portal keeps all of the tiles in a simple to use json: https://lidar.guadalajara.gob.mx/pointclouds/index/sources.json


### London
The London LiDAR data is hosted at https://environment.data.gov.uk/dataset/094d4ec8-4c21-4aa6-817f-b7e45843c5e0
There appears to be a WMS layer, pulling it into QGIS lets us query tiles and retrieve file names:
`TF6012nw_P_12533_20220205_20220205.laz	TF6012nw	05/02/2022	05/02/2022	7203337	0	Yes	0	Yes	GPS ABSOLUTE TIME	OSTN'15	OSGM'15	.\LAZ_Point_Archive\P_12500_12999\P_12533\TF6012nw_P_12533_20220205_20220205.laz	2022	230461	Polygon	249990.0001	1999.96	01/09/2022	Yes	P_12533`

There is a WMS client for node that may allow us to interface with this: https://www.npmjs.com/package/wms-client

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







### Guadalajara
Find the Guadalajara LiDAR data portal using google: https://lidar.guadalajara.gob.mx/
Open Chrome developer tools, and observe the network tab while reloading the page.
See if any of the loaded resources contain the data we're looking for.
Tile names are found in sources.json
Inspect code or use app to see if we can figure out where the tiles are stored.
Discover that they are downloadable by combining "https://lidar.guadalajara.gob.mx/pointclouds/index/source/" + tile_name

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

