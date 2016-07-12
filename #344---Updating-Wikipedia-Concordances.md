---
layout: page
category: blog
title: Concordances with Wikipedia data
excerpt: Collecting and analyzing Wikipedia data to extract useful information.
image: https://s3.amazonaws.com/mapzen-assets/images/Wikipedia-data-blog/Wiki_WOF.PNG
authors: [okavvada]
tags: [data, whosonfirst]
---

![Wikipedia Concordances Main Image](https://s3.amazonaws.com/mapzen-assets/images/Wikipedia-data-blog/Wiki_WOF.PNG)
_Photo Reference: 
[Wikipedia](https://www.wikipedia.org/), [Stay Connected](https://theinnovationenterprise.com/summits/global-sports-innovation-summit-boston/stay-connected)

### Concordances with Wikipedia data

A map is essentially a compilation of a variety of data; Having good quality data on a map might seem obvious but it is a struggle to provide quality control and updates, especially when working with open data. 

Wikipedia is an internet encyclopedia which was collaboratively built by its users. It is currently a huge source of information as it involves more than 5,000,000 articles to date covering many subjects and disciplines. The benefit of Wikipedia is that it has come to be one of the most popular websites, constantly evolving and one of the largest general reference work. Making our data able to connect to the large pool of information Wikipedia has and “hold hands” with it is an added benefit to our maps.

Our vision is to be able to make a unique connection between our [Who's on First](https://whosonfirst.mapzen.com/) (WOF) data and the corresponding Wikipedia page. [Who's on First](https://whosonfirst.mapzen.com/) is our own gazetteer of places, where all the data have a unique identifier number and a list of properties. By making this connection and essentially “holding hands” with Wikipedia we can provide our users with the large variety of information Wikipedia has to offer on the accessible platform of our maps.  
 
 
###Wikipedia Structure
The first step is to understand the format of Wikipedia’s database. Wikipedia has a web service API that provides access to its main wiki features, data and meta-data, namely the MediaWiki API. You can make HTTP request to the API via a URL and return the results in several different formats (JSON, XML and native PHP). This API as all other API’s has a specific syntax for queries which takes some getting used to and is extensively described in the documentation section of the Wikipedia API (for more info and reference guide see [MediaWiki, API](https://www.mediawiki.org/wiki/API:Main_page)). 

A template URL for requesting the content of a Wikipedia page from the web service API would consist of the “endpoint” which is the home page of the MediaWiki API <code>https://en.wikipedia.org/w/api.php</code> followed by the specific arguments that define the request. The request consists of the action which implements a variety of interactions with the API with the most popular one being the “query” action used to get specific types of information. As a simple example to request the content of the San Francisco Wikipedia page would look like: <p><code>https://en.wikipedia.org/w/api.php?action=query&titles=San%20Francisco&prop=revisions&rvprop=content&format=json</code></p> The tricky part is to identify the type of action you need to perform and the properties of that action to get the data that you need. 
To make multiple requests through python you can use the <code>requests</code> python package (see code snippet below):
<p><code>request_API = ("https://en.wikipedia.org/w/api.php?action=query&titles=%s&prop=revisions&rvprop=content&format=json" %name)</code></p>
<p><code>result_request=requests.get(request_API)</code></p>

To make things a little more helpful or complicated (your choice), Wikipedia has a separate project called Wikidata that acts as a central storage space (secondary database) for all the structured data Wikipedia handles. We are introducing Wikidata as in this structured data format, each Wikipedia entry (you can think of this as a Wikipedia page) is assigned a unique identifiable number which is extremely helpful as it is provides a connection between all the different Wikipedia”s (country specific, and they are a lot… 282 of them!). For example, [Spain](https://en.wikipedia.org/wiki/Spain) would be the English Wikipedia page for Spain and [España](https://es.wikipedia.org/wiki/Espa%C3%B1a) would be the Spanish version of the same city. As a result, in order to find the specific city in the Wikipedia of your choice, you would need to know the language initials of the Wikipedia page along with the title of the page in that language. 

To concentrate all the information from the different Wikipedia's on a single entry, the Wikidata ID number is required. This value would point to the Wikidata web page which for the Spain example would be [Spain](http://www.wikidata.org/wiki/Q29) and would have entries for both of the articles mentioned above. As you can imagine, in the map making world, where it involves information from many different countries and in many different languages having a uniquely identifiable number for each entry is highly valuable. So our first priority is to connect our [Who’s on First](https://whosonfirst.mapzen.com/) data to Wikipedia and get the Wikidata ID number so we can have a unique and exact relationship between our data and the corresponding Wikipedia entry. 

MediaWiki offers another useful tool that we took advantage of and that is the Wikidata query service. This tool provides access to the Wikidata information through a [SPARQL API](https://query.wikidata.org/) which allows to formulate queries in a similar fashion to SQL. Using this service, we were able to request specific information, such as population data, for a group of administrative places all at once. The syntax required for this service can be a bit confusing and intimidating but MediaWiki offers some examples that can be used as a guide to formulate your own queries. 


###Wikipedia Titles
The ultimate goal of this work was to find a way to connect our data with Wikipedia and extract useful information from Wikipedia for each of our entries. Ultimately, we wanted to get the original Wikipedia titles of our places (for example the borough that is called “Bronx” in our database is named “The Bronx” in Wikipedia or “Queenstown” locality is named “Queenstown, New Zealand” in Wikipedia etc), the Wikidata ID of each entry, the Wikipedia url and all the localized language translations of each place. In addition, we wanted to get population data for the administrative places, elevation from the sea level, area and latitude and longitude coordinates. The entire code structure can be found in this [Repository](https://github.com/mapzen-data/wikipedia-notebooks).

The first step of making the connection with Wikipedia data was to identify a connection point. Wikipedia allows you to search its database for String characters and returns the closest Wikipedia page title. We used this API query to identify the potential original Wikipedia page title for all the administrative places in our database using the WOF name as the key input argument. A sample python request using the <code>requests</code> python package for the original Wikipedia titles (`wk:page`) is shown below:

    request_API = ("https://en.wikipedia.org/w/api.php?action=query&list=search&srsearch=%s&srprop=title&srlimit=1&format=json" %name)
    result_request=requests.get(request_API)

This worked relatively well but as you can imagine for the cases that our field had the same or similar names, Wikipedia could not parse out which placetype we were looking for, as placetype is not part of the search engine, and as a result it returned Wikipedia page titles that were not the ones we were looking for. This required a cleanup process of the returned page titles to identify which ones were valid and which ones were not. For example, in the table below you can see a selected subset of the results that we got from Wikipedia `wk:page` for each WOF `name`. 

<img width="480" alt="Subset of original Wikipedia concordances" src="https://mapzen-assets.s3.amazonaws.com/images/Wikipedia-data-blog/original.png">

Some of the presented results are correct, some are obviously wrong and some might or may not be correct. We had to figure out “tricks” in order to massively edit the returned data and select only the subset of the results that seemed correct so we would not input wrong Wikipedia concordances to our database. This involved a classification process of all entries to whether we thought of the result name matched the input name. The entire code for the data clean up can be found in the [IPYNB](https://github.com/mapzen-data/wikipedia-notebooks/blob/master/Jupyter_notebooks_with_analysis/Find_original_wikipedia_title_and_wordcount.ipynb).

The first step involved identifying and disregarding any returned Wikipedia titles that included a number in their name as they would not probably be results we were looking for. In addition to numbers, page titles that included the words list, timeline, birthday, political, environmental or music would probably point to aggregate Wikipedia pages that were not of interest to us.  This would help eliminate false Wikipedia concordances such as the ones listed below.

<img width="520" alt="Wrong Wikipedia concordances" src="https://mapzen-assets.s3.amazonaws.com/images/Wikipedia-data-blog/lists_music.png">

Another easy fix was to try and find results that were not referring to the same placetype even though their names might match. Such examples would be entries that did not have the word “Airport” or “Facility” in both the input name as well as the returned Wikipedia page. On the other hand, if the words “District” of “Municipality” were included in the returned result, they were classified as correct as we were looking for administrative places. Wikipedia sometimes returned the disambiguation page as a page title result which was disregarded. 

<img width="500" alt="Wikipedia concordances referring to different placetypes" src="https://mapzen-assets.s3.amazonaws.com/images/Wikipedia-data-blog/airport.png">

For the remaining results, we calculated the [Levenshtein distance](https://en.wikipedia.org/wiki/Levenshtein_distance) of the input name and the result name which is a metric for quantifying the difference between two string sequences. This value would be used as a metric for dissimilarities between the two names. To avoid misclassifying occurrences that involved some kind of hierarchical order for example (Scottsville vs. Scottsville, Kentucky), we calculated a separate the Levenshtein distance between the Wikipedia result and the name after joining it with its corresponding region or country. 

The Levenshtein distance metric would provide insight on which entries were probably correct, thus their names were as similar as possible. This did not only include entries that matched 100% with the Levenshtein distance metric but we were flexible enough to accept up to 30% dissimilarities (see “Tafaraoui Airport” example). Dissimilarities more that 80% of the strings were marked as not correct. Below you can identify some examples that were classified with the use of the Levenshtein distance.

<img width="960" alt="Wikipedia concordances and their Levenshtein distances" src="https://mapzen-assets.s3.amazonaws.com/images/Wikipedia-data-blog/leve.png">

The final mass classification involved checking for placetypes in the WOF data and the results from the Wikipedia page. Each of the WOF entries has a placetype associated with it that describes its hierarchy. If for each entry the result Wikipedia entry placetype did not match our WOF placetype we would disregard the result. For the results that Wikipedia did not have a placetype or did not have one that matched our data if the same Wikipedia page was pointing to more than one WOF entries we would connect the Wikipedia page to our entry with the higher ranking of a placetype in the hierarchy of places (see example of China in the table below).

<img width="420" alt="Wikipedia concordances with placetype fixes" src="https://mapzen-assets.s3.amazonaws.com/images/Wikipedia-data-blog/placetype.png">

The final stage was to manually classify the entries as correct or not by going through the ones not yet classified especially in the areas where we had personal knowledge. The Slavic and Greek languages were classified by hand as it was impossible to find a point of connection between the different alphabets. A snippet of our data and their final classification is shown in the table below. After cleaning up the data gathered from Wikipedia we ended up with about 155,000 of entries with Wikipedia titles classified as correct, 24,000 were uncertain and 81,000 were classified as wrong.

<img width="580" alt="Subset of Wikipedia concordances after clean up" src="https://mapzen-assets.s3.amazonaws.com/images/Wikipedia-data-blog/final.png">

###Wikidata IDs
Having identified the correct Wikipedia page title for most of our entries we then requested the Wikidata ID for each page in our dataset. This returned a unique identifiable value for each entry that had an original Wikipedia title. These values are extremely useful as they provide a point of connection between all the different Wikipedias in the 282 different languages where the data is stored in a structured way. A sample python request using the <code>requests</code> python package for the Wikidata IDs (`wd:id`) is shown below:
<p><code>request_API = ("https://en.wikipedia.org/w/api.php?action=query&prop=pageprops&titles=%s&format=json" %name)</code></p>
<p><code>result_request=requests.get(request_API)</code></p>

We also requested the word count of each web page from the Wikipedia API. This will help generate a quantifiable metric for assessing the importance of each place and will be described in a future post. A sample python request using the <code>requests</code> python package for the `wordcount` is shown below:
<p><code>request_API= ("https://en.wikipedia.org/w/api.php?action=query&list=search&srsearch=%s&srprop=wordcount&srlimit=1&format=json" %name)</code></p>
<p><code>result_request=requests.get(request_API)</code></p>

A subset of our data with the corresponding Wikidata IDs is shown below.

<img width="620" alt="Wikipedia concordances with Wikidata IDs" src="https://mapzen-assets.s3.amazonaws.com/images/Wikipedia-data-blog/wd_ids.png">

###Wikipedia languages 
Another important feature we were interested in getting from Wikipedia was different language translations. Wikipedia has been designed in many different languages and also gives aliases to names for localized languages. This information would be valuable on a map and a search engine. Some entries would have many Wikipedia aliases which would mean that consecutive API calls had to be made to get all the aliases for each place as each return only gave us a certain number of aliases at a time. The average number of language aliases that each place would have was 15 but some places could have up to 266. A sample python request using the <code>requests</code> python package for the languages is shown below:
<p><code>request_API= ("https://en.wikipedia.org/w/api.php?action=query&titles=%s&prop=langlinks&format=json" %name)</code></p>
<p><code>result_request=requests.get(request_API)</code></p>

 See an example of different language aliases below for Yosemite Valley.

<img width="200" alt="Wikipedia languages" src="https://mapzen-assets.s3.amazonaws.com/images/Wikipedia-data-blog/language.png">

###Wikipedia demographics and location data
For the administrative places, it would be great if we could add more information on population, elevation from sea level and location coordinates. Since this data cannot be directly accessed from the MediaWiki API requests, we used the Wikidata query service through [SPARQL API](https://query.wikidata.org/). By using SPARQL we were able to get population, elevation and location data for some administrative places in Wikipedia.

The bottleneck of this process is that Wikipedia categories are not well defined so it is hard to search for all administrative places as they can be under many different categories. We searched for the most prominent ones like countries, regions, counties, cities, towns, villages, neighborhoods, airports and archaeological sites and then by using the Wikidata IDs joined them to our administrative places dataset. We were able to add population data to about 5,500 of our places, elevation to 10,000 and latitude and longitude to about 26,000. 

<img width="960" alt="Wikipedia concordances with population data" src="https://mapzen-assets.s3.amazonaws.com/images/Wikipedia-data-blog/populations.png">


###We love our data! (but it can always be improved...) 
Wikipedia is a huge source of information and we are proud to have our gazetteer "holding hands" with it. It is still a work in progress and as new data is coming in we need to update our concordances to stay up to date. You can get a glimse of the connection with Wikipedia by using our [Spelunker](https://mapzen.com/blog/spelunker-jumping-into-who-s-on-first/). Lists of all the WOF places with [concordances](https://whosonfirst.mapzen.com/spelunker/concordances/), with [Wikidata concordances](https://whosonfirst.mapzen.com/spelunker/concordances/wikidata/#6/48.953/26.622) and with [Wikipedia concordances](https://whosonfirst.mapzen.com/spelunker/concordances/wikipedia/#3/63.78/23.49). By using our Wikipedia connection we were able to add additional properties to our data such as preferred names, wikidata ID and links to the Wikipedia url. See [Italy](https://whosonfirst.mapzen.com/spelunker/id/85633253/#5/41.546/12.560) example, were all the local names are under the tab `names` and the Wikipedia concordances under `wof` - `concordances`. We wish to use this data for other types of analyses as well, such as a ranking method of feature importance to help mapping and search. We will keep you posted!
