# updating prop_sets

## storing current local properties in memory
- `update_prop_sets.py` first retrieves the current prop_set XML files from the local `map_storage` repository
- These file names are stored as keys in a dictionary with empty arrays as values
- each property is stored in memory as an object and placed in their file's array within the dictionary

### `prop_storage.py`
- `prop_storage.py` is a Python class created to store properties in memory while `update_prop_sets.py` is running
- each Prop object stores the entire property as a string in the `prop_string` variable, as well as the property id, iri, label, domain, and the implementation_set as strings in separate variables

### `store_props.py`
This module:
- contains the function `store_props()` which will create Prop objects for each prop_set file when passed a dictionary of prop_set files
- uses Python's ElementTree libary to traverse through a prop_set file
- stores the Prop object in the prop_set file's array

## running XSLT transformation
Once the local properties have all been stored in memory, `001_01_build_update.xsl` is run using the Saxon XSLT processor
- `001_01_build_update.xsl` and `001_02_source_templates.xsl` retrieve information from descriptions of RDA canonical properties published as RDF/XML on GitHub (see RDARegistry/[RDA-Vocabularies](https://github.com/RDARegistry/RDA-Vocabularies)) and from the [University of Washington Libraries RDA Application Profile Extension](https://doi.org/10.6069/uwlib.55.d.4) and assemble `prop_set` instances using this information
- The division of instance files follows the organization of RDF/XML files describing canonical RDA/RDF properties at RDA-Vocabularies (properties with domain Agent, with domain Expression, and so on for each RDA Entity), with one additional `prop_set` instance for the UW Extension properties.
- `prop_set` instances output by the stylesheets include minimal property descriptions, reproduced from each data source; they do not include any information for implementing properties in Sinopia resource templates.
- The stylesheets do not retrieve deprecated properties or property information.
- For more information on `prop_set` structure and use, see the [sinopia_maps wiki](https://github.com/uwlib-cams/sinopia_maps/wiki).
- A second dictionary stores property information from these new `prop_set` instances 

## adding implementation sets to updated prop_sets

### `add_props.py`
- this module contains the `add_implementation_set()` function and the `add_props()` function which are used to add all of the implementation sets back into the updated prop_set XML files

### adding implementation_sets for existing properties
For each file that exists in both the original property dictionary (`file_dict`) and the updated property dictionary (`new_file_dict`), if a property had an implementation_set before the update, this implementation_set is added back into the now updated prop_set XML file.
- the `match_props()` function matches properties in the dictionaries using the prop_iri and if the original property included an implementation_set, `add_implementation_set()` is run
- `add_implementation_set()` uses Python's ElementTree library to insert the implementation set as a child element of the correct property and update the prop_set XML file

### adding implementation_sets for deprecated properties
If a property from the previous `prop_set` does not exist in the updated file, this property has been deprecated. If the deprecated property contained an implementation set, it is currently being used in a resource template, and needs to be added to the current prop_set XML file.

For each file:
- the `compare_props()` function locates all of the deprecated properties from the file and returns them as an array
- the `add_props()` function uses Python's ElementTree library and inserts the deprecated property into the XML file, marking the property as deprecated
