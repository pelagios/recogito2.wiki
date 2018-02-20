In order to use geo-annotation functionality, you need to import one or more __gazetteers__.

## Where to find gazetteers

Recogito supports upload of data files conforming to the [Pelagios Gazetteer Interconnection Format](https://github.com/pelagios/pelagios-cookbook/wiki/Pelagios-Gazetteer-Interconnection-Format). At the moment, the following gazetteers are available in this format :

- __[Digital Atlas of the Roman Empire](http://dare.ht.lu.se/)__. An up-to-date data file is maintained at [http://dare.ht.lu.se/export_pelagios3.ttl.gz](http://dare.ht.lu.se/export_pelagios3.ttl.gz) (For convenience, you can also find a snapshot of this file from February 2018 in the `/gazetteers` folder of this repository.) 

- __[Vici.org](https://vici.org/)__. An up-to-date data file is maintained at [http://vici.org/vici/all/rdf](http://vici.org/vici/all/rdf).

- __[China Historical GIS](http://maps.cga.harvard.edu/chgis/)__. A zipped file is available at [http://github.com/vajlex/tgaz/tree/master/data/rdf](http://github.com/vajlex/tgaz/tree/master/data/rdf). Unzip this file before uploading to Recogito.

--- Work in progress ---

In addition, Recogito has specific 

* You can import this gazetteer to Recogito on the Gazetteer Administration page at
  [http://localhost:9000/admin/gazetteers](http://localhost:9000/admin/gazetteers). Note that you
  need to be logged in with a user that has administrator privileges (e.g. the default 'recogito').
* __WARNING__ the admin pages are work in progress. Don't expect any fancy functionality or styling
  there yet! Importing gazetteers can take a while, and there is no progress display yet. Bear with
  us. You can track progress through Recogito's JSON Place API at [http://localhost:9000/api/place/search?q=*&pretty=true](http://localhost:9000/api/place/search?q=*&pretty=true)
* It's not possible to upload controlled vocabularies for persons, periods or events yet.

