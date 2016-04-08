The first pre-release covers technical basics only. I.e. it is mostly concerned with framework
issues (architecture and project structure, sitemap, URI design, etc.) which are not explicitly
listed below.

## Account Administration & Document Management

* Account creation __DONE__
* Editing account settings: full name & password change
* Public profile page
* Index of personal documents __IN PROGRESS__
* Document upload wizard graphical design __DONE__
* Upload of documents: plain-text and images __DONE__
* Ingest processing pipeline: Named Entity Recognition, image tiling __DONE__
* Versioning model for annotations

## Text Annotation

* Text annotation view graphical design __DONE__
* Selecting text segments, including intersecting and overlapping segments __DONE__
* Restoring selections from stored annotations __DONE__
* Text annotation popup: creating commentary annotations
* Text annotation popup: creating place, person and freetext tags
* Freetext tagging: provide list of previously used tags for quick-select
* Quick annotation modes - place and person __IN PROGRESS__
* Toggling annotation color scheme from "by type" to "by verification status"

## Image Annotation

* Image annotation view graphical design __IN PROGRESS__
* Basic viewer integration __DONE__

## Map View

* Basic gazetteer index integration __IN PROGRESS__
* Basic gazetteer search functionality (for testing - outside Recogito UI) __IN PROGRESS__

## Document Stats

Beyond scope for pre-release 1.

## Document Data Download

Beyond scope for pre-release 1.

## Sharing & Collaboration

* Basic sharing policy framework __IN PROGRESS__
* Forming Teams on Recogito, along similar model as GitHub organizations (referred to in the
  project plan as _Multitenancy_).
