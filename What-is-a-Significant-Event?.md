
_In Progress_

###Significant Events

This document is meant to describe what changes to WOF records would be deemed a "Significant Event" and the workflows around such changes.

As the world is in a state of constant change, WOF records are constantly changing. With certain record updates (like most changes to `wof:name` fields), a simple field update and update to the`lastmodified` date field is sufficient. However, if a WOF record is updated due to a "Significant Event," a new record will be made and the following updates should be made:

**Examples:**

- Change the `placetype`
- Changes geometry more than 50% (area, length, move the the thing more than 10 km), once the geometry is stable.

Some things that are grey areas:

- Change the parent
- Disputed areas that are claimed by more than one parent id
- Geometry changes that are less than 50%
- Name changes that change the name, not the spelling of the name

#####Existing/Old Record
* Update the `superseded_by` field to include the new record's ID.
* Add/update the `edtf_deprecated` with the date of the new record's creation (format: YYYY-MM-DD).

#####New Record
* Update the `supersedes` field to include the old record's ID.

####Updates that qualify as a "Significant Event":

Generally, the `wof:_____________` fields are the only fields updated in WOF records. 

Note: Fields that do not begin with `wof:` are imported attributes from source data, so these fields should not be edited; it is important to preserve these fields.  

* `wof:belongs_to`
* `wof:belongsto`
* `wof:breaches`
* `wof:concordances`
* `wof:country`
* `wof:geomhash`
* `wof:hierarchy`
* `wof:id`
* `wof:lang`
* `wof:lang_x_official`
* `wof:lang_x_spoken`
* `wof:lastmodified`
* `wof:name`
* `wof:parent_id`
* `wof:placetype`
* `wof:superseded_by`
* `wof:supersedes`
* `wof:tags`
* `geometry`

####Updates that do not qualify as a "Significant Event":

* `wof:belongs_to`
* `wof:belongsto`
* `wof:breaches`
* `wof:concordances`
* `wof:country`
* `wof:geomhash`
* `wof:hierarchy`
* `wof:id`
* `wof:lang`
* `wof:lang_x_official`
* `wof:lang_x_spoken`
* `wof:lastmodified`
* `wof:name`
* `wof:parent_id`
* `wof:placetype`
* `wof:superseded_by`
* `wof:supersedes`
* `wof:tags`
* `geometry`