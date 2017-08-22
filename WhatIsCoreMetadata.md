# Basic Rules of Core Metadata

Core metadata is the universal description of a particular collection. This universal description is provided by a combination of field:value pairs, with the following required elements

- dc:identifier that uniquely identifies the collection in the ldr metadata storage system
- EITHER dc:isPartOf OR dc:hasPart with xsi:type dcterms:URI that defines the relationship of the collection in a hierarchy of collections

The core metadata MAY include the following fields

- dc:title which is the primary intellectual access point
- dc:creator which is a secondary intellectual access point
- dc:date which is a secondary intellectual access point
- dc:subject which is a secondary intellectual access point
- dc:relation with xsi:type=dcterms:URI

Core metadata are REQUIRED fields. These fields is what allows the ldr metadata storage to answer all of the questions sets out at the beginning of this document in a cross-collection manner.

- dc:title MUST be present
- dc:identifier MUST be present
- dc:isPartof MUST be present if the collection is a subordinate to another collection
- dc:hasPart MUST be present if the collection is a superior to another collection or  to byte streams
- dc:description is OPTIONAL
- dc:relation is OPTIONAL
- dc:relation, dc:isPartOf and dc:hasPart MUST have attribute xsi:type
- attribute xsi:type MUST have a value of dcterms:URI if the value of the element is a path resolvable by ldr metadata storage
- attribute xsi:type MUST have a value of dcterms:URL if the value of the element is a path resolvable by a remote system


