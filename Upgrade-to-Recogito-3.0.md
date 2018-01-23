Recogito v3.0 introduces breaking changes to the system architecture and data model. This guide documents the changes, and the steps needed to upgrade the index (ElasticSearch 5.6.5) from Recogito v2.2 to v3.0.

## Data model changes

The following index types remain identical to Recogito v2.2:
* __annotation_history__
* __contribution__
* __visit__

The new schema introduces three major breaking changes:
* in the __annotation__ type, __bodies__ used to have a __uri__ field, storing the URI of the place as a 
  string. In v3.0, the __uri__ field is replaced with a __reference__ field. This field stores a nested 
  object, with a __uri__ field and, optionally, a __union_id__ field, containing the union UUID of the entity,
  if it is indexed in Recogito.
* the __geotag__ type has been dropped.
* the __place__ type is superseded by a generic __entity__ type. Compared to v2.2, __entity__ introduces 
  the following changes:
  - for clarity, __id__ is replaced by __union_id__
  - an additional __entity_type__ field (__PLACE__, __PERSON__, etc.)
  - a __title__ field at the top level
  - a stored __bbox__ geo_shape field
  - for conflated records, __source_gazetteer__ is replaced by __source_authority__ (expects a URI identifier)
  - for consistency, __last_sync_at__ is replaced by __last_synced_at
  - an added __country_code__ field for records
  - __place_types__ is replaced by __subjects__
  - an added __priority__ field (type long) to hold numeric weight/importance/etc. score, e.g. a place
    population count
  - __close_matches__ and __exact_matches__ is replaced by a generic __links__ field, which contains a list
    of objects of the form `{ "uri": "http://www.example.com/entity/1", "link_type": "closeMatch" }`

## Migrating Indices

Because of the removal of __geo_tag__, migrating annotations between index versions requires more than just a simple conversion. For every annotation body, we need to query the index with the __bodies.uri__ field, in order to obtain the referenced entity's __union_id__. Recogito 3.0 includes a utility to perform this migration. The other index types need to migrated manually:

1. __annotation_history__, __contribution__ and __visit__ must be reindexed using ElasticSearch standard
  [reindex API](https://www.elastic.co/guide/en/elasticsearch/reference/5.6/docs-reindex.html)

2. the __entity__ index must be rebuilt from scratch, by importing gazetters via the Recogito admin UI

3. contents of the __annotation__ index must to be migrated last, using the migration utility. (TODO...)




