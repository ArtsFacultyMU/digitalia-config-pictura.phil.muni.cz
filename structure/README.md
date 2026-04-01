# The contents of this file specify the design of the structure of the platform

This is done using [PlantUML](https://plantuml.com/). Graphic diagrams can be generated using the library and adjusted using some parameters documented in the diagram plant uml code.

The structure of the database is conceptually based on VRA Core but adapted for implementation in Islandora using Drupal entities and extended where necessary to meet the needs of the Users of the Pictura platform.

## Overview

*metadata_structure.puml* : defines the overall structure of the database

|_ schemas : VRA XSD files

|_ xml_examples : VRA XML examples

|_ object diagrams : Plant UML examples of how the data structure is instantiated

|_ images : generated from PlantUML (added manually for now, could be automated but out of scope for now)

## Notes

other UML

- https://www.archimatetool.com/
- https://www.visual-paradigm.com/

title Islandora VRA Core Data Model

- VRA Core 4 documentation: https://www.loc.gov/standards/vracore/VRA_Core4_Element_Description.pdf
- VRA Core 4 XSD: https://www.loc.gov/standards/vracore/vra.xsd
- VRA Core 4 XSD strict: https://www.loc.gov/standards/vracore/vra-strict.xsd
- RDF OWL: https://www.w3.org/2001/sw/BestPractices/MM/vra-conversion.html
- cataloguing rules: https://static1.squarespace.com/static/64839bcb007bd907faf40da2/t/648682731ae85c00320c7d13/1686536835929/CatalogingCulturalObjectsFullv2.pdf
- CSV to XML: https://github.com/hcts-hra/csv2xml
- other table preview: http://metadatadeluxe.pbworks.com/w/page/108538396/VRA%20Essential%20XMP%20Data%20Model
- literature: https://www.oreilly.com/library/view/the-metadata-manual/9781843347293/xhtml/B9781843347293500066.htm

Global XML attributes

- dataDate - lze ziskat z data revize, kdy udaj pribyl, extent, href, pref, refid, rules, source, vocab, xml:lang (not required)

OpenRefine

- https://openrefine.org/docs/manual/reconciling
- https://reconciliation-api.github.io/testbench/0.2/#/

