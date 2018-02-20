In order to use geo-annotation functionality, you need to import one or more gazetteers via the __gazetteer administration page__. The page is located at [/admin/gazetteers](http://localhost:9000/admin/gazetteers). Log in as a user with administrator privileges to access this page (e.g. the initial 'recogito' user).

___Note:__ importing a gazetteer can take a while, and the admininstration pages are work in progress. There is no progress tracking or fancy functionality there yet (bear with us). For the time being, you can track progress by querying Recogito's JSON Place API at [http://localhost:9000/api/place/search?q=*](http://localhost:9000/api/place/search?q=*&pretty=true)_

### Where to find gazetteer data files

Recogito supports upload of data files conforming to the [Pelagios Gazetteer Interconnection Format](https://github.com/pelagios/pelagios-cookbook/wiki/Pelagios-Gazetteer-Interconnection-Format). At the moment, the following gazetteers make their data available in this format :

- __[Digital Atlas of the Roman Empire](http://dare.ht.lu.se/)__. An up-to-date data file is maintained at [http://dare.ht.lu.se/export_pelagios3.ttl.gz](http://dare.ht.lu.se/export_pelagios3.ttl.gz) (For convenience, you can also find a snapshot of this file from February 2018 in the `/gazetteers` folder of this repository.) 

- __[Vici.org](https://vici.org/)__. An up-to-date data file is maintained at [http://vici.org/vici/all/rdf](http://vici.org/vici/all/rdf).

- __[China Historical GIS](http://maps.cga.harvard.edu/chgis/)__. A zipped file is available at [http://github.com/vajlex/tgaz/tree/master/data/rdf](http://github.com/vajlex/tgaz/tree/master/data/rdf). Unzip this file before uploading to Recogito.

In addition, we are maintaining a number of custom-built __gazetteer packages__ that are also compatible
with Recogito:

- A package based on the __[Pleiades Gazetteer of the Ancient World](http://pleiades.stoa.org/)__ is available [here](https://github.com/pelagios/recogito2-places-pleiades). The package is built from Pleiades' nightly data dumps, but includes a few modifications specifically for use with Recogito (such as additional polygon region geometries).

- A package built from a subset of __[GeoNames](http://www.geonames.org/)__ is available [here](https://github.com/pelagios/recogito2-places-geonames).

Check back occasionally on this page for updates or new gazetteer packages - or [contact us](mailto:commons@pelagios.org) if you want to make your own gazetteer available for use with Recogito.

