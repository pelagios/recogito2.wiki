In order to use geo-annotation functionality, you need to import one or more gazetteers via the __Authority Management__ page, located at [/admin/authorities](http://localhost:9000/admin/authorities). Log in as a user with administrator privileges to access this page (e.g. the initial 'recogito' user).

__Note:__ importing a gazetteer can take a while, and the Authority Management page doesn't currently show import progress. For the time being, you can track progress by manually refreshing the page.

## Where to find gazetteer data files

Recogito supports upload of data files primarily in two formats: 

1. [Pelagios Gazetteer Interconnection Format](https://github.com/pelagios/pelagios-cookbook/wiki/Pelagios-Gazetteer-Interconnection-Format).
2. [Linked Places Format]https://github.com/LinkedPasts/linked-places) (__note:__ when uploading a Linked
   Places file, the file currently needs to contain the string "lpf" in its name, in order for Recogito to
   pick the proper import crosswalk.)

At the moment, the following gazetteers are available in one of the two formats:

- __[Digital Atlas of the Roman Empire](http://dare.ht.lu.se/)__. An up-to-date Pelagios data file is maintained at [http://dare.ht.lu.se/export_pelagios3.ttl.gz](http://dare.ht.lu.se/export_pelagios3.ttl.gz) (For convenience, you can also find a snapshot of this file from February 2018 in the `/gazetteers` folder of this repository.) 

- __[Vici.org](https://vici.org/)__. An up-to-date Pelagios data file is maintained at [http://vici.org/vici/all/rdf](http://vici.org/vici/all/rdf).

- __[China Historical GIS](http://maps.cga.harvard.edu/chgis/)__. A zipped Pelagios data file is available at [http://github.com/vajlex/tgaz/tree/master/data/rdf](http://github.com/vajlex/tgaz/tree/master/data/rdf). Unzip this file before uploading to Recogito.

In addition, we are maintaining a number of custom-built __gazetteer packages__ that are also compatible
with Recogito:

- A package based on the __[Pleiades Gazetteer of the Ancient World](http://pleiades.stoa.org/)__ is available [here](https://github.com/pelagios/recogito2-places-pleiades). The package is built from Pleiades' nightly data dumps, but includes a few modifications specifically for use with Recogito (such as additional polygon region geometries).

- A package built from a subset of __[GeoNames](http://www.geonames.org/)__ is available [here](https://github.com/pelagios/recogito2-places-geonames).

Check back occasionally on this page for updates or new gazetteer packages - or [contact us](mailto:commons@pelagios.org) if you want to make your own gazetteer available for use with Recogito.

