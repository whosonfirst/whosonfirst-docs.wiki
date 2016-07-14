This wiki is meant to act as a walk-through for joining Quattroshapes points to newly created ADMIN1, ADMIN2, and ADMIN3 geometries. A specific task that likely will not be useful or reproducable for another issue, but specific specific enough to warrant a unique wiki :)

***Workflow:***

**Prepping shapefiles**

- Create a new “joinme” field on the polygon shapefile _('lower name' + 'placetype' + 'isocode' + 'mapshaper-generated* X' + 'mapshaper-generated Y')_. This shapefile will need to be created using Mapshaper functions in the terminal, see below.
- Create new shapefiles of Quattroshapes points for each `_placetype`
- Create new “joinme” field on each Quattroshapes `_placetype` shapefile _('lower name' + placetype + isocode + centoid lat + centroid long)_
- Join Quattroshapes point file to polygon shapefile using "joinme" field

**Joining and copying attribtues:**

- Copy `qs_id` field from Quattroshapes point file to polygon file
- Query polygon file to display features where `qs_id` is `NULL`
- Join by attributes (target layer is polygon shapefile)
- Create new shapefile in shps folder when prompted
- New shapefile with location join added to TOC

**To the new shapefile:**

- Add _levenstein distance_ column
- Add _length(name)_ column
- Add _length(admin1)_ column
- Add _max(length field)_ column
- Add _levenstein column / max length_ field column


- If new column is less than .35, **keep**. Go through the rest.
- With "kept" records, copy `qs_id` to new field.
- Any record with `qs_id` will be imported.

________
*This value is generated in the terminal using [Mapshaper](https://github.com/mbloch/mapshaper). Mapshaper produces a X and Y value based on the shape of a geometry, rather than a pure centroid X,Y. Useful when trying to join Quattroshpes points to the center of polygons. Terminal command to create X and Y values for a shapefile in a specific directory:

`mapshaper Ireland_Counties.shp -each 'mps_x=$.innerX, mps_y=$.innerY' -o test1.shp`