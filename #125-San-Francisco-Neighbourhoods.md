#The Wonderful World of San Francisco

The [Who's On First](https://whosonfirst.mapzen.com/) project is not pretending to be the authority of truth, but rather a home for data from various sources and a project that we hope generates discussion. Neighbourhoods are the places where we live and work in cities; _the more neighbourhood data, the better._

**Why are neighbourhoods important?**

* **Labelling.** When we use a mapping application, we want neighbourhoods to be labeled on the map (in the right place and at the right zoom).
* **Ability to search.** Neighbourhoods should be searchable (with the ability to know how large the feature is and fit it into view).
* **Browsing venues.** We should be able to browse venues by neighbourhood.

![15876578760_16eec7a352_o](https://cloud.githubusercontent.com/assets/18567700/15939836/68203148-2e2e-11e6-914a-a03fe7ac536c.jpg)
_Photo Credit: [Travis Wise, Flickr](https://www.flickr.com/photos/photographingtravis/15876578760/in/photolist-qbXBJy-wS7pFF-2XzRnL-HbtCbX-rbmAJj-7dPz43-9Py6me-hEkAuS-8gihrC-8BCzsr-uVZPsT-92LBPi-Ecaiho-HDBW9C-7dPw9s-exakrT-dNzgiu-aJaiTz-nK4F3y-FtbMW-bywi7N-hzeCpW-8HXuPC-jeVkWQ-uiA2S7-pzMxbL-bjH5AC-bsyv8U-keLDPc-gWDhS-xadSek-nQz7At-brj2fe-wuPTK4-4856y6-pdYCPT-wSCsAz-FtesM-7j84Hs-dqBe97-5RT97n-fzhNSx-4heGvv-fKii4T-nqgSDG-xpnL1d-dHcAn7-pQYC72-9wduZD-wuF3bm_)_

In the case of San Francisco, our neighbourhood data had some inconsistencies; neighbourhoods that did not fall within the city boundary were associated to San Francisco, macrohoods and microhoods were classified as neighbourhoods, and boundaries were offset. 

This blog post dives into the issues we resolved in San Francsico and describes our workflow in doing so. In the end, we hope you can follow along and edit neighbourhoods in your own town.

##The Issue(s)

We received a [report](https://github.com/whosonfirst/whosonfirst-data/issues/125) in the [Who's On First Data GitHub repository](https://github.com/whosonfirst/whosonfirst-data) that the shape of San Francisco’s Golden Gate Park neighbourhood was both too small and sometimes extended into adjacent neighbourhoods. While researching online sources for a better shape, we noticed that most adjacent neighbourhood shapes in Who’s On First could also be improved to align better with the road network ()and local expectations). After verifying the neighbourhood shape with online sources, we collected records for all of San Francisco's neighbourhoods to compare with the neighbourhood records in our Who's On First repository. This is when a [new issue was filed](https://github.com/whosonfirst/whosonfirst-data/issues/316).

Drawing neighbourhood shapes is a tricky business. Strangers generally agree on what a neighbourhood is named and it’s rough shape, but even good friends can argue vehemently about where one neighbourhood ends and another begins. Recognizing this, Who’s On First allows multiple alternate geometries for a place, but for practical reasons we need to set just one shape as the default geometry.

**To clean up our neighbourhood geometries, we needed to take four steps:**

* **First step?** _Review all neighbourhood records in the Who's On First repository for San Francisco._
* **Second step?** _Download neighbourhood geometries from the City of San Francisco._
* **Third step?** _Compare records and set a plan for updating._
* **Fourth step?** _Update records._

##First Step: Gathering the WOF Inventory

Before we begin, it's important to understand where these neighbourhood records came from and how the geometries were produced. 

While Who’s On First uses [Quattroshapes](www.quattroshapes.com) geometries for most neighbourhoods globally, many neighbourhoods in the United States, including San Francisco, source their default geometry from [Zetashapes](www.zetashapes.com) instead. The Zetashapes project follows the same basic principles as Quattroshapes, but builds shapes up from Census 2010 features and we’ve seen problems with shapes extending in the water and far out into neighboring rural areas. This technique is responsible for the issues that we are correcting in San Francisco. 

In the image below, Zetashapes geometries are displayed in light red with slim black boundaries and SF OpenData geometries are displayed as a blue boundary.

<img width="740" alt="screen shot 2016-06-07 at 3 04 35 pm" src="https://cloud.githubusercontent.com/assets/18567700/15876259/4dc07966-2cc1-11e6-8cf6-d692fbfdbf17.png">

_(Photo: Comparison of Zetashape and SF OpenData geometries)_

From the Who's On First repository for San Francisco, a total of 156 records for neighbourhoods were collected. QGIS was used to preview Who’s On First neighbourhood shapes using Zetashapes geometries (below).

<img width="740" alt="screen shot 2016-06-01 at 1 56 54 pm" src="https://cloud.githubusercontent.com/assets/18567700/15725440/c1791a04-2800-11e6-862b-0966c9402369.png">

_(Photo: San Francisco neighbourhood records in Who's On First)_

You might notice the general shape of San Francisco present in the above image, but it's a bit tough to make out because many neighbourhood geometries extend into San Francisco Bay. Additionally, many of these Who's On First neighbourhood shapes cross into what most people would consider a different neighbourhood, and, in two cases, include areas in different counties. The good news? The majority of these neighbourhood records contain good information in their Who's On First attribute fields, but their shapes could be improved. This is where our neighbourhood boundaries from [SF OpenData](https://data.sfgov.org/Geographic-Locations-and-Boundaries/SF-Find-Neighborhoods/pty2-tcw4) come into play.

To actually gather these records, a script and meta file (easily cloned from our [Who's On First Data repository](www.github.com/whosonfirst/whosonfirst-data) and [Who's On First Utils repository](https://github.com/whosonfirst/py-mapzen-whosonfirst-utils/tree/master/scripts)) were used. By entering the following string in the terminal from the Utils scripts folder, we are able to download a geojson file of all neighbourhood records in San Francisco:
 
>python wof-csv-to-feature-collection -p /usr/local/mapzen/whosonfirst-data/data -c /usr/local/mapzen/whosonfirst-data/meta/wof-neighbourhood-latest.csv -o ~/Desktop/MoldovaCounties_all.geojson --slim --slim-template full -f 85922583

The trailing number `85922583` at the end of this script is the Who's On First ID for [San Francisco](https://whosonfirst.mapzen.com/spelunker/id/85922583/#10/37.7850/-122.7278). When running this script, make sure to update that ID with whatever record you need neighbourhood geometries for.

Voila! We have a .geojson of Who's On First neighbourhood records in San Francisco.

##Second Step: New Source - SF OpenData

Because Who’s On First is liberally licensed open data, we must be be selective about adding new data. We either need to find a new source that is open data with a CC-BY or CC-0 license that allows commercial and derivative works or create new shapes based on local knowledge and by cross-referencing multiple sources. Ideally, this new source should be an improvement over what Who’s On First already knows about the place!

The City of San Francisco hosts various neighbourhood-related shapefiles through the OpenData portal, so we had a few options in which neighbourhood dataset we would choose to import to Who's On First. 

We didn’t choose the Planning Department shapes as those were too coarse and used more for statistical groupings (there weren’t as many neighbourhoods as we had already, and their shapes were way too big, more like macrohoods). The Mayor’s Office shapes were built to match local expectations and there was a similar number of places to what was in Who’s On First, and their colloquial shapes matched up with what we thought they should like like as San Francisco locals.

As linked above, San Francisco hosts [neighbourhood geometries](https://data.sfgov.org/Geographic-Locations-and-Boundaries/SF-Find-Neighborhoods/pty2-tcw4) though the [OpenData website](https://data.sfgov.org/data). Once we verified the data was provided through an [open license](https://data.sfgov.org/terms-of-use), we created a [new source] for `sfgov` in our [sources repository](https://github.com/whosonfirst/whosonfirst-sources/tree/master/sources). This dataset was then downloaded and placed into a new QGIS document to compare to the geometries of Who's On First records (below). 

<img width="664" alt="screen shot 2016-06-01 at 1 35 29 pm" src="https://cloud.githubusercontent.com/assets/18567700/15725064/e28a188a-27fe-11e6-8d0d-12c49c007f89.png">

_(Photo: SF OpenData neighbourhood data projected in QGIS)_

How clean! Now that we have Who's On First data and data provided by the City of San Francisco, we can begin reconciling the two datasets and comparing attributes. The first step was to join the two datasets based on a common attribute; in this case the `wof:name` is joined to the city's `name` field. The join tool was used by navigating to the SF OpenData geojson's properties and clicking the "Join" option (below).

<img width="1022" alt="screen shot 2016-06-10 at 9 30 52 am" src="https://cloud.githubusercontent.com/assets/18567700/15971497/2f37e270-2eee-11e6-9a1b-4284e7e17a72.png">

Ideally, these fields would join for each feature involved, but that was not the case - this join method worked for the most part, but because the spellings were not exactly identical between each of the attribute tables, this join was double-checked by hand. For example, QGIS's join tool did not map a value of `Haight Ashbury` to a value of `Haight-Ashbury` or a value of `Mission District` to a value of `Mission` because the spellings were not identical. 

<img width="100" alt="screen shot 2016-06-07 at 3 12 23 pm" src="https://cloud.githubusercontent.com/assets/18567700/15876428/3f3a2972-2cc2-11e6-997b-20f44088dada.png">
<img width="100" alt="screen shot 2016-06-07 at 3 12 42 pm" src="https://cloud.githubusercontent.com/assets/18567700/15876429/3f5872ba-2cc2-11e6-9086-ae62efa2cfa4.png">

_(Photo: Comparison of WOF and SF OpenData name attributes)_

After the two datasets were joined (below)to each other based on their respective names, the existing `wof:id` fields in the Who's On First records were assigned to the new SF OpenData geometries. After comparing, *96* of *117* new SF OpenData records were assigned a `wof:id`. Next, we need to assign each new microhood record needed a new [Brooklyn Integer](www.brooklyninteger.com). The Brooklyn Integers tool was developed to produce unique eight and nine digit IDs to apply to new WOF records. Since we are creating new microhood records, we'll need to use Brooklyn Integers to gather new `wof:id` values. The remaining *21* neighbourhood records were given a new `wof:id` and imported accordingly.

<img width="331" alt="screen shot 2016-06-10 at 9 51 09 am" src="https://cloud.githubusercontent.com/assets/18567700/15972010/e779def4-2ef0-11e6-95bf-603519154639.png">

_(Photo: Attributes table after joining datasets)_

The neighbourhood names from the Who's On First repository are shown on the left (above), while the neighbourhood names from the City of San Francisco are shown on the right (above). Examples of neighbourhoods that Who's On First did not have at the time of import are `Bret Harte` and `Candlestick Point SRA`. These neighbourhoods may not be widely recognized which could explain why they were not in our Who's On First repository.

##3: Reconciliation

###Modifying SF OpenData

Before importing the city-provided geometries it is important to ensure the new neighbourhood boundaries will work in Who’s On First. While we can easily import the new neighbourhood geometries raw from the source, we should "trust but verify" our data. 

Edits were made in SoMa, specifically the Financial District South and Rincon Hill neighbourhoods. After discussion, the Financial District South neighbourhood was extended to 5th Street and extended slightly toward The Embarcadero. In turn, Rincon Hill was adjusted to align with Financial District South and touch Market Street.

###Modifying WOF Data (Cutting Neighbourhood Polygons to new SF OpenData)

Once we've retrieved all neighbourhood shapes in San Francisco, they were placed in a QGIS document (below) and given a new numerical field titled "status". The status values were color-coded to display the following options for each of our Who's On First neighbourhood records:

* **0** - Questionable Microhood.
* **1** - Neighbourhood.
* **2** - Microhood.
* **3** - Macrohood.
* **4** - Deprecate.

<img width="740" alt="screen shot 2016-06-08 at 5 09 01 pm" src="https://cloud.githubusercontent.com/assets/18567700/15915150/b6463fea-2d9b-11e6-855c-f6736773b948.png">

_(Photo: Assigning records' status in QGIS)_

Remember - not all of the existing neighbourhood records matched to an SF OpenData geometry (91 new records were given existing IDs, but there were 156 existing neighbourhood records). This begs the question: *What should happen to the 65 leftover neighbourhood records?* 

Well, there are three options for these 65 leftover records:

* **Deprecate** the record, as it was never a valid neighbourhood to begin with.
* **Reclassify** the record as a microhood and give it a `parented_by` value for the neighbourhood it falls within.
* **Upgrade** the neighbourhood records to a macrohood (see: *Sunset, Richmond, Downtown*).

Note: When we update Who's On First neighbourhoods to default to a new geometry, we also need to preserve the earlier Zetashapes geometry as an alt-geometry. An alt-geometry is a dedicated Who's On First record that only contains source information and a geometry - check out an example of an alt-geometry [here](https://github.com/whosonfirst/whosonfirst-data/blob/master/data/859/225/83/85922583-alt-mapzen.geojson).

Now that the SF OpenData geometries have been adjusted and reflect the geometries that we want to import into the Who's On First Data repository, our leftover Who's On First neighbourhood records (new micro hoods) in San Francisco need to be adjusted to align with the SF OpenData geometries. This is important because microhoods should _generally_ not overlap neighbourhoods. As you can see below, the microhoods (filled color) were clipped in QGIS to align with new SF OpenData geometries (blue borders). 

<img width="750" alt="screen shot 2016-06-08 at 4 57 34 pm" src="https://cloud.githubusercontent.com/assets/18567700/15914947/124837aa-2d9a-11e6-95e7-52ccabbbceca.png">

_(Photo: SF OpenData neighbourhood data and updated WOF microhoods projected in QGIS)_

Also, note that the new microhood shapes can be generalized slightly (shown below). The Zetashapes occassionally cut through neighbourhoods at odd angles, so adding a missing block or two into your new microhood geometry is acceptable. Notice the new  Doelger City shape shifted slightly to include one block and remove another.

<img width="740" alt="screen shot 2016-06-09 at 1 32 06 pm" src="https://cloud.githubusercontent.com/assets/18567700/15946900/bd584f5a-2e4d-11e6-840c-5065dbc000a9.gif">

_(GIF: Neighbourhood geometries being cut to become new micro hood geometries)_

This work was done using the Split Features tool in the Advanced Digitizing Toolbar in QGIS. This toolbar does not automatically appear in QGIS; to access the Advanced Editor Toolbar (below), we'll need to enable it under QGIS's View tab. Navigate to the View tab in QGIS and select `Toolbars` > `Advanced Digitiing Toolbar`. 

<img width="740" alt="screen shot 2016-06-09 at 1 32 06 pm" src="https://cloud.githubusercontent.com/assets/18567700/15945980/a257fb8c-2e49-11e6-911b-a3cbd671d7ec.png">

_(Photo: Advanced Digitizing Toolbar in QGIS)_

##Hierarchy

###Neighbourhoods

<img width="740" alt="neighbourhoods" src="https://cloud.githubusercontent.com/assets/18567700/15914919/bf4b2e5e-2d99-11e6-93d3-15979b086b23.png">

_(Photo: SF OpenData updated and new neighbourhood data projected in QGIS)_

**List of Neighbourhoods from SF OpenData**

_ | _
--- | --- 
`Alamo Square` | `Anza Vista`
`Apparel City`|`Aquatic Park / Ft. Mason`
`Ashbury Heights`|`Balboa Terrace`
`Bayview`|`Bernal Heights`
`Bret Harte`|`Buena Vista`
`Candlestick Point SRA`|`Castro`
`Cathedral Hill`|`Cayuga`
`Central Waterfront`|`Chinatown`
`Civic Center`|`Clarendon Heights`
`Cole Valley`|`Corona Heights`
`Cow Hollow`|`Crocker Amazon`
`Diamond Heights`|`Dogpatch`
`Dolores Heights`|`Downtown / Union Square`
`Duboce Triangle`|`Eureka Valley`
`Excelsior`|`Fairmount`
`Financial District`|`Fishermans Wharf`
`Forest Hill`|`Forest Knolls`
`Glen Park`|`Golden Gate Heights`
`Golden Gate Park`|`Haight Ashbury`
`Hayes Valley`|`Holly Park`
`Hunters Point`|`India Basin`
`Ingleside`|`Ingleside Terraces`
`Inner Richmond`|`Inner Sunset`
`Japantown`|`Laguna Honda`
`Lake Street`|`Lakeshore`
`Laurel Heights / Jordan Park`|`Lincoln Park / Ft. Miley`
`Little Hollywood`|`Lone Mountain`
`Lower Haight`|`Lower Nob Hill`
`Lower Pacific Heights`|`Marina`
`McLaren Park`|`Merced Heights`
`Merced Manor`|`Midtown Terrace`
`Mint Hill`|`Miraloma Park`
`Mission`|`Mission Bay`
`Mission Dolores`|`Mission Terrace`
`Monterey Heights`|`Mt. Davidson Manor`
`Nob Hill`|`Noe Valley`
`North Beach`|`Northern Waterfront`
`Oceanview`|`Outer Mission`
`Outer Richmond`|`Outer Sunset`
`Pacific Heights`|`Panhandle`
`Parkmerced`|`Parkside`
`Parnassus Heights`|`Peralta Heights`
`Polk Gulch`|`Portola`
`Potrero Hill`|`Presidio Heights`
`Presidio National Park`|`Presidio Terrace`
`Produce Market`|`Rincon Hill`
`Russian Hill`|`Seacliff`
`Sherwood Forest`|`Showplace Square`
`Silver Terrace`|`South Beach`
`South of Market`|`St. Francis Wood`
`St. Marys Park`|`Stonestown`
`Sunnydale`|`Sunnyside`
`Sutro Heights`|`Telegraph Hill`
`Tenderloin`|`Treasure Island`
`Union Street`|`University Mound`
`Upper Market`|`Visitacion Valley`
`West Portal`|`Western Addition`
`Westwood Highlands`|`Westwood Park`
`Yerba Buena Island`| 

There were two outcomes with the new SF OpenData neighbourhood records. These outcomes were either:

* A - The modified government provided record was joined to an existing Who's On First record and the geometry was updated.

* B - The modified government provided record did not join to an existing record. A new ID and record for the neighbourhood feature was created.

#####Updated Neighbourhoods

A .geojson file (with an ID field) was created for neighbourhood records that have new geometries. This .geojson was imported and the following occurred:

* Moved existing geometry to an alt-geometry.
* Add a new geometry to the existing 
* All "contained by" records were found and the hierarchy was rebuilt (in order of placetype).
* Reindexed the Point-In-Polygon (PIP) server (PIP to PostGIS).

For cases where neighbourhood names were not an exact match between SF OpenData and Who's On First (remember `Haight Ashbury` vs. `Haight-Ashbury`?), make sure we  preserve the unused name as a `variant` name (below).

> "name:eng_x_variant":[ 
> 
>       "Haight-Ashbury"
>       
>   ],

#####New Neighbourhoods

A .geojson file (without an ID field) was created for new neighbourhood records that have not been assigned a current WOF ID. This .geojson was imported and the following occurred:

* All "contained by" records were found and the hierarchy was rebuilt (in order of placetype).
* Reindexed the PIP server (PIP to PostGIS).

While the hierarchy rebuilding and reindexing of the PIP server is an automated process we've developed at Mapzen, these steps can be replicated manually. Essentially, these steps will update parent IDs for venue records in San Francisco. Venues are assigned a parent ID based on what administrative boundary they fall within, and because we have altered many of our neighbourhood boundaries in San Francisco, the venues' parent IDs will need to be updated accordingly. If a city has a minor amount of venue records, this work can be completed by hand, but a city with a substantial amount of venue records, a workflow like the one we've used in San Francisco is likely the best option.

###Macrohoods

Three current neighbourhood records were "promoted" to macrohood records. These neighbourhoods - Richmond District, Sunset District, and Downtown - were created by combining geometries from the SF OpenData neighbourhoods. To combine geometries, the Dissolve tool in QGIS was used. The new Sunset District macrohood record, for example, was created by selecting neighbourhood records that fall completely within the area we're designating as the Sunset District macrohood. In this case, those neighbourhoods were  Outer Sunset, Parkside, Golden Gate Heights, and Inner Sunset. Then, the Dissolve tool was used to export the merged geometry of these four neighbourhood geometries by clicking the "Vector" dropdown menu and selecting `Geoprocessing Tools` > `Dissolve`.

A similar case was made for the Mission District, but because "The Mission" is a valid neighbourhood in addition to a macrohood, the existing record stayed in the Who's On First repository as a neighbourhood and a new record was created for the Mission District macrohood. These four records (below) were imported as new macrohoods.

<img width="740" alt="macrohoods" src="https://cloud.githubusercontent.com/assets/18567700/15914917/bf30ac3c-2d99-11e6-9b2f-8815281fa554.png">

_(Photo: SF OpenData neighbourhood data and new macrohoods projected in QGIS)_

These four macrohood records will parent the new and updated neighbourhood records that fall within their respective boundaries. A .geojson file with three macrohoods (Sunset, Richmond, and Downtown) was created with IDs (the IDs correspond to current neighbourhood records that should be promoted to macrohood records) and a separate .geojson with the new Mission District macrohood was created. This .geojson was imported and the following occurred:

* All "contained by" records were found and the hierarchy was rebuilt (in order of placetype).
* Reindexed the PIP server (PIP to PostGIS).

###Microhoods

<img width="740" alt="microhoods" src="https://cloud.githubusercontent.com/assets/18567700/15914918/bf343bf4-2d99-11e6-9487-4f7d9b6494f0.png">

_(Photo: SF OpenData neighbourhood data and updated WOF microhoods projected in QGIS)_

All microhood records that were created were originally neighbourhood records in the Who's On First repository. In each case, the neighbourhood record did not match names with the imported SF OpenData geometries and, therefore, would be demoted to a new microhood record (minus the three neighbourhood records that were promoted to macrohood). 

Next, we need to assign each new microhood record needed a new [Brooklyn Integer](www.brooklyninteger.com) (described above). Lastly, since this `wof:placetype` change was a "Significant Event," new microhood records need to supersede the original neighbourhood records and the original neighbourhood records needed to be superseded_by these new microhood records.

A .geojson file (with an ID field) was created for current neighbourhood records that were "demoted" to microhoods. This .geojson was imported and the following occurred:

* All "contained by" records were found and the hierarchy was rebuilt (in order of placetype).
* Simple supersedes and supersedes_by updates.
* Reindexed the PIP server (PIP to PostGIS).

###San Francisco

Now that we've fixed our neighbourhood shapes, what about the city shape? 

The Who's On First shape for San Francisco was great, however, [a new geometry of San Francisco](https://github.com/whosonfirst/whosonfirst-data/blob/master/data/859/225/83/85922583-alt-mapzen.geojson) without the outlying areas (Treasure Island and Farallon Islands) was produced as a new alt-geometry (comparison below). 

<img width="750" alt="screen shot 2016-06-10 at 10 04 44 am" src="https://cloud.githubusercontent.com/assets/18567700/15972352/e760dfd8-2ef2-11e6-8c48-b178987167db.png">

This new geometry was created using the Dissolve tool in QGIS with an input of the new neighbourhood geometries from SF OpenData. This alt-geometry was more deatiled than the [current outline for San Francisco](https://github.com/whosonfirst/whosonfirst-data/blob/master/data/859/225/83/85922583.geojson) and is (debatably) the general outline that most consider the San Francisco locality.

##Outliers

In addition to the updates above, a few one-off changes needed to be done to fix issues we haven't already discussed. 

* The Westlake neighbourhood in Daly City had an incorrect parenting of San Francisco. This record needed to have its `hierarchy` and `parented_by` fields updated to replace the ID for Daly City with the ID for San Francisco. This would qualify as a significant event, so the record was deprecated and superseded to a new record for this neighbourhood.
* The Transmission neighbourhood in San Francisco need to be deprecated and given an `mz:is_funky` value of `1`, as it is not a neighbourhood of San Francisco. Alternatively, this record could have been "demoted" to a micro hood if it was deemed a valid micro hood.
* The Ft. Winfield Scott neighbourhood in Marin needed to be updated with a new geometry and correct parenting (similar to Westlake). This was also a significant event, so the record was deprecated and superseded to a new record for this neighbourhood.

We also have to ensure that all microhood, neighbourhood, and macro hood records are given appropriate `mz:min_zoom` and `mz:max_zoom` values. These values should be consistent across place types, as they are used to determine at what zoom level the name label will appear. These should default to zoom `15` (min) and `18` (max), and the min should range up to `13` for more important neighbourhood.

##Conclusion

This was an exercise in data curation and data management that will undoubtedly be replicated in other cities around the world. Taking a look at cities like [New York City](https://whosonfirst.mapzen.com/spelunker/id/85977539/descendants/?&placetype=neighbourhood#9/40.6805/-74.0656), [Buenos Aires](https://whosonfirst.mapzen.com/spelunker/id/85668081/descendants/?&placetype=neighbourhood#11/-34.5939/-58.4518), [Helsinki](https://whosonfirst.mapzen.com/spelunker/id/101748417/descendants/?&placetype=neighbourhood#11/60.2107/24.9411), and [Cape Town](https://whosonfirst.mapzen.com/spelunker/id/101928027/descendants/?&placetype=neighbourhood#10/-34.0028/18.4627), for example, show that we still have work to do to improve our neighbourhood records. The workflow used to update neighbourhood boundaries in San Francisco can and will be replicated for other cities around the world. A few take-aways:

* When it comes to neighbourhood boundaries, there is no right answer.
* There will always be an argument for and against a change to a neighbourhood boundary.
* Macrohoods, neighbourhoods, and microhoods are ever-changing.

 Please remember - some of this work is automated and some of this work is not. Please contact us via an [issue](https://github.com/whosonfirst/whosonfirst-data/issues/new) or an [email](stephen.epps@mapzen.com) to work through the best approach for your city.

**Happy mapping!**