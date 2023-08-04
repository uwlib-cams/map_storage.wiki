# Resource Template IDs

The first step in authoring a Sinopia resource template is to add the resource template ID to your local copy of [sinopia_maps.xml](https://github.com/uwlib-cams/map_storage/blob/main/xml/sinopia_maps.xml).

Each Sinopia resource template has an ID (RT ID). Sinopia resource templates are RDF resources of `rdf:type` `<http://sinopia.io/vocabulary/ResourceTemplate>`, and these IDs are part of the IRI for each resource.
For resource templates created using this workflow, these RT IDs provide some information about the template, and are structured in Sinopia as follows:

```
UWSINOPIA:[institution]:[resource]:[format]:[user]
```

![Resource template IDs as shown in the Sinopia Linked Data Editor](images/rt_ids_in_sinopia.png)

## Resource template ID components

### `UWSINOPIA`
- Identifies templates authored using `prop_set` instances and [sinopia_maps](https://github.com/uwlib-cams/sinopia_maps) transformation tools
- Required for all templates created using this workflow

### Institution
- The institution at which the resource template will be used
- For templates created by University of Washington staff, use `WAU`
- For templates created by staff at other institutions, [request that your new value for the RT ID > institution be added to options in the schema](https://github.com/uwlib-cams/map_storage/issues/new?assignees=briesenberg07&labels=xsd&projects=&template=new-rt-id.yml&title=new+RT+ID+-+requesting+schema+updates).

### Resource
- A label in English for the type of resource which the template may be used to describe
- Examples include instances of `rdfs:Class` such as RDA Works, RDA Expressions, RDA Manifestations, and RDA Items
- These labels are not taken from source vocabularies, rather they are intended to clearly identify the class which a given template may be used to describe
- These are constructed as follows:
```
[preferred ontology/vocabulary prefix - lowercase][rdfs:label (en) for class - capitalize]
```
- For example:
  - `rdaWork`
  - `rdaExpression`
  - `rdaNomen`
- For templates to describe resources other than one of the [RDA entities](https://www.rdaregistry.info/Elements/c/), [request that your new value for the RT ID > resource component be added to options in the schema](https://github.com/uwlib-cams/map_storage/issues/new?assignees=briesenberg07&labels=xsd&projects=&template=new-rt-id.yml&title=new+RT+ID+-+requesting+schema+updates), ensuring that it is constructed as follows:
```
[preferred ontology/vocabulary prefix - lowercase][rdfs:label (en) for class - capitalize]
```

### Format
- A specific format which the template has been designed to describe
- Examples include monographs (use `monograph`), maps, or electronic theses or dissertations
- RT ID > format may also be used to identify `standalone` templates, which when used for description will result in the minting and assignment of a new Sinopia IRI, or `nested` templates, which when used for description will result in the creation of statements on a blank node inside the standalone template from which the nested template is referenced
- In some cases, this information may not be applicable (use `na`)
- When authoring a template for a format not yet covered in [sinopia_maps.xml](https://github.com/uwlib-cams/map_storage/blob/main/xml/sinopia_maps.xml), [request that your new value for the RT ID > format be added to options in the schema](https://github.com/uwlib-cams/map_storage/issues/new?assignees=briesenberg07&labels=xsd&projects=&template=new-rt-id.yml&title=new+RT+ID+-+requesting+schema+updates).

### User
- The user or user group which will use the template
- This may be a departmental or other organizational unit name
- University of Washington Libraries Cataloging and Metadata Services staff, use `CAMS`
- For templates authored by new users, [request that your new value for the RT ID > user be added to options in the schema](https://github.com/uwlib-cams/map_storage/issues/new?assignees=briesenberg07&labels=xsd&projects=&template=new-rt-id.yml&title=new+RT+ID+-+requesting+schema+updates).

## Adding the RT ID to sinopia_maps.xml

Before it can appear in a resource template, each resource-template ID (RT ID) must be recorded in the sinopia_maps > [sinopia_maps.xml](https://github.com/uwlib-cams/map_storage/blob/main/xml/sinopia_maps.xml) instance for use:

```
<sinopia_maps xmlns="https://uwlib-cams.github.io/sinopia_maps/xsd/"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="https://uwlib-cams.github.io/sinopia_maps/xsd/ https://uwlib-cams.github.io/sinopia_maps/xsd/sinopia_maps.xsd">
    <rts>
        <rt>
            <institution>WAU</institution>
            <resource>rdaWork</resource>
            <format>printMonograph</format>
            <user>CAMS</user>
            <author>UW CAMS - ries07@uw.edu</author>
        </rt>
        [...]
    </rts>
</sinopia_maps>
```

To add your RT ID to `sinopia_maps.xml`, you will need to create and fill in a new instance of the `rt` element within the `rts` element (as shown above). Oxygen autocomplete may be used to generate the needed elements, resulting in something like this:

```
<rt>
  <institution></institution>
  <resource></resource>
  <format></format>
  <user></user>
  <author></author>
</rt>

```
[For details on how to use Oxygen autocomplete see here](author_10_notes_more_info#using-oxygen-xml-editor).

Each component of a resource-template ID (RT ID) will also need to be added many times to the `prop_set` instances from which your resource template draws properties for use.

## Adding a remark on the resource template in sinopia_maps.xml

Sinopia also allows for the addition of a remark on the resource template itself. This text can be used to provide a brief guiding statement on use of the template. To add a resource-template remark, use the `<rt_remark>` element as in the example below:

```
<sinopia_maps xmlns="https://uwlib-cams.github.io/sinopia_maps/xsd/"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="https://uwlib-cams.github.io/sinopia_maps/xsd/ https://uwlib-cams.github.io/sinopia_maps/xsd/sinopia_maps.xsd">
    <rts>
        <rt>
            <institution>WAU</institution>
            <resource>rdaWork</resource>
            <format>printMonograph</format>
            <user>CAMS</user>
            <author>UW CAMS - ries07@uw.edu</author>
            <rt_remark xml:lang="en">Use this template to describe work entities for the print monograph format.</rt_remark>
        </rt>
        [...]
    </rts>
</sinopia_maps>
```

<a id="user-content-note" class="anchor" href="#note"/>

**NOTE**: *Authoring a new template will require the addition of the new RT ID to  [sinopia_maps validation schemas](https://github.com/uwlib-cams/sinopia_maps/tree/main/xsd); to request this, submit an [issue request detailing the RT ID which will be used.](https://github.com/uwlib-cams/map_storage/issues/new?assignees=briesenberg07&labels=xsd&projects=&template=new-rt-id.yml&title=new+RT+ID+-+requesting+schema+updates).*

## *NEXT*
... [find the property set or sets containing the properties you need](author_04_find_prop_set)
