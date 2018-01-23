Recogito v3.0 introduces breaking changes to the system architecture and data model. This guide documents the steps needed to upgrade from a Recogito v2.2 index (ElasticSearch v5.6.5) to Recogito v3.0 (ElasticSearch v5.6.5).

### Step 1. Prepare a blank index with the new schema

Simply fire up Recogito 3.0 with an empty ElasticSearch. The schema will be initialized on first start. The following index types remain identical to Recogito v2.2:
* __annotation_history__
* __contribution__
* __visit__



