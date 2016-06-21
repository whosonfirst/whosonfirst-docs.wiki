The [Who's On First](https://whosonfirst.mapzen.com/) project is not pretending to be the authority of truth, but rather a home for data from various sources and a project that we hope generates discussion. The Who's on First gazetteer houses data for many geographies, including counties (which parent cities), cities (which parent microhoods, neighbourhoods, and macrohoods). Neighbourhoods are the places where we live and work in cities; _the more neighbourhood data, the better._

**Our Audience:** Those who care about neighbourhoods and have a few hours to a few days to spend diving into QGIS. 

**Your Skills/Experience:** This tutorial was written with the intermediate to advanced GIS user in mind. While this tutorial tries to explain the editing process in detail, some information may not be immediately clear to a beginning user.

**Why are neighbourhoods important to mapping?**

* **Labelling.** When we use a mapping application, we want neighbourhoods to be labeled on the map (in the right place and at the right zoom).
* **Ability to search.** Neighbourhoods should be searchable (with the ability to know how large the feature is and fit it into view).
* **Browsing venues.** We should be able to browse venues by neighbourhood.

![San Francisco, CA](https://mapzen-assets.s3.amazonaws.com/images/sf-neighbourhood-updates/1.jpg)
_Photo Credit: [Travis Wise, Flickr](https://www.flickr.com/photos/photographingtravis/15876578760/in/photolist-qbXBJy-wS7pFF-2XzRnL-HbtCbX-rbmAJj-7dPz43-9Py6me-hEkAuS-8gihrC-8BCzsr-uVZPsT-92LBPi-Ecaiho-HDBW9C-7dPw9s-exakrT-dNzgiu-aJaiTz-nK4F3y-FtbMW-bywi7N-hzeCpW-8HXuPC-jeVkWQ-uiA2S7-pzMxbL-bjH5AC-bsyv8U-keLDPc-gWDhS-xadSek-nQz7At-brj2fe-wuPTK4-4856y6-pdYCPT-wSCsAz-FtesM-7j84Hs-dqBe97-5RT97n-fzhNSx-4heGvv-fKii4T-nqgSDG-xpnL1d-dHcAn7-pQYC72-9wduZD-wuF3bm_)_

It is important to understand where [placetypes](https://github.co
 m/whosonfirst/whosonfirst-placetypes) fall within the Who's On First hierarchy. Microhoods, neighbourhoods, and macrohoods are described below:

* **Neighbourhoods:** A centralized community within a larger city, town, or borough.
* **Macrohoods:** A grouping of neighbourhoods within a larger city, town, or borough.
* **Microhoods:** A geographically localized sub-section of a neighbourhood.

This tutorial addresses the issues we found with San Francisco's neighbourhoods and describes our workflow we took in fixing them. In the end, we hope you can follow along and edit neighbourhoods for your own city!

**Key terms:**

- **Significant Event** _Defined [here](https://github.com/whosonfirst/whosonfirst-docs/wiki/What-is-a-Significant-Event%3F)._
- **Concordance** _Identifying equivalence between features in two dataset, useful for data joins._
- **Deprecating** _Keeping a Who's on First record's attributes and geometry intact, but removing it from search results and other Mapzen services._
- **Supersedes, Superseded_by** _Linking record A to record B and vice versa, usually after deprecating one record._
- **Record** _A single file (.geojson or .shp) in the Who's On First repository._
- **Geometry** _The shape of a Who's on First record._
- **Attribute Table** _A table of cells in QGIS that are joined or related to geographic data._
- **Metafiles** _Files generated programtically that are meant to be updated as the underlying Who's On First (WOF) is updated and used to perform targeted lookups against the entire WOF dataset. A **large** list of all the neighbourhoods in the world._
- **Point in Polygon (PIP)** _A system that asks whether a given point in the plane lies inside, outside, or on the boundary of a polygon._
- **Hierarchy** _A top-down list of [placetypes](https://github.com/whosonfirst/whosonfirst-placetypes)._
- **Who's on First (WOF)** _A gazetteer of places._
- **Zetashapes** _A source of machine-generated US neighbourhood polygons derived from geotags on flickr photos: [zetashapes.com](https://www.zetashapes.com)_
- **Quattroshapes** _A global polygon gazetteer: [quattroshapes.com](https://www.quattroshapes.com). Similar to Zetashapes, but more pixelated._
- **Open License** _A license that that allows for free distribution of data, usually called a CC-BY license_
- **Brooklyn Integer** _An independently owned and operated integer-as-a-service provider. Creates  a unique 8-digit or 9-digit integer that we use as unique identifier (ID) for records._
- **Utils and Scripts** _Open source tools developed by Mapzen to gather data from the Who's on First project and save locally._
- **Repositories (repos)** _A digital directory or storage space where you can access your project, its files, and all the versions of its files that Git saves._
- **Cloning** _GitHub speak for copying a repository to your local machine. Allows a user to work remotely._
- **QGIS** _An free and open source Geographic Information System. [Download Link](http://www.qgis.org/en/site/)_.

**What are your options when updating neighbourhoods?**

* Notice just one neighbourhood that needs cleaning up? File a [Github issue](https://github.com/whosonfirst/whosonfirst-data/issues), or [email us](stephen.epps@mapzen.com). See something, say something.
* Notice an open dataset of administrative data? Open an [issue](https://github.com/whosonfirst/whosonfirst-data/issues/new) in our Who's on First repository. Please include as much information about your data source as possible.
* Still interested but confused about all this Github and WOF-isms? We can send you a "starter kit" that includes your requested neighbourhoods. [Email us](stephen.epps@mapzen.com).
* Follow the instructions below and send us a [pull request](https://github.com/whosonfirst/whosonfirst-data/pulls).

##The Issue

We received a [report](https://github.com/whosonfirst/whosonfirst-data/issues/125) in the [Who's On First Data GitHub repository](https://github.com/whosonfirst/whosonfirst-data) that the shape of San Francisco’s Golden Gate Park neighbourhood was both too small and extended into adjacent neighbourhoods. While researching online sources for a better shape, we noticed that most adjacent neighbourhood shapes in Who’s On First could also be improved to align better with the road network and local expectations. After researching Who's on First neighbourhood shapes with online sources, we downloaded neighbourhood shapes for San Francisco from SF OpenData to compare with the neighbourhood records in our Who's On First repository. We then filed a [new issue](https://github.com/whosonfirst/whosonfirst-data/issues/316).

Before we begin, it is important to understand where Who's On First neighbourhood records came from and how the geometries were generated.

Typically, Who’s On First sources [Quattroshapes](www.quattroshapes.com) geometries for most neighbourhoods globally. However, many neighbourhoods in the United States, including San Francisco, source their default geometry from [Zetashapes](www.zetashapes.com). The Zetashapes project follows the same basic principles as Quattroshapes, but builds shapes up from Census 2010 features and can draw shapes that are too big, small, or just plain weird. We’ve seen problems with shapes extending in the water and far out into neighboring rural areas. This technique is responsible for the issues that we are correcting in San Francisco.

Drawing neighbourhood shapes is a tricky business. Strangers generally agree on what a neighbourhood is named and its rough shape, but even good friends can argue vehemently about where one neighbourhood ends and another begins - even if there are hard edges between neighbourhoods or they should overlap. Recognizing this, Who’s On First allows multiple alternate geometries for a place, but for practical reasons we need to set just one shape as the default geometry.

**To clean up our neighbourhood geometries, we needed to take five steps:**

* **First step?** _Review Who's On First records for your locality. Get a sense of where they could be improved and where they are acceptable._
* **Second step?** _Research other neighbourhood sources on the internet, or draw your own from scratch._
* **Third step?** _Download authoritative neighbourhood geometries from a reliable, open license data source for your locality._
* **Fourth step?** _Compare Who's On First records with authoritative neighbourhood geometries. Things to think about: Is the number of neighbourhood records similar? Are the shapes similar or better?_
* **Fifth step?** _Update records, either though a clean import or creating a new hybrid using the best of both (and your local knowledge)._

##1: Gathering the WOF Inventory

If you'd like to bypass this step, Mapzen is happy to send you a "starter kit" with a .geojson file that includes Who's on First neighbourhods records for your requested locality (please [email us](stephen.epps@mapzen.com)). However, if you do want to build from source...

* Run `git checkout` the [Who's On First Data repository](www.github.com/whosonfirst/whosonfirst-data) and [Who's On First Utils repository](https://github.com/whosonfirst/py-mapzen-whosonfirst-utils/tree/master/scripts). _Note the PATH of those repos, and update in the script snippet below._
* Run the `install` script in Who's On First Utils repository.
* Then, do the following...

Enter the following string in the terminal from the whosonfirst-utils repository's `scripts` folder, we are able to download San Francisco's neighbourhoods as a .geojson file:

>_python wof-csv-to-feature-collection -p /usr/local/mapzen/whosonfirst-data/data -c /usr/local/mapzen/whosonfirst-data/meta/wof-neighbourhood-latest.csv -o ~/Desktop/SFNeighbourhoods.geojson --slim --slim-template full -f 85922583_

_Note: The trailing number `85922583` at the end of this script is the Who's On First ID for [San Francisco](https://whosonfirst.mapzen.com/spelunker/id/85922583/#10/37.7850/-122.7278). When running this script, make sure to update that ID with whatever record you need neighbourhood geometries for. An ID is a unique identifier for records in Who's on First. Each record in Who's on First has an ID. To find the ID for your city, seach the [Spelunker](https://whosonfirst.mapzen.com/spelunker) and copy the ID._

**Voilà!** We have a .geojson of Who's On First neighbourhood records in San Francisco!

To better understand what we're requesting of our command (below), here is a breakdown of exactly what is included:

<img width="600" alt="San Francisco neighbourhood records in Who's On First" src="https://mapzen-assets.s3.amazonaws.com/images/sf-neighbourhood-updates/terminal_shot.png">

_Photo: Data collection script in the terminal._

* **`python`**  Used to envoke python
* **`wof-csv-to-feature-collection`**  The python script you are envoking to collect WOF records
* **`-p /usr/local/mapzen/whosonfirst-data/data`** sets the path to the local copy of all the WOF data. You will need to update this path depending on where you checked the file out.
* **`-c /usr/local/mapzen/whosonfirst-data/meta/wof-neighbourhood-latest.csv`** The metafile for the placetype you are interested in, in this case neighbourhood. You will need to update this path depending on where you checked the file out.
* **`-o ~/Desktop/SFNeighbourhoods.geojson`** Your output file
* **`--slim`** Option parser to limit property export to subset (roughly those in the CSV file) and reduce file size
* **`--slim-template`** Option parser to trim key names to fit Esri Shapefile format (8 charachter length limit)
* **`full`** Return all attribute fields
* **`-f 85922583`** ID of the locality you need neighbourhood records for, found by searching our [Spelunker](https://whosonfirst.mapzen.com/spelunker)

From the Who's On First repository for San Francisco, a total of **156** records for neighbourhoods were collected. QGIS was used to preview Who’s On First neighbourhood shapes (below). 

<img width="600" alt="San Francisco neighbourhood records in Who's On First" src="https://mapzen-assets.s3.amazonaws.com/images/sf-neighbourhood-updates/bay_overview1.png">

_Photo: San Francisco neighbourhood records in comparison to the San Francisco Bay Area._

<img width="600" alt="San Francisco neighbourhood records in Who's On First" src="https://mapzen-assets.s3.amazonaws.com/images/sf-neighbourhood-updates/wof_closeup.png">

_Photo: San Francisco neighbourhood records in Who's On First._

You might notice the general shape of San Francisco present in the above image, but it's a bit tough to make out because many neighbourhood geometries extend into San Francisco Bay. Additionally, many of these Who's On First neighbourhood shapes cross into what most people would consider a different neighbourhood, and, in two cases, include areas in different counties. The good news? The majority of these neighbourhood records contain usable information in their Who's On First attribute fields.

We have detailed polygon shapes for most but not all neighbourhoods, but for a handful we only know the name and the approximate point representing the label centroid. We need to establish a concordance between all Who's on First records, points and polygons - please add polygons! 

##2: Research Sources

##3: SF OpenData

In this section, you will :

- **Find** new data to import
- **Verify** open license
- **Download** data
- **Open** your data in QGIS
- **Begin comparison** with existing Who's on First records


Because Who’s On First is liberally licensed open data, we must be selective about adding new data. We either need to find a new source that is open data with a CC-BY or CC-0 license that allows commercial and derivative works or create new shapes based on local knowledge and by cross-referencing multiple sources. Ideally, this new source should be an improvement over what Who’s On First already knows about the place!

The City and County of San Francisco hosts various [neighbourhood-related shapefiles](https://data.sfgov.org/Geographic-Locations-and-Boundaries/SF-Find-Neighborhoods/pty2-tcw4) through it's OpenData portal, so we had a few options in which neighbourhood dataset we would choose to import to Who's On First. 

Just because your locality hosts a neighbourhood dataset, does not mean the neighbourhood geometries are useable For example, planning departments often group neighbourhoods together for city planning purposes; you can start with these geometries, but they should be double-checked before import. For instance, if a shape is named _Name 1_, _Name 2_, and _Name 3_, it should probably be split into three polygons before import, one for each neighbourhood.

We did not choose the Planning Department shapes, as those were too coarse and used more for statistical groupings (there weren’t as many neighbourhoods as we had already, and their shapes were way too big, more like macrohoods). The Mayor’s Office geometries were built to match local expectations and there was a similar number of places to what was in Who’s On First. Their colloquial shapes matched up with what we thought they should like as San Francisco locals.

Once we verified the data was provided through an [open license](https://data.sfgov.org/terms-of-use), we created a [new source](https://github.com/whosonfirst/whosonfirst-sources/blob/master/sources/sfgov.json), `sfgov`, in our [sources repository](https://github.com/whosonfirst/whosonfirst-sources/tree/master/sources). This dataset was then downloaded and placed into a new QGIS document to compare to the geometries of Who's On First records (below). 

<img width="600" alt="SF OpenData neighbourhood data projected in QGIS" src="https://mapzen-assets.s3.amazonaws.com/images/sf-neighbourhood-updates/sf_opendata.png">

_Photo: SF OpenData neighbourhood data projected in QGIS._

Now that we have both datasets, let's compare (below).

<img width="600" alt="SF OpenData neighbourhood data projected in QGIS" src="https://mapzen-assets.s3.amazonaws.com/images/sf-neighbourhood-updates/gis_closeup.gif">

_Photo: Comparison of SF OpenData neighbourhoods and WOF records, projected in QGIS._

How clean! Now that we have Who's On First data and data provided by the City of San Francisco, we can begin reconciling the two datasets and joining attributes. We will join the two datasets based on a common attribute; in this case the `wof:name` field from the Who's On First data was joined to the SF OpenData's `name` field. The join tool in QGIS can be found by navigating to the properties of the WOF .geojson layer and clicking the "Join" option (below).

<img width="600" alt="Join Properties tab in QGIS" src="https://mapzen-assets.s3.amazonaws.com/images/sf-neighbourhood-updates/5.png">

_Photo: Join Properties tool in QGIS._

In an ideal world, all Who's on First records would join cleanly to SF OpenData records, but that was not the case. This join method worked for the most part, but because the spellings are not identical between each of the attribute tables, this join needs to be verified and improved by hand. For example, QGIS's join tool did not map a value of `Haight Ashbury` to a value of `Haight-Ashbury` or a value of `Mission District` to a value of `Mission`. As described below, it's not a matter of which name field is "more correct", but a matter of importing additional names from your authoritative source while preserving the existing `wof:name` in a `eng_x_variant` name field.

Alternately, we could perform this join based on localtion, instead of an attribute field. QGIS has functionality to perform a spatial join ([some documentation here](http://www.qgistutorials.com/en/docs/performing_spatial_joins.html)), which would be helpful if our Who's on First geometries were geographically similar to our administrative data. However, because our geometries in San Francisco overlap substantially with the SF OpenData geometries, an attribute join is more likely to give us matching records between the two datasets. If you are unsure of which join is best for your locality, give them both a try and compare the results.

Who's On First | SF OpenData | Note 
---|---|---
Alamo Square | Alamo Square | _in both, great!_
Anza Vista | Anza Vista | _in both, great!_
Baja Noe |  | _no match, no alternate name spelling, WOF only_
 | Bret Harte | _no WOF record, let's research._
Haight Ashbury | | _no name match, but does have alternate name: `Haight-Ashbury`_
Cathedral Hill | Cathedral Hill | _in both, great!_

_Photo: Comparison of WOF and SF OpenData name attributes._

This method assigned `wof:id` values to each SF OpenData record that joined to a Who's on First record. After comparing, *96* of *117* new SF OpenData records were assigned a `wof:id`. With the records that did not join based on the `name` field join, we will have to reconcile, adding the `wof:id` manually whenever possible.

<img width="300" alt="Attributes table after joining datasets" src="https://mapzen-assets.s3.amazonaws.com/images/sf-neighbourhood-updates/joined_attributes.png">

_Photo: SF OpenData attibute table after joining datasets._

Examples of neighbourhoods that Who's On First did not have at the time of import are `Bret Harte` and `Candlestick Point SRA` (meaning these records will need a new WOF ID). Since these neighbourhoods were not in the Who's on First database, we should consider importing them as new neighbourhood records.

##4: Reconciliation

###Modifying SF OpenData

Before importing the city-provided geometries, it is important to ensure the new neighbourhood boundaries will work in Who’s On First. While we can easily import the new neighbourhood geometries raw from our source (SF OpenData), we should "trust but verify" our data before the  import.

The majority of geometries in the SF OpenData source were imported as-is, though two neighbourhood records were edited prior to import (Rincon Hill and Financial District South). Using our local knowledge and opinions, we adjusted these neighbourhood boundaries slightly. 

###Modifying WOF Data (Cutting Neighbourhood Polygons to new SF OpenData)

Once we've retrieved all existing WOF neighbourhood shapes in San Francisco, they were added to a QGIS document (below) and given a new numerical field titled "status". The status values were color-coded to display the following options for each of Who's On First neighbourhood records:

* **0 - Questionable Microhood.** _Needs more investigation. Probably change placetype to a microhood._
* **1 - Not a microhood.** _Valid neighbourhood record. Both datasets agree this is a neighbourhood._
* **2 - Yes! A Microhood!** _Neighbourhood records that will become microhood records. WOF records not in SF OpenData that are smaller than the surrounding neighbourhood should change placetypes to microhood._
* **3 - Hey, Macrohood.** _Neighbourhood records that will become macrohood records._
* **4 - Deprecate.** _Invalid record._

<img width="600" alt="Assigning records' status in QGIS" src="https://mapzen-assets.s3.amazonaws.com/images/sf-neighbourhood-updates/qgisscreenshot.png">

_Photo: Developing an action plan in QGIS by assigning records' status in QGIS, reviewing WOF record matches with new SF OpenData source._

Remember - not all of the existing neighbourhood records matched to an SF OpenData geometry (96 new records were given existing IDs, but there were 156 existing neighbourhood records). This begs the question: *What should happen to the 60 leftover neighbourhood records?* 

There are three options for the 60 leftover records:

* **Deprecate** the record, as it was never a valid neighbourhood to begin with. Research can't verify this name or shape. Sometimes a neighbourhood falls out of common usage, or the error was an error.
* **Reclassify** the record as a microhood and give it a `parented_by` value for the neighbourhood it falls within. People still usethis name, but only the residents of those few city blocks.
* **Upgrade** the neighbourhood records to a macrohood (see: *Sunset, Richmond, Downtown*).

Note: When we update Who's On First neighbourhoods to default to a new geometry, we also need to preserve the earlier Zetashapes geometry as an alt-geometry. An alt-geometry is a dedicated Who's On First record that only contains source information and a geometry - check out an example of an alt-geometry [here](https://github.com/whosonfirst/whosonfirst-data/blob/master/data/859/225/83/85922583-alt-mapzen.geojson). Alt-geometries use the same `wof:id` as the record's main geometry, but append `-alt-"source"`, which in this case was `-alt-mapzen` because we made the new shape in-house.

Now that the SF OpenData geometries have been adjusted and reflect the geometries that we want to import into the Who's On First Data repository, our leftover Who's On First neighbourhood records (new microhoods) in San Francisco need to be adjusted to align with the SF OpenData geometries. This is important because microhoods should _generally_ not overlap neighbourhoods. There is no rule about yes-or-no overlap between neighbourhoods and microhoods (or even between neighbourhoods and neighbourhoods, or microhoods to microhoods), but we are looking for cleaner geometry that's less overlapping for the **default** - overlapping geometries can always become alt-geometry records. 

Also, note that the new microhood shapes can be generalized slightly (shown below). The Zetashapes occasionally cut through neighbourhoods at odd angles, so adding a missing block or two into your new microhood geometry is acceptable. 

<img width="600" alt="Neighbourhood geometries being cut to become new microhood geometries" src="https://mapzen-assets.s3.amazonaws.com/images/sf-neighbourhood-updates/11.gif">

_GIF: Neighbourhood geometries being cut to become new microhood geometries._

Notice the new Doelger City neighbourhood shape shifted slightly to include one block and remove another. Shapes were modified using the Split Features tool in the Advanced Digitizing Toolbar in QGIS. This toolbar does not automatically appear in QGIS; to access the Advanced Editor Toolbar (below), we'll need to enable it under QGIS's View tab. Navigate to the View tab in QGIS and select `Toolbars` > `Advanced Digitizing Toolbar`. 

<img width="600" alt="Advanced Digitizing Toolbar in QGIS" src="https://mapzen-assets.s3.amazonaws.com/images/sf-neighbourhood-updates/12.png">

_Photo: Advanced Digitizing Toolbar in QGIS, with the Split Feature highlighted._

Congratulations! You have just finished making new data for Who's on First! In the next part of this tutorial, we'll prepare the data for import. But first, a well-deserved break.

##Hierarchy



###Neighbourhoods

<img width="600" alt="SF OpenData updated and new neighbourhood data projected in QGIS" src="https://mapzen-assets.s3.amazonaws.com/images/sf-neighbourhood-updates/all_hoods.png">

_Photo: SF OpenData updated and new neighbourhood data projected in QGIS._

**List of Neighbourhoods from SF OpenData**

`Alamo Square` `Anza Vista` `Apparel City``Aquatic Park / Ft. Mason` `Ashbury Heights` `Balboa Terrace` `Bayview` `Bernal Heights` `Bret Harte` `Buena Vista` `Candlestick Point SRA` `Castro` `Cathedral Hill` `Cayuga` `Central Waterfront` `Chinatown` `Civic Center` `Clarendon Heights` `Cole Valley` `Corona Heights` `Cow Hollow` `Crocker Amazon` `Diamond Heights` `Dogpatch` `Dolores Heights` `Downtown / Union Square` `Duboce Triangle` `Eureka Valley` `Excelsior` `Fairmount` `Financial District` `Fishermans Wharf` `Forest Hill` `Forest Knolls` `Glen Park` `Golden Gate Heights` `Golden Gate Park` `Haight Ashbury` `Hayes Valley` `Holly Park` `Hunters Point` `India Basin` `Ingleside` `Ingleside Terraces` `Inner Richmond` `Inner Sunset` `Japantown` `Laguna Honda` `Lake Street` `Lakeshore` `Laurel Heights / Jordan Park` `Lincoln Park / Ft. Miley` `Little Hollywood` `Lone Mountain` `Lower Haight` `Lower Nob Hill` `Lower Pacific Heights` `Marina` `McLaren Park` `Merced Heights` `Merced Manor` `Midtown Terrace` `Mint Hill` `Miraloma Park` `Mission` `Mission Bay` `Mission Dolores` `Mission Terrace` `Monterey Heights` `Mt. Davidson Manor` `Nob Hill` `Noe Valley` `North Beach` `Northern Waterfront` `Oceanview` `Outer Mission` `Outer Richmond` `Outer Sunset` `Pacific Heights` `Panhandle` `Parkmerced` `Parkside` `Parnassus Heights` `Peralta Heights` `Polk Gulch` `Portola` `Potrero Hill` `Presidio Heights` `Presidio National Park` `Presidio Terrace` `Produce Market` `Rincon Hill` `Russian Hill` `Seacliff` `Sherwood Forest` `Showplace Square` `Silver Terrace` `South Beach` `South of Market` `St. Francis Wood` `St. Marys Park` `Stonestown` `Sunnydale` `Sunnyside` `Sutro Heights` `Telegraph Hill` `Tenderloin` `Treasure Island` `Union Street` `University Mound` `Upper Market` `Visitacion Valley` `West Portal` `Western Addition` `Westwood Highlands` `Westwood Park` `Yerba Buena Island` 

There were two outcomes with the new SF OpenData neighbourhood records. These outcomes were either:

* **A** - The modified SF OpenData record was joined to an existing Who's On First record and the existing WOF geometry was archived as an alt-geometry and the SF OpenData was added to the record's default geometry. Names are also updated.

* **B** - The modified government provided record did not join to an existing record. A new ID and record for the neighbourhood feature was created. We need to add a new WOF record for this place.

#####Updated Neighbourhoods

<img width="600" alt="SF OpenData updated and new neighbourhood data projected in QGIS" src="https://mapzen-assets.s3.amazonaws.com/images/sf-neighbourhood-updates/updated_hoods.png">

_Photo: SF OpenData neighbourhoods projected in QGIS, includes a mix of original and modified geometries._

A .geojson file (with an ID field) was created for neighbourhood records that have new geometries. This .geojson was imported and the following occurred:


For cases where neighbourhood names were not an exact match between SF OpenData and Who's On First (remember `Haight Ashbury` vs. `Haight-Ashbury`?), make sure we  preserve the unused name as a `variant` name (below).

 _"name:eng_x_variant":[_     
  _"Haight-Ashbury"_    
  _],_

#####New Neighbourhoods

<img width="600" alt="SF OpenData updated and new neighbourhood data projected in QGIS" src="https://mapzen-assets.s3.amazonaws.com/images/sf-neighbourhood-updates/new_hoods.png">

_Photo: SF OpenData new neighbourhoods projected in QGIS._

A .geojson file (without an ID field) was created for new neighbourhood records that have not been assigned a current WOF ID. This .geojson was imported and the following occurred (or will occur):

* All "contained by" records will be found and the hierarchy wwill be rebuilt (in order of placetype).
* To automate this reverse geocoding, the Point-In-Polygon (PIP) server (PIP to PostGIS) will be reindexed.

While the hierarchy rebuilding and reindexing of the PIP server is an automated process we've developed at Mapzen, these steps can be replicated manually. Essentially, these steps will update parent IDs for venue records in San Francisco. Venues are assigned a parent ID based on what administrative boundary they fall within, and because we have altered many of our neighbourhood boundaries in San Francisco, the venues' parent IDs will need to be updated accordingly. If an area has few venue records, this work can be completed by hand, but a city with a substantial amount of venue records, an automated workflow (like the one we've used in San Francisco) is the best option.

###Macrohoods

Three current neighbourhood records were "promoted" to macrohood records. These neighbourhoods - Richmond District, Sunset District, and Downtown - were created by combining geometries from the SF OpenData neighbourhoods. To combine geometries, the Dissolve tool in QGIS was used. The new Sunset District macrohood record, for example, was created by selecting neighbourhood records that fall completely within the area we're designating as the Sunset District macrohood. In this case, those neighbourhoods were  Outer Sunset, Parkside, Golden Gate Heights, and Inner Sunset. Then, the Dissolve tool was used to export the merged geometry of these four neighbourhood geometries by clicking the "Vector" dropdown menu and selecting `Geoprocessing Tools` > `Dissolve`.

A similar case was made for the Mission District, but because "The Mission" is a valid neighbourhood in addition to a macrohood, the existing record stayed in the Who's On First repository as a neighbourhood and a new record was created for the Mission District macrohood. These four records (below) were imported as new macrohoods.

<img width="600" alt="SF OpenData neighbourhood data and new macrohoods projected in QGIS" src="https://mapzen-assets.s3.amazonaws.com/images/sf-neighbourhood-updates/macrohoods2.png">

_Photo: SF OpenData neighbourhood data and new macrohoods projected in QGIS._

These four macrohood records will parent the new and updated neighbourhood records that fall within their respective boundaries. A .geojson file with three macrohoods (Sunset, Richmond, and Downtown) was created with IDs (the IDs correspond to current neighbourhood records that should be promoted to macrohood records) and a separate .geojson with the new Mission District macrohood was created. This .geojson was imported and the following occurred (or will occur):

* All "contained by" records will be found and the hierarchy wwill be rebuilt (in order of placetype).
* To automate this reverse geocoding, the Point-In-Polygon (PIP) server (PIP to PostGIS) will be reindexed.

###Microhoods

<img width="600" alt="SF OpenData neighbourhood data and updated WOF microhoods projected in QGIS" src="https://mapzen-assets.s3.amazonaws.com/images/sf-neighbourhood-updates/microhoods.png">

_Photo: SF OpenData neighbourhood data and updated WOF microhoods projected in QGIS._

All microhood records that were created were originally neighbourhood records in the Who's On First repository. In each case, the neighbourhood record did not match names with the imported SF OpenData geometries and, therefore, would be demoted to a new microhood record (minus the three neighbourhood records that were promoted to macrohood). 

We needed to assign each new microhood record a new [Brooklyn Integer](www.brooklyninteger.com). The Brooklyn Integers tool was developed to produce unique eight and nine digit IDs to apply to new Who's On First records. Since we are creating new microhood records, we'll need to use Brooklyn Integers to gather new `wof:id` values. The remaining *21* neighbourhood records were given a new `wof:id` and imported accordingly. Lastly, since a change to the `wof:placetype` value qualifies as a "[Significant Event](https://github.com/whosonfirst/whosonfirst-docs/wiki/What-is-a-Significant-Event%3F)," new microhood records need to supersede the original neighbourhood records and the original neighbourhood records needed to be superseded_by these new microhood records.

A .geojson file (with `wof:id` attributes) was created for current neighbourhood records that were "demoted" to microhoods. This .geojson was imported and the following occurred (or will occur):

* Simple supersedes and supersedes_by updates.
* All "contained by" records will be found and the hierarchy wwill be rebuilt (in order of placetype).
* To automate this reverse geocoding, the Point-In-Polygon (PIP) server (PIP to PostGIS) will be reindexed.

###San Francisco

Now that we've fixed our neighbourhood shapes, what about the city shape? 

The Who's On First shape for San Francisco was great, however, [a new geometry of San Francisco](https://github.com/whosonfirst/whosonfirst-data/blob/master/data/859/225/83/85922583-alt-mapzen.geojson) without the outlying areas (Treasure Island and Farallon Islands) was produced as a new alt-geometry of just the contiguous San Francisco (comparison below). 

<img width="600" alt="Comparison of San Francisco's WOF geometry and alt-geometry" src="https://mapzen-assets.s3.amazonaws.com/images/sf-neighbourhood-updates/overview.png">

_Photo: Comparison of San Francisco's WOF geometry and alt-geometry._

This new geometry was created using the Dissolve tool in QGIS with an input of the new neighbourhood geometries from SF OpenData. This alt-geometry was more detailed than the [current outline for San Francisco](https://github.com/whosonfirst/whosonfirst-data/blob/master/data/859/225/83/85922583.geojson) and is (debatably) the general outline that most consider the San Francisco locality.

##Outliers (Other fixes)

While the above steps took care of the majority of our issues, there were a few remaining edits to be made in San Francisco:

* The Westlake neighbourhood in Daly City had an incorrect parenting of San Francisco. This record needed to have its `hierarchy` and `parented_by` fields updated to replace the ID for Daly City with the ID for San Francisco. This would qualify as a significant event, so the record was deprecated and superseded to a new record for this neighbourhood.
 
* The Transmission neighbourhood in San Francisco need to be deprecated and given an `mz:is_funky` value of `1`. Using local knowledge, it was determined that this neighbourhood would be better suited as a deprecated neighbourhood, rather than a new microhood.

* The Who's On First record for the Ft. Winfield Scott neighbourhood in Marin County needed to be updated with a new geometry and correct parenting. This qualifies as a significant event, so the record was deprecated and superseded to a new record for this neighbourhood.

We also have to ensure that all microhood, neighbourhood, and macrohood records are given appropriate `mz:min_zoom` and `mz:max_zoom` values.  These values should be consistent across place types, as they are used to determine at what zoom level the name label will appear. Neighbourhood records should default to zoom `15` (min) and `18` (max), and the min should range up to `13` for more important neighbourhood.

##Conclusion

This was an exercise in data curation and data management that will undoubtedly be replicated in other cities around the world. Taking a look at cities like [New York City](https://whosonfirst.mapzen.com/spelunker/id/85977539/descendants/?&placetype=neighbourhood#9/40.6805/-74.0656), [Buenos Aires](https://whosonfirst.mapzen.com/spelunker/id/85668081/descendants/?&placetype=neighbourhood#11/-34.5939/-58.4518), [Helsinki](https://whosonfirst.mapzen.com/spelunker/id/101748417/descendants/?&placetype=neighbourhood#11/60.2107/24.9411), and [Cape Town](https://whosonfirst.mapzen.com/spelunker/id/101928027/descendants/?&placetype=neighbourhood#10/-34.0028/18.4627), for example, show that we still have work to do to improve our neighbourhood records. The workflow used to update neighbourhood boundaries in San Francisco can and will be replicated for other cities around the world. A few take-aways:

* When it comes to neighbourhood boundaries, there is no right answer.
* There will always be an argument for and against a change to a neighbourhood boundary.
* Anyone has the ability to contribute to neighbourhood updates for their locality.
* Macrohoods, neighbourhoods, and microhoods are ever-changing.

 Please remember - some of this work is automated and some of this work is not. Please contact us via an [issue](https://github.com/whosonfirst/whosonfirst-data/issues/new) or an [email](stephen.epps@mapzen.com) to work through the best approach for your city.

**Happy mapping!**