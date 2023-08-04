# Selecting a `prop_set` Instance or Instances

In order to author a resource template, you'll need to identify a property set or sets (`prop_set` XML instances) containing the properties you wish to use in your resource template. To create a resource template, you'll find each property you want to use to describe the [given class of resource](author_03_rt_ids#resource) in a prop_set instance.
This property set or sets will be the file(s) that you edit as you select properties you would like to appear in your resource template.

For more on the design of property sets, see [below](#more-on-property-sets). To request that properties from additional vocabularies or ontologies be made available for output to Sinopia resource templates, submit an issue request [here](https://github.com/uwlib-cams/map_storage/issues/new?assignees=briesenberg07&labels=add+prop+set&template=add-prop-set.md&title=Requesting+additional+prop_set%28s%29).

## Overview of prop_set instances
> ℹ️ See this [overview of canonical RDA/RDF properties](https://uwlib-cams.github.io/map_storage/html/RDA_hierarchy.html)

- [prop_set_rdaa_p50k.xml](https://github.com/uwlib-cams/map_storage/blob/main/prop_set_rdaa_p50k.xml)
  - For use describing RDA agents
  - Properties with `rdfs:domain <http://rdaregistry.info/Elements/c/C10002>`
  - Source is the [RDA Registry](https://www.rdaregistry.info/)
- [prop_set_rdae_p20k.xml](https://github.com/uwlib-cams/map_storage/blob/main/prop_set_rdae_p20k.xml)
  - For use describing RDA expressions
  - Properties with `rdfs:domain <http://rdaregistry.info/Elements/c/C10006>`
  - Source is the [RDA Registry](https://www.rdaregistry.info/)
- [prop_set_rdai_p40k.xml](https://github.com/uwlib-cams/map_storage/blob/main/prop_set_rdai_p40k.xml)
  - For use describing RDA items
  - Properties with `rdfs:domain <http://rdaregistry.info/Elements/c/C10003>`
  - Source is the [RDA Registry](https://www.rdaregistry.info/)
- [prop_set_rdam_p30k.xml](https://github.com/uwlib-cams/map_storage/blob/main/prop_set_rdam_p30k.xml)
  - For use describing RDA manifestations
  - Properties with `rdfs:domain <http://rdaregistry.info/Elements/c/C10007>`
  - Source is the [RDA Registry](https://www.rdaregistry.info/)
- [prop_set_rdan_p80k.xml](https://github.com/uwlib-cams/map_storage/blob/main/prop_set_rdan_p80k.xml)
  - For use describing RDA nomens
  - Properties with `rdfs:domain <http://rdaregistry.info/Elements/c/C10012>`
  - Source is the [RDA Registry](https://www.rdaregistry.info/)
- [prop_set_rdap_p70k.xml](https://github.com/uwlib-cams/map_storage/blob/main/prop_set_rdap_p70k.xml)
  - For use describing RDA places
  - Properties with `rdfs:domain <http://rdaregistry.info/Elements/c/C10009>`
  - Source is the [RDA Registry](https://www.rdaregistry.info/)
- [prop_set_rdat_p70k.xml](https://github.com/uwlib-cams/map_storage/blob/main/prop_set_rdat_p70k.xml)
  - For use describing RDA timespans
  - Properties with `rdfs:domain <http://rdaregistry.info/Elements/c/C10010>`
  - Source is the [RDA Registry](https://www.rdaregistry.info/)
- [prop_set_rdaw_p10k.xml](https://github.com/uwlib-cams/map_storage/blob/main/prop_set_rdaw_p10k.xml)
  - For use describing RDA works
  - Properties with `rdfs:domain <http://rdaregistry.info/Elements/c/C10001>`
  - Source is the [RDA Registry](https://www.rdaregistry.info/)
- [prop_set_rdax_p00k.xml](https://github.com/uwlib-cams/map_storage/blob/main/prop_set_rdax_p00k.xml)
  - For use describing RDA entities
  - Properties with `rdfs:domain <http://rdaregistry.info/Elements/c/C10013>`
  - Source is the [RDA Registry](https://www.rdaregistry.info/)
- [prop_set_uwRdaExtension.xml](https://github.com/uwlib-cams/map_storage/blob/main/prop_set_uwRdaExtension.xml)
  - Properties with various `rdfs:domain` values, for describing various of the RDA entities
  - Source is the [University of Washington Libraries RDA Application Profile Extension](https://doi.org/10.6069/uwlib.55.d.4)

## More on property sets
The `prop_set` (property set) instances provide a place to store implementation information for properties from a variety of source vocabularies. At present properties are available from the following sources:
- The [RDA Registry](https://www.rdaregistry.info/)
- The [University of Washington Libraries RDA Application Profile Extension](https://doi.org/10.6069/uwlib.55.d.4)

Property sets store minimal, essential information about each property which is available for use, such as the IRI and label, in `prop` elements within `prop_set` instances. A local identifier is also assigned to each. The grouping of RDF properties into `prop_set` instances is somewhat arbitrary, and has to do with the way in which properties are read from published sources online using XSLT stylesheets (see uwlib-cams / map_storage / xsl / [001_01_build_update.xsl](https://github.com/uwlib-cams/map_storage/blob/main/xsl/001_01_build_update.xsl) and [001_02_source_templates.xsl](https://github.com/uwlib-cams/map_storage/blob/main/xsl/001_02_source_templates.xsl) for details).

Property sets are not ontologies or vocabularies, and do not reproduce the structure or semantics of the source ontologies or vocabularies from which properties are taken. Rather, they are a place to store essential information about published RDF properties, alongside user configurations needed to implement them in Sinopia resource templates. Such information includes whether the property should be required or not, what kind of value should be input (literal, IRI, etc.), and so forth.

Because property sets do not reproduce the semantics of source ontologies (although they do contain helpful information such as domain and range where available), it is important to note that responsibility for correctly implementing these properties in resource templates falls on template authors.

## *NEXT*
...[adding properties to resource templates](author_05_adding_properties_to_RTs)
