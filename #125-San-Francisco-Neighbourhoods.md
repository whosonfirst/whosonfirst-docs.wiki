#The Wonderful World of San Francisco

The Who's On First project is not pretending to be the authority of truth, but rather a home for data from various sources and a project that we hope generates discussion. The more data, the better. In the case of San Francisco, our current inventory of administrative data had some inconsistent data; neighbourhoods that did not fall within the city boundary were associated to San Francisco, macrohoods and microhoods were classified as neighbourhoods, and  boundaries were offset. This blog post dives into the issues we resolved in San Francsico and describes our workflow in doing so.


##The Issue(s)

An [issue](https://github.com/whosonfirst/whosonfirst-data/issues/125) was created in the [Who's On First Data GitHub repository](https://github.com/whosonfirst/whosonfirst-data) outlining an issue with San Francisco's neighbourhood records, specifically the shape of Golden Gate Park and how the current extent of Golden Gate Park did not reflect the true boundary of the Golden Gate Park neighbourhood. After verifying the neighbourhood shape with online sources, we collected records for all of San Francisco's neighbourhoods to compare with the neighbourhood records in our Who's On First repository. This is when a [new issue was filed](https://github.com/whosonfirst/whosonfirst-data/issues/316), as we realized more than just the neigbourhood of Golden Gate Park had an inconsistent boundary. To fix the issue(s), we needed to take three main steps:

First step? _Obtain all neighbourhood records in the Who's On First repository for San Francisco._

Second step? _Obtain neighbourhood geometries from the City of San Francisco._

Third step? _Reconcile differences and update records._



##First Step: Gathering the WOF Inventory

Before we begin, it's important to understand where these neighbourhood records came from and how the geometries were produced. The data source of the original Who's On First neighbourhood records is [Quattroshapes](www.quattroshapes.com). From the Quattroshapes website:

> "This work is based on foursquare checkins, geo tagged photos from Flickr, an extended version of Natural Earth, and open government data. Concordance is provided between quattroshapes, geonames.org, and Yahoo! GeoPlanet unique IDs in the gazetteer.

> The quattroshapes technique calculates the dominant place ID for a given area based on heterogeneous inputs..."

This calculation technique is responsible for the issues that we are correcting. This technique is also responsible for creating concave and convex portions of the neighbourhood boundaries. In the image below, Quattroshapes geometries are displayed in light red with black boundaries and SF Open Data geometries are displayed as a blue boundary.

<img width="500" alt="screen shot 2016-06-07 at 3 04 35 pm" src="https://cloud.githubusercontent.com/assets/18567700/15876259/4dc07966-2cc1-11e6-8cf6-d692fbfdbf17.png">

From the Who's On First repository for San Francisco, a total of 156 records for neighbourhoods were collected. These neighbourhood shapes are shown below, as projected in QGIS:

<img width="500" alt="screen shot 2016-06-01 at 1 56 54 pm" src="https://cloud.githubusercontent.com/assets/18567700/15725440/c1791a04-2800-11e6-862b-0966c9402369.png">

You might notice the general shape of San Francisco present in the above image, but it's a bit tough to make out because many neighbourhood geometries project into the San Francisco Bay. Additionally, many of these neighbourhood geometries fall outside of the neighbourhood boundary outlined in the [SF Open Data](https://data.sfgov.org) dataset and, in two cases, include areas in different counties. The good news? The majority of these neighbourhood records contain correct information in their Who's On First attribute fields - they just lack correct geometries. This is where our official city neighbourhood boundaries from [SF Open Data](https://data.sfgov.org/Geographic-Locations-and-Boundaries/SF-Find-Neighborhoods/pty2-tcw4) come into play.


##Second Step: New Source - SF Open Data

As linked above, the City and County of San Francisco hosts official [neighbourhood geometries](https://data.sfgov.org/Geographic-Locations-and-Boundaries/SF-Find-Neighborhoods/pty2-tcw4) though the [Open Data website](https://data.sfgov.org/data). This dataset was downloaded and placed into a new QGIS document to compare to the geometries of Who's On First records.

<img width="664" alt="screen shot 2016-06-01 at 1 35 29 pm" src="https://cloud.githubusercontent.com/assets/18567700/15725064/e28a188a-27fe-11e6-8d0d-12c49c007f89.png">

How clean! Now that we have official Who's On First data and data provided by the City of San Francisco, we can begin reconciling the two datasets and comparing attributes. The first step was to join the two datasets based on a common attribute; in this case the `wof:name` is joined to the city's `name` field. Ideally, these fields would join for each feature involved, but that was not the case. This join method worked for the most part, but because the character strings were not exactly identical between each of the attribute tables, this comparison was double checked by hand. 

For example, QGIS's join tool did not map a value of `Haight Ashbury` to a value of `Haight-Ashbury` or a value of `Mission District` to a value of `Mission` because the character strings were not identical. After the two datasets were joined to eachother based on their respective names, the existing `wof:id` fields in the Who's On First records were assigned to the new SF Open Data geometries. After comparing, *96* of *117* new SF Open Data records were assigned a `wof:id`. The remaining 21 neighbourhood records were given a new `wof:id` and imported accordingly.

<img width="102" alt="screen shot 2016-06-07 at 3 12 23 pm" src="https://cloud.githubusercontent.com/assets/18567700/15876428/3f3a2972-2cc2-11e6-997b-20f44088dada.png">
<img width="101" alt="screen shot 2016-06-07 at 3 12 42 pm" src="https://cloud.githubusercontent.com/assets/18567700/15876429/3f5872ba-2cc2-11e6-9086-ae62efa2cfa4.png">

Above, the neighbourhood names from the Who's On First repository are shown on the left, while the neighbourhood names from the City of San Francisco are shown on the right. Examples of neighbourhoods that Who's On First did not have at the time of import are `Bret Harte` and `Candlestick Point SRA`. These neighbourhoods may not be commonly recognized which could explain why they were not in our Who's On First repository.


##3: Reconciliation

###Modifying SF Open Data

Another important step in importing the city-provided geometries is to ensure these neighbourhood boundaries conform to appropriate boundaries. Although the city is an official authority on these matters, it is still important to double check these boundaries, and, in the case of San Francisco, there were a few instances where boundaries needed edits. These edits were primarily in SoMa, specifically the Financial District South neighbourhood. The neighbourhoods around Buena Vista park were also adjusted to include the full area of Buena Vista park. After discussion, the Financial District South neighbourhood was extended to 5th Street and extended slightly toward The Embarcadero. In turn, Rincon Hill was adjusted to align with Financial District South and touch Market Street.

###Modifying WOF Data (Cutting Neighbourhood Polygons to new SF Open Data)

Remember - not all of the existing neighbourhood records matched to an SF Open Data geometry (91 new records were given existing IDs, but there were 156 existing neighbourhood records). This begs the question: *What happens to the 65 leftover neighbourhood records?* 

Well, there are three options for these 65 leftover records:

* Deprecate the record, as it was never a valid neighbourhood to begin with.
* Reclassify the record as a microhood and give it a `parented_by` value for the neighbourhood it falls within.
* Upgrade the neighbourhood records to a macrohood (see: *Sunset, Richmond, Downtown*).

Now that the SF Open Data geometries have been adjusted and reflect the geometries that we want to import into the Who's On First Data repository, our leftover Who's On First neighbourhood records in San Francisco need to be adjusted to align with the SF Open Data geometries. This is important because microhoods should not overlap neighbourhoods. In every case of a "leftover" WOF neighbourhood record, the microhood bled into an adjacent neighbourhood. As you can see below, the microhoods (filled color) were clipped in QGIS to align with new SF Open Data geometries (blue borders). 

<img width="1006" alt="screen shot 2016-06-01 at 2 46 51 pm" src="https://cloud.githubusercontent.com/assets/18567700/15726797/ab9a7ae6-2807-11e6-9a7a-c3e8b6935a24.png">

##Hierarchy

###San Francisco

Fortunately, the geometry of San Francisco is accurate and needed no changes. However, [a new geometry of San Francisco](https://github.com/whosonfirst/whosonfirst-data/blob/master/data/859/225/83/85922583-alt-mapzen.geojson) without the outlying areas (Treasure Island and Farallon Islands) was produced as a new alt-geometry. This new geometry was created using the Dissolve tool in QGIS with an input of the new neighbourhood geometries from SF Open Data. This alt-geometry was more deatiled than the [current outline for San Francisco](https://github.com/whosonfirst/whosonfirst-data/blob/master/data/859/225/83/85922583.geojson) and is (debatably) the general outline that most consider "San Francisco".

###Macrohoods

In three cases, the Sunset District, Richmond District, and Downtown, the Who's On First repository contained these records, but each was a fraction of it's actual size. These areas also encompassed other surrounding neighbourhoods; these three records were promoted to `macrohoods`. 

A look at these macroregion records:

<img width="500" alt="screen shot 2016-06-01 at 2 59 15 pm" src="https://cloud.githubusercontent.com/assets/18567700/15727114/71376ef2-2809-11e6-8a73-ed44f1e194aa.png">

A similar case was made for the Mission District, but because "The Mission" is a valid neighbourhood in addition to a macrohood, the existing record's ID stayed in the Who's On First repository as a neighbourhood and a new ID was assigned to the new Mission District macrohood record.

These macroregion records were created by combining geometries from the SF Open Data neighbourhoods. These four macrohood records will parent the new and updated neighbourhood records that fall within their respective boundaries. 

A .geojson file with three macrohoods (Sunset, Richmond, and Downtown) was created with IDs (the IDs correspond to current neighbourhood records that should be promoted to macrohood records). This .geojson was imported and the following occurred:

* All "contained by" records were found and the hierarchy was rebuilt (in order of placetype).
* Reindexed the PIP server (PIP to PostGIS).

###Neighbourhoods

There were two outcomes with the new SF Open Data neighbourhood records. These outcomes were either:

* A - The record was joined to an existing record and the geometry was updated.

* B - The record did not join to an existing record. A new ID and record for the neighbourhood feature was created.

#####Updated Neighbourhoods
A .geojson file (with an ID field) was created for neighbourhood records that have new geometries. This .geojson was imported and the following occurred:

* All "contained by" records were found and the hierarchy was rebuilt (in order of placetype).
* Reindexed the PIP server (PIP to PostGIS).

#####New Neighbourhoods
A .geojson file (without an ID field) was created for new neighbourhood records that have not been assigned a current WOF ID. This .geojson was imported and the following occurred:

* All "contained by" records were found and the hierarchy was rebuilt (in order of placetype).
* Reindexed the PIP server (PIP to PostGIS).

###Microhoods

All microhood records that were created were originally neighbourhood records in the Who's On First repository. In each case, the neighbourhood record did not match names with the imported SF Open Data geometries and, therefore, would be demoted to a new microhood record (minus the three neighbourhood records that were promoted to macrohood). Each new microhood record needed a new Brooklyn Integer, and since this was a "Significant Event," old records were superseded by these new records.

A .geojson file (with an ID field) was created for current neighbourhood records that were "demoted" to microhoods. This .geojson was imported and the following occurred:

* All "contained by" records were found and the hierarchy was rebuilt (in order of placetype).
* Simple supersedes and supersedes_by updates.
* Reindexed the PIP server (PIP to PostGIS).

##Outliers

In addition to the updates above, a few one-off changes needed to be done, too. Two records needed to be deprecated and one record within Daly City with an incorrect parenting in San Francisco needed to have its hierarchy and parented_by fields updated to include Daly City and remove San Francisco.


##Conclusion

This was an exercise in data curation and data management that will undoubtedly be replicated in other cities around the world. Taking a look at cities like [New York City](https://whosonfirst.mapzen.com/spelunker/id/85977539/descendants/?&placetype=neighbourhood#9/40.6805/-74.0656), [Buenos Aires](https://whosonfirst.mapzen.com/spelunker/id/85668081/descendants/?&placetype=neighbourhood#11/-34.5939/-58.4518), [Helsinki](https://whosonfirst.mapzen.com/spelunker/id/101748417/descendants/?&placetype=neighbourhood#11/60.2107/24.9411), and [Cape Town](https://whosonfirst.mapzen.com/spelunker/id/101928027/descendants/?&placetype=neighbourhood#10/-34.0028/18.4627), for example, show that we still have work to do to improve our neighbourhood records. The workflow used to update neighbourhood records in San Francisco can and will be replicated for other cities around the world. A few take-aways:

* When it comes to neighbourhood boundaries, there is no right answer.
* There will always be an argument for and against a change to a neighbourhood boundary.
* Macrohoods, neighbourhoods, and microhoods are ever-changing.

 

