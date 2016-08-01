_Move some of this to the tutorial itself._

Before beginning Step 1 of the [Neighbourhood Update](https://github.com/whosonfirst/whosonfirst-docs/wiki/Issue-%23125---A-Guide-to-Updating-Neighbourhood-Records-in-Who's-on-First-%28part-1%29) tutorial, Windows users will need to take specific steps ensure their machines are able complete the tasks at hand. Because our tutorial was written for a Mac OS user, we'll need to install Windows-specific modules and utilites. 

- Make sure you have Powershell 3.0 (for Windows) before beginning any GitHub work from your terminal. Powershell 3.0 can be found [here](https://www.microsoft.com/en-us/download/details.aspx?id=34595).

- For users who do not have Python 2.7+ installed, make sure you have updated `setuptools` for Python. This allows our utilities to install. `setuptools` is included in Python 2.7+. A manual download can be found [here](https://pypi.python.org/pypi/setuptools).

- Download the Shapely module, which can be found [here](https://pypi.python.org/pypi/Shapely).

- Download the .URI and requests modules by cloning the `py-mapzen-whosonfirst-utils' repository [here](https://github.com/whosonfirst/py-mapzen-whosonfirst-utils).

- Clone the [`whosonfirst-properties`](https://github.com/whosonfirst/whosonfirst-properties) GitHub repository.

- Ensure GDAL 2.1 is being used by QGIS, as older versions don't automatically update with download. Installing the newest version (2.14+) of QGIS is quick fix. Download the newest version of QGIS [here](http://www.qgis.org/en/site/).

- In the [`csv-to-feature-collections.py`](https://github.com/whosonfirst/py-mapzen-whosonfirst-utils/blob/master/scripts/wof-csv-to-feature-collection) script, update the filepath on line 63 to reflect the filepath on your local machine.