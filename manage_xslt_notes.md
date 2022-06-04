# `map_storage` XSLT notes

## Creating local identifiers for properties and property implementations in `prop_set` instances
- `prop_set` instances incorporate local identifiers for properties and for property implementations. A property implementation can be defined here as a set of options selected for use of the given property in a particular metadata-creation platform such as Sinopia.
- These local identifiers may be important to ouput accurate information to human- and machine-readable metadata application profiles over time, so they should be expected to be reasonably stable.

### `@localid_prop` values
- Attribute value templates are used to construct a local identifier for each property which is "stored" in a given `prop_set` instance
- This scheme uses the prefix `uwmaps_` and a local label for the `prop_set` instance from which the property and implementation information is being pulled (`$get_set/uwmaps:set_name` below)
- A portion of the property IRI is also used here, and this varies among properties pulled from different sources (see `translate()` and `substring-after()` arguments in attribute value templates below)
- This processing takes place in [the stylesheet for building `prop_set` instances](https://github.com/uwlib-cams/map_storage/blob/main/xsl/001_02_source_templates.xsl) from published sources including the RDA Registry ([via GitHub](https://github.com/RDARegistry)) and others

#### RDA Registry properties
```
localid_prop="{concat('uwmaps_', $get_set/uwmaps:set_name,
    translate(substring-after(@rdf:about, 'http://rdaregistry.info/Elements/'), '/', '_'),
    '_prop_', generate-id())}"
```
#### Dublin Core Terms
```
localid_prop="{concat('uwmaps_', $get_set/uwmaps:set_name, '_',
    substring-after(@rdf:about, 'http://purl.org/dc/terms/'),
    '_prop_', generate-id())}"
```
#### PROV-O OWL Object Properties
```
localid_prop="{concat('uwmaps_', $get_set/uwmaps:set_name, '_',
    substring-after(@rdf:about, 'http://www.w3.org/ns/prov#'),
    '_prop_', generate-id())}"
```

### `@localid_implementation_set` values in `prop_set` instances
- Local identifiers for implementation sets build on those assigned for properties
```
localid_implementation_set="{concat(../../@localid_prop, '_is_', generate-id())}"
```
