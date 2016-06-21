_Before you jump into part two of editing Who's on First neighbourhood records, make sure to check out [part one](https://github.com/whosonfirst/whosonfirst-docs/wiki/Issue-%23125---A-Guide-to-Updating-Neighbourhood-Records-in-Who's-on-First-%28part-1%29_)!_


#Updating Who's on First Neighbourhood Records (part 2)

##5. Update Records

In the first part of the tutorial we found open data, and modified it to work with Who's On First. Now for the fun part - preparing our data for import into the project.

Who's on First treats each placetype slightly different, so we've broken this section down by placetype to detail what work needs to take place for each.

In this section, you will:

* Update and create new **neighbourhoods**
* Create new **macrohoods**
* Create new **micrhoods**
* Update a **locality**
* Take care of any **outliers**
* File the **Pull Request**
* Have a **drink**

###Neighbourhoods

<img width="600" alt="SF OpenData updated and new neighbourhood data projected in QGIS" src="https://mapzen-assets.s3.amazonaws.com/images/sf-neighbourhood-updates/all_hoods.png">

_Photo: SF OpenData updated and new neighbourhood data projected in QGIS._

**List of Neighbourhoods from SF OpenData**

`Alamo Square` `Anza Vista` `Apparel City` `Aquatic Park / Ft. Mason` `Ashbury Heights` `Balboa Terrace` `Bayview` `Bernal Heights` `Bret Harte` `Buena Vista` `Candlestick Point SRA` `Castro` `Cathedral Hill` `Cayuga` `Central Waterfront` `Chinatown` `Civic Center` `Clarendon Heights` `Cole Valley` `Corona Heights` `Cow Hollow` `Crocker Amazon` `Diamond Heights` `Dogpatch` `Dolores Heights` `Downtown / Union Square` `Duboce Triangle` `Eureka Valley` `Excelsior` `Fairmount` `Financial District` `Fishermans Wharf` `Forest Hill` `Forest Knolls` `Glen Park` `Golden Gate Heights` `Golden Gate Park` `Haight Ashbury` `Hayes Valley` `Holly Park` `Hunters Point` `India Basin` `Ingleside` `Ingleside Terraces` `Inner Richmond` `Inner Sunset` `Japantown` `Laguna Honda` `Lake Street` `Lakeshore` `Laurel Heights / Jordan Park` `Lincoln Park / Ft. Miley` `Little Hollywood` `Lone Mountain` `Lower Haight` `Lower Nob Hill` `Lower Pacific Heights` `Marina` `McLaren Park` `Merced Heights` `Merced Manor` `Midtown Terrace` `Mint Hill` `Miraloma Park` `Mission` `Mission Bay` `Mission Dolores` `Mission Terrace` `Monterey Heights` `Mt. Davidson Manor` `Nob Hill` `Noe Valley` `North Beach` `Northern Waterfront` `Oceanview` `Outer Mission` `Outer Richmond` `Outer Sunset` `Pacific Heights` `Panhandle` `Parkmerced` `Parkside` `Parnassus Heights` `Peralta Heights` `Polk Gulch` `Portola` `Potrero Hill` `Presidio Heights` `Presidio National Park` `Presidio Terrace` `Produce Market` `Rincon Hill` `Russian Hill` `Seacliff` `Sherwood Forest` `Showplace Square` `Silver Terrace` `South Beach` `South of Market` `St. Francis Wood` `St. Marys Park` `Stonestown` `Sunnydale` `Sunnyside` `Sutro Heights` `Telegraph Hill` `Tenderloin` `Treasure Island` `Union Street` `University Mound` `Upper Market` `Visitacion Valley` `West Portal` `Western Addition` `Westwood Highlands` `Westwood Park` `Yerba Buena Island` 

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