Welcome to the state-name-finder wiki!

## Setup
* Download State boundary geojson from https://opendata.arcgis.com/api/v3/datasets/ba24c0b6ade04b43aa1ca8dee504ee7e_0/downloads/data?format=geojson&spatialRefId=4326
* Download the jq tool from https://stedolan.github.io/jq/ 
* Convert the geojson 
`jq --compact-output ".features" India_States_ADM1_GADM.geojson > output.geojson`
* Import the data into mongo DB
`mongoimport --db geodata -c india_state --file "output.geojson" --jsonArray`


