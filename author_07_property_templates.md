# Entering Input Information for Property Templates

The last thing a property needs to be used in a resource template is the input type the property requires. This is the expected value of the property. The input type element will be added within the `uwsinopia:implementation_set` element.


An example of a property set that uses a lookup input type:
```
<prop localid_prop="uwmaps_rdaa_p50ka_P50094_prop_d7e212035">
   <prop_iri iri="http://rdaregistry.info/Elements/a/P50094"/>
   <prop_label xml:lang="en">has identifier for person</prop_label>
   <prop_domain iri="http://rdaregistry.info/Elements/c/C10004"/>
   <sinopia>
      <uwsinopia:toolkit url="https://access.rdatoolkit.org/en-US_ala-33c2bb24-d486-3811-834a-088dc455c41f"/>
      <uwsinopia:implementation_set localid_implementation_set="uwmaps_rdaa_p50ka_P50094_prop_d7e212035_is_d1e9889">
         <uwsinopia:institution>WAU</uwsinopia:institution>
         <uwsinopia:resource>rdaAgent</uwsinopia:resource>
         <uwsinopia:format>nested</uwsinopia:format>
         <uwsinopia:user>CAMS</uwsinopia:user>
         <uwsinopia:form_order>0.020</uwsinopia:form_order>
         <uwsinopia:repeatable>true</uwsinopia:repeatable>
         <uwsinopia:lookup_pt>
            <uwsinopia:authorities>
               <uwsinopia:authority_urn>LOC person [names (rwo)] (QA)</uwsinopia:authority_urn>
               <uwsinopia:authority_urn>Wikidata (QA)</uwsinopia:authority_urn>
               <uwsinopia:authority_urn>GETTY_ULAN person (QA)</uwsinopia:authority_urn>
               <uwsinopia:authority_urn>GETTY_AAT Agents__People (QA)</uwsinopia:authority_urn>
            </uwsinopia:authorities>
         </uwsinopia:lookup_pt>
      </uwsinopia:implementation_set>
   </sinopia>
</prop>
```

## Types of property template inputs
⚠️ _Selecting an input type for your RT property is required_

- [Literal property templates](#literal_pt)
- [URI property templates](#uri_pt)
- [Lookup property templates](#lookup_pt)
- [Nested-resource property templates](#nested_resource_pt)

## `literal_pt`

```
<uwsinopia:literal_pt>
    <uwsinopia:date_default>[value]</uwsinopia:date_default>
    <uwsinopia:userId_default>[value]</uwsinopia:userId_default>
    <uwsinopia:default_literal xml:lang="[value]">[value]</uwsinopia:default_literal>
    <uwsinopia:validation_datatype>
        <uwsinopia:validation_datatype>[value]</uwsinopia:validation_datatype>
    </uwsinopia:validation_datatype>
    <uwsinopia:validation_regex>[value]</uwsinopia:validation_regex>
</uwsinopia:literal_pt>
```
**NOTE:** This XML snippet includes all possible child elements of `literal_pt`, *property template (PT) configurations will not include all elements shown here*

### Enter `date_default` if applicable
*The `date_default` element is optional; cannot be used with `userId_default` <br/>Only include this element if the value is TRUE.*

Entering a value of 'true' here will set the default value for this property to the current date at time of cataloging in Sinopia.

```
<uwsinopia:date_default>true</uwsinopia:date_default>
```

### Enter `userId_default` if applicable
*The `userId_default` element is optional; cannot be used with `date_default` <br/>Only include this element if the value is TRUE.*

Entering a value of 'true' here will set the default value for this property template to the current cataloger's Sinopia user ID at time of cataloging in Sinopia.

```
<uwsinopia:userId_default>[value]</uwsinopia:userId_default>
```

### Enter `default_literal` if applicable
*The `default_literal` element is optional <br/>Only include this element if the value is TRUE.*

- Enter desired default value for this property as a string
- Enter a language tag taken from the IANA subtag registry; for English use `en`, for other language tags see [notes](author_10_notes_and_more_info#language-tags)

```
<uwsinopia:default_literal xml:lang="en">Latin</uwsinopia:default_literal>
```

### Enter `validation_datatype` information if applicable
*The `validation_datatype` element and child elements are optional; cannot be used with `validation_regex`*

Enter a datatype that the property value must conform to.

```
<uwsinopia:validation_datatype>
    <uwsinopia:validation_datatype>[value]</uwsinopia:validation_datatype>
</uwsinopia:validation_datatype>
```

### Enter `validation_regex` information if applicable
*The `validation_regex` element and child elements are optional; cannot be used with `validation_datatype`*

Enter a regular expression that the property value must conform to.

```
<uwsinopia:validation_regex>[value]</uwsinopia:validation_regex>
```

## `uri_pt`
*Note that at time of writing, a URI property template will not allow input  of a literal value.* (This is in contrast to a lookup property template, which will allow it.)

```
<uwsinopia:uri_pt>
        <uwsinopia:default_uri iri="[value]"/>
        <uwsinopia:default_uri_label xml:lang="[value]">[value]</uwsinopia:default_uri_label>
</uwsinopia:uri_pt>
```
**NOTE:** This XML snippet includes all possible child elements of `uri_pt`, *property template (PT) configurations may not include all elements shown here*

### Enter default IRI information if applicable
*The `default_uri` and `default_uri_label` elements are optional*

#### `default_uri`

Enter the default IRI as a value of attribute `@iri`.

```
<uwsinopia:default_uri iri="http://id.loc.gov/vocabulary/mscript/a"/>
```

#### `default_uri_label`

- Enter the appropriate label for the default IRI
- Enter a language tag taken from the IANA subtag registry; for English use `en`, for other language tags see [notes](author_10_notes_and_more_info#language-tags)

```
<uwsinopia:default_uri_label xml:lang="en">Latin</uwsinopia:default_uri_label>
```

## `lookup_pt`

```
<uwsinopia:lookup_pt>
    <uwsinopia:authorities>
        <uwsinopia:authority_urn>[value]</uwsinopia:authority_urn>
    </uwsinopia:authorities>
    <uwsinopia:lookup_default_iri iri="[value]"/>
    <uwsinopia:lookup_default_iri_label xml:lang="[value]">[value]</uwsinopia:lookup_default_iri_label>
</uwsinopia:lookup_pt>
```
**NOTE:** This XML snippet includes all possible child elements of `lookup_pt`, *property template (PT) configurations may not include all elements shown here*

### Enter `authorities` information
⚠️ _Required for lookup property templates_

Requires at least one instance of the `authority_urn` element.

Value of `authority_urn` will be a URN referring to an authority made available through Sinopia's Questioning Authority (QA) service. [Click here for a list of all currently available authorities.](https://github.com/LD4P/sinopia_editor/blob/main/static/authorityConfig.json)

```
<uwsinopia:authorities>
    <uwsinopia:authority_urn>LOC all names (QA)</uwsinopia:rt_id>
    <uwsinopia:authority_urn>LOC all subjects (QA)</uwsinopia:rt_id>
</uwsinopia:authorities>
```

### Enter default IRI information if applicable
*The `lookup_default_iri` and `lookup_default_iri_label` elements are optional*

#### `lookup_default_iri`

Enter the default IRI as a value of attribute `@iri`.

```
<uwsinopia:lookup_default_iri iri="http://id.loc.gov/vocabulary/mscript/a"/>
```

#### `lookup_default_iri_label`

- Enter the appropriate label for the default IRI
- Enter a language tag taken from the IANA subtag registry; for English use `en`, for other language tags see [notes](author_10_notes_and_more_info#language-tags)

```
<uwsinopia:lookup_default_iri_label xml:lang="en">Latin</uwsinopia:lookup_default_iri_label>
```

## `nested_resource_pt`

⛔ _Nested resources are not currently being used in our resource templates. Sinopia uses blank nodes to create nested resources and it is our understanding that well-formed RDA does not support the use of blank nodes._

```
<uwsinopia:nested_resource_pt>
    <uwsinopia:rt_id>[value]</uwsinopia:rt_id>
</uwsinopia:nested_resource_pt>
```

### Enter nested resource information

⚠️ _Requires at least one instance of the `rt_id` element._

Value of `rt_id` will be the ID for another Sinopia resource template.

⚠️ Note: properties included in a nested resource template cannot be required.
```
<uwsinopia:nested_resource_pt>
    <uwsinopia:rt_id>UWSINOPIA:WAU:rdaAgent:na:CAMS</uwsinopia:rt_id>
</uwsinopia:nested_resource_pt>
```

⚠️ Note: when loading resource templates into Sinopia, a referenced RT must be loaded _before_ the RT that references it. For example, if RT A contains a nested resource property template that references RT B, RT B must be loaded before R A.

## *NEXT*
...[final steps to publish resource templates to Sinopia](author_09_final_steps)
