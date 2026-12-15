---
title: ArchivesSpace Object Import Request
layout: default
parent: SPEC Collections
nav_order: 2
---

{: .alert }
> As of October 2026 the ASpace Import csv functionality is obsolete. The new functionality is described below

## ArchivesSpace Object Import Request

{: .note }
> This functionality does not synchronize records across ArchivesSpace and SPEC. It only helps streamline the creation of new object records in SPEC after archival processing of a collection is completed. Changes to any data points that appear in both systems must be manually updated by end users in both systems to ensure long term data integrity.

Before initiating the ASpace Import Request ensure that all top containers for a resource record have been entered, barcoded, and assigned a top container profile in ArchivesSpace. When the entry of top containers in ArchivesSpace is complete, navigate to **Collection Summary** interface for the corresponding collection record in SPEC and use the **Request ASpace Import** button in the SPEC Records section to initiate an import request.



- Most requests will be processed within 24 hours
- AMI containers will be EXCLUDED from the import, archivists should ensure all AMI containers and AMI container/item relationships are correct in SPEC
- No object records will be deactivated, archivists should deactivate any rehoused containers 
- Aside from the exceptions described above, archivists should refrain from editing the ArchivesSpace top containers and any existing SPEC object records for the collection while the request is processed
- The archivist who logged the request will be notified via email when the import is complete

SPEC object records can also always be created or edited using the standard user interfaces. This is the recommended practice for minor updates. See [SPEC Objects](https://nypl-research.github.io/spec-docs/specObjects.html) for more information.