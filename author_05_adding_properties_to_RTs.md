# Adding Properties From a `prop_set` to a Resource Template

Once you have selected a property set (or sets) containing properties you want in your resource template, you need to add implementation sets to the properties you wish to use.

## Published property information which is reproduced in `prop_set` instances

Each property within a `prop_set` will contain minimal, essential information about the property (see [more on property sets](author_04_find_prop_set#more-on-property-sets) ).

```
<prop localid_prop="uwmaps_rdam_p30km_P30276_prop_d5e43">
     <prop_iri iri="[value]"/>
     <prop_label xml:lang="en">[value]</prop_label>
     <prop_domain iri="[value]"/>
     <prop_domain_includes iri="[value]"/>
     <prop_range iri="[value]"/>
     <prop_range_includes iri="[value]"/>
     <prop_related_url/>
     [...]
  </prop>
```

## Configuring property templates for your resource template using the RT ID

An implementation set is made up of configuration information for including the property in your resource template and appears within a property's `prop` element.

The first step is to create an `implementation_set` element within a property's `prop` element and mark this implementation for output to your template by entering the resource template's ID information.

If you are using properties from multiple property sets, the ID information that is added to each property will ensure that all properties used, even from different property sets, will be output for that resource template.

### Authoring a new implementation_set
As previously stated, `prop_set` instances store a minimal amount of information about externally-published properties. A property (`prop_set` > `prop` element) which has not yet been implemented for use in *any* resource template will look something like the following:
```
   <prop localid_prop="uwmaps_rdaw_p10kw_P10393_prop_d3e1766">
      <prop_iri iri="http://rdaregistry.info/Elements/w/P10393"/>
      <prop_label xml:lang="en">has aggregator agent</prop_label>
      <prop_domain iri="http://rdaregistry.info/Elements/c/C10001"/>
   </prop>
```
The first step in implementing this property in your resource template is creating a `prop` > `sinopia` element and child elements. Oxygen autocomplete may be used to generate many of the needed elements, resulting in something like this:
```
   <prop localid_prop="uwmaps_rdaw_p10kw_P10393_prop_d3e1766">
      <prop_iri iri="http://rdaregistry.info/Elements/w/P10393"/>
      <prop_label xml:lang="en">has aggregator agent</prop_label>
      <prop_domain iri="http://rdaregistry.info/Elements/c/C10001"/>
      <sinopia>
         <uwsinopia:toolkit url=""/>
         <uwsinopia:implementation_set localid_implementation_set="">
            <uwsinopia:institution></uwsinopia:institution>
            <uwsinopia:resource></uwsinopia:resource>
            <uwsinopia:format></uwsinopia:format>
            <uwsinopia:user></uwsinopia:user>
            <uwsinopia:form_order></uwsinopia:form_order>
         </uwsinopia:implementation_set>
      </sinopia>
   </prop>
```
(See [details on how to use Oxygen autocomplete](author_10_notes_more_info#using-oxygen-xml-editor).)


To use this property in your template enter each component of the RT ID in the `implementation_set` child elements:
```
   <prop localid_prop="uwmaps_rdaw_p10kw_P10393_prop_d3e1766">
      <prop_iri iri="http://rdaregistry.info/Elements/w/P10393"/>
      <prop_label xml:lang="en">has aggregator agent</prop_label>
      <prop_domain iri="http://rdaregistry.info/Elements/c/C10001"/>
      <sinopia>
         <uwsinopia:toolkit url=""/>
         <uwsinopia:implementation_set localid_implementation_set="">
            <uwsinopia:institution>WAU</uwsinopia:institution>
            <uwsinopia:resource>rdaWork</uwsinopia:resource>
            <uwsinopia:format>printMonograph</uwsinopia:format>
            <uwsinopia:user>CAMS</uwsinopia:user>
            <uwsinopia:form_order></uwsinopia:form_order>
         </uwsinopia:implementation_set>
      </sinopia>
   </prop>
```
Doing this allows `sinopia_map`'s transformation code to match on and output this property implementation for use in your resource template. Any property that contains your resource ID data will be output for your resource template.

### Using an existing implementation_set in your template
In some cases you may wish to implement a property in your template with the same configuration (cardinality, value type, etc.) used in another template. In such a case, simply add the components of your RT ID to the `implementation_set`:
```
   <prop localid_prop="uwmaps_rdaw_p10kw_P10393_prop_d3e1766">
      <prop_iri iri="http://rdaregistry.info/Elements/w/P10393"/>
      <prop_label xml:lang="en">has aggregator agent</prop_label>
      <prop_domain iri="http://rdaregistry.info/Elements/c/C10001"/>
      <sinopia>
         <uwsinopia:toolkit url=""/>
         <uwsinopia:implementation_set localid_implementation_set="">
            <uwsinopia:institution>WAU</uwsinopia:institution>
            <uwsinopia:resource>rdaWork</uwsinopia:resource>
            <uwsinopia:format>monograph</uwsinopia:format>
            <uwsinopia:format>graphic</uwsinopia:format>
            <uwsinopia:user>CAMS</uwsinopia:user>
            <uwsinopia:form_order></uwsinopia:form_order>
         </uwsinopia:implementation_set>
      </sinopia>
   </prop>
```
Note that many components of your RT ID may already be present. You do not need to enter these again to facilitate matching and output of the property to your template.

### Adding a new implementation_set to a property that already contains an implementation_set
If a property already contains an implementation set but with a different configuration than what you want, add a new implementation set _BELOW_ the first implementation set.

```
   <prop localid_prop="uwmaps_rdaw_p10kw_P10393_prop_d3e1766">
      <prop_iri iri="http://rdaregistry.info/Elements/w/P10393"/>
      <prop_label xml:lang="en">has aggregator agent</prop_label>
      <prop_domain iri="http://rdaregistry.info/Elements/c/C10001"/>
      <sinopia>
         <uwsinopia:toolkit url=""/>
         <uwsinopia:implementation_set localid_implementation_set="">
            <uwsinopia:institution>WAU</uwsinopia:institution>
            <uwsinopia:resource>rdaWork</uwsinopia:resource>
            <uwsinopia:format>monograph</uwsinopia:format>
            <uwsinopia:user>CAMS</uwsinopia:user>
            <uwsinopia:form_order></uwsinopia:form_order>
         </uwsinopia:implementation_set>
         <uwsinopia:implementation_set localid_implementation_set="">
            <uwsinopia:institution>WAU</uwsinopia:institution>
            <uwsinopia:resource>rdaWork</uwsinopia:resource>
            <uwsinopia:format>graphic</uwsinopia:format>
            <uwsinopia:user>CAMS</uwsinopia:user>
            <uwsinopia:form_order></uwsinopia:form_order>
         </uwsinopia:implementation_set>
      </sinopia>
   </prop>
```

### Generating the `localid_implementation_set`

Using Oxygen XML Editor allows you to run preset transformation scenarios to generate the `local_id_implementation_set`, and for prop_sets storing properties from the RDA Registry, the `toolkit_url`.

See [run transformation scenario](author_10_notes_more_info#ctrl--shift--t-for-windows---run-transformation-scenario) for instructions on doing this.

## _Note on prop_sets_
prop_set instances are updated following releases at the [RDA-Vocabularies repository](https://github.com/RDARegistry/RDA-Vocabularies). All sinopia and child elements are preserved following an update, but XML comments are not.

## *NEXT*
...[entering configuration information](author_06_top_level_prop_details)
