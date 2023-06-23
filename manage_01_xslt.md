# `map_storage` XSLT notes

## Creating local identifiers for properties and property implementations in `prop_set` instances
- `prop_set` instances incorporate local identifiers for properties and for property implementations (that is, a set of options selected for implementing the given property in a metadata-creation platform, such as for implementation in a Sinopia resource template)

### Local identifiers for properties - `@localid_prop`
- Attribute value templates are used to construct a local identifier for each property which is "stored" in a given `prop_set` instance
- This scheme uses the prefix `uwmaps_` and a local label for the `prop_set` instance from which the property and implementation information is being pulled (`$get_set/uwmaps:set_name` below)
- A portion of the property IRI is also used here, and this varies among properties pulled from different sources (see `translate()` and `substring-after()` arguments in attribute value templates below)
- This processing takes place in [the stylesheet for building `prop_set` instances](https://github.com/uwlib-cams/map_storage/blob/main/xsl/001_02_source_templates.xsl) from published sources including the RDA Registry ([via GitHub](https://github.com/RDARegistry)) and others

#### `@localid_prop` - RDA Registry properties
XPath:
```
concat('uwmaps_', 
    $get_set/uwmaps:set_name, 
    '_',
    translate(substring-after(@rdf:about, 'http://rdaregistry.info/Elements/'), '/', '')
)
```
*See [get_prop_sets.xml](https://github.com/uwlib-cams/map_storage/blob/main/xml/get_prop_sets.xml) for `$get_set/uwmaps:set_name`*
#### `@localid_prop` - University of Washington Libraries RDA Application Profile Extension
XPath:
```
concat('uwmaps_', 
    $get_set/uwmaps:set_name, 
    '_',
    substring-after(@rdf:about, 'https://doi.org/10.6069/uwlib.55.d.4#')
)
```
*See [get_prop_sets.xml](https://github.com/uwlib-cams/map_storage/blob/main/xml/get_prop_sets.xml) for `$get_set/uwmaps:set_name`*

### Local identifiers for property implementations - `@localid_implementation_set`
#### `@localid_implementation_set` - RDA Registry and University of Washington Libraries RDA Application Profile Extension property implementations
XPath:
```
concat(../../@localid_prop, 
    '_is_', 
    generate-id())
```

