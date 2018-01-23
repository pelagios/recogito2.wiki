Recogito v3.0 introduces breaking changes to the system architecture and data model. This guide documents the steps needed to upgrade from a Recogito v2.2 index (ElasticSearch v5.6.5) to Recogito v3.0 (ElasticSearch v5.6.5).

### Step 1. Prepare a blank index with the new schema

Simply fire up Recogito 3.0 with an empty ElasticSearch. The schema will be initialized on first start. The following index types remain identical to Recogito v2.2:
* __annotation_history__
* __contribution__
* __visit__

The new schema introduces three major breaking changes:
* in the __annotation__ type, __bodies__ used to have a __uri__ field, storing the URI of the place as a 
  string. In v3.0, the __uri__ field is replaced with a __reference__ field. This field stores a nested 
  object, with a __uri__ field and, optionally, a __union_id__ field, containing the union UUID of the entity,
  if it is indexed in Recogito.
* the __geotag__ type has been dropped.
* the __place__ type is superseded by a generic __entity__ type.



