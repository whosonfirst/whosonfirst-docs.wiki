#The Issue

As outlined in [Issue #288](https://github.com/whosonfirst/whosonfirst-data/issues/288), a user reported an error Belgian search result data - the user reported the following:

> "..._data for Belgium is off, almost every address search will return the neighborhood as locality instead of the actual locality, which in this example should be “Schilde”. So every “city” is basically wrong for our country_." 

Yikes! This, in turn, means there is an underlying data issue and either WOF is (A.) missing administrative region records in Belgium or (B.) the geographic coverage of our current records is incorrect.

#locality vs localadmin

The user was reporting the issue from the Bergen `locality` and suggested the results should have actually returned Schilde. At first glance, this was thought to be an issue of modifying our current locality geometries. Though, after researching the issue, it was determined that the cause of the incorrect search results was actually due to a lack of `localadmin` records in Belgium. The `localadmin` records were more or less correct in terms of geographic coverage, but the new `localadmin` records would correct the user's issue by returning "Schilde" in search results.

WOF had records for `neighbourhood`, `locality`, `region`, and `county` areas. The first step is to gather and view these geojson records in QGIS in Belgium using the [wof-to-feature-collection](https://github.com/whosonfirst/py-mapzen-whosonfirst-utils/blob/master/scripts/wof-csv-to-feature-collection) script. The blue-ish polygons below represent the `locality` records in the WOF repository that we are concerned with (the layer that the user referred to in the initial issue). 

<img width="700" alt="screen shot 2016-05-26 at 10 11 06 am" src="https://cloud.githubusercontent.com/assets/18567700/15583360/4ae7f46c-232a-11e6-8e3f-80247be33fb4.png">

#Gathering Data and an Open License

The first step in creating these new `localadmin` records is gathering the data from an official source with an open license. Unfortunately, the Belgian government does not have an official agency that provides open geo-data for public use. However, the Flemmish government does provide [open `localadmin` records](http://www.geopunt.be/download?container=referentiebestand-gemeenten&title=Voorlopig%20referentiebestand%20gemeentegrenzen) for the northern half (minus the Brussels metro area) of Belgium. For a final sanity check, the new `localadmin` records were added as a new layer in the QGIS document to verify the new Schilde `localadmin` covers the area as outlined in the user report - success!

<img width="700" alt="screen shot 2016-05-26 at 11 01 35 am" src="https://cloud.githubusercontent.com/assets/18567700/15584927/a7d692ee-2331-11e6-8538-8ce0d71b7fe2.png">


#Source Creation

After gathering the open data, projecting and testing the data in QGIS, and saving the open license files, a new source record was needed. As is the case with all [WOF sources](https://github.com/whosonfirst/whosonfirst-sources/tree/master/sources), a [new json](https://github.com/whosonfirst/whosonfirst-sources/blob/master/sources/begov.json) was needed for the Belgian government source. This is an important step in documenting where our data comes from; it records where the open license can be found and it creates a new prefix for the field tags that will be used in the records' geojsons. 

The new source json is formatted as follows:

>* "id": 01234567,
* "fullname": "Organization or Agency Name",
* "name": "govname",
* "prefix": "govname",
* "key":"id",
* "url": "www.website-url.com",
* "license": "www.website-url.com/licenselocation",
* "description": ""

The `id:` field needs to be populated by a new [Brooklyn Integer](http://www.brooklynintegers.com/).

The `name` and `prefix` fields are a four or five character descriptor for the data source. In the case of Belgium, "begov" was used.

The `key` field should always be populated with "id".

#Standardizing Data for WOF

The attribute fields are shown in the first screenshot below. These attributes needed to be converted into a WOF-readable format. Essentially, the new attribute fields will be converted to lowercase characters and the prefix of `begov:` (created in our new source json) will be appended to each. Additionally, since the data source included a transliterated ASCII name of each record, a new `wof:name` field was created equal to the `NAAM` field.

It is important to keep as much of the original data as possible - WOF is concerned with retaining as much of the original data as possible in case it is needed in the future.

#### Attribute fields from original source: 
<img width="1000" alt="screen shot 2016-05-26 at 10 50 26 am" src="https://cloud.githubusercontent.com/assets/18567700/15584537/d9a40e2a-232f-11e6-8efb-40cd2a9417eb.png">

#### Attribute fields after standardizing to WOF format:
<img width="1000" alt="screen shot 2016-05-26 at 10 51 37 am" src="https://cloud.githubusercontent.com/assets/18567700/15584539/db48e3f4-232f-11e6-9a20-a3acc8cf482f.png">

This work was done in a text editor using the Find and Replace function, but new fields could have been created within QGIS. To do this, a new column could be created and the Field Calculator could populate the new column's values with values of the old column.

#Off to the S3 Dropbox We Go

Once the new geojson file of Belgian `localadmin` records was created, the file was placed into the [AWS S3 Dropbox](https://whosonfirst.mapzen.com.s3.amazonaws.com/misc/Issue288_Bel_localadmin_import.geojson) for integration into WOF. 

_(More information to come in this section)_



*Note that the process outlined in this wiki entry was duplicated for importing localadmin records for Finland.