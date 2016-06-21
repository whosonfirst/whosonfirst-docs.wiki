#Updating Who's on First Neighbourhood Records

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
* **Fifth step?** _Update records, either though a clean import or creating a new hybrid using the best of both (and your local knowledge). (part 2)_

##1: Review Who's On First records for your locality

In this section, you will:

* Use the `git checkout` command in your terminal to **clone necessary repositories**
* **Download** a .geojson file for all neighbourhoods in your locality
* Add your .geojson file to a QGIS document for **review**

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

##2: Research other neighbourhood sources

In this section, you will:

- **Find** new data to import
- **Verify** open license

Because Who’s On First is liberally licensed open data, we must be selective about adding new data. We either need to find a new source that is open data with a CC-BY or CC-0 license that allows commercial and derivative works or create new shapes based on local knowledge and by cross-referencing multiple sources. Ideally, this new source should be an improvement over what Who’s On First already knows about the place!

In our example, the City and County of San Francisco hosts various [neighbourhood-related shapefiles](https://data.sfgov.org/Geographic-Locations-and-Boundaries/SF-Find-Neighborhoods/pty2-tcw4) through it's OpenData portal, so we had a few options in which neighbourhood dataset we would choose to import to Who's On First. 

Just because your locality hosts a neighbourhood dataset, does not mean the neighbourhood geometries are useable For example, planning departments often group neighbourhoods together for city planning purposes; you can start with these geometries, but they should be double-checked before import. For instance, if a shape is named _Name 1_, _Name 2_, and _Name 3_, it should probably be split into three polygons before import, one for each neighbourhood.

We did not choose the Planning Department shapes, as those were too coarse and used more for statistical groupings (there weren’t as many neighbourhoods as we had already, and their shapes were way too big, more like macrohoods). The Mayor’s Office geometries were built to match local expectations and there was a similar number of places to what was in Who’s On First. Their colloquial shapes matched up with what we thought they should like as San Francisco locals.

Once we verified the data was provided through an [open license](https://data.sfgov.org/terms-of-use), we created a [new source](https://github.com/whosonfirst/whosonfirst-sources/blob/master/sources/sfgov.json), `sfgov`, in our [sources repository](https://github.com/whosonfirst/whosonfirst-sources/tree/master/sources).


##3: Download authoritative neighbourhood geometries

In this section, you will:

- **Download** data
- **Open** your data 
- **Begin comparison** with existing Who's on First records

Once the data source was added, the data was downloaded and placed into a new QGIS document to compare to the geometries of Who's On First records (below). 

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

##4: Compare Who's On First records with authoritative neighbourhood geometries

###Modifying SF OpenData

Before importing the city-provided geometries, it is important to ensure the new neighbourhood boundaries will work in Who’s On First. While we can easily import the new neighbourhood geometries raw from our source (SF OpenData), we should "trust but verify" our data before the  import.

The majority of geometries in the SF OpenData source were imported as-is, though two neighbourhood records were edited prior to import (Rincon Hill and Financial District South). Using our local knowledge and opinions, we adjusted these neighbourhood boundaries slightly. 

###Modifying WOF Data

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

To finalize your work and prepare data for import, check out [part two](https://github.com/whosonfirst/whosonfirst-docs/wiki/Issue-%23125---A-Guide-to-Updating-Neighbourhood-Records-in-Who's-on-First-%28part-2%29)!