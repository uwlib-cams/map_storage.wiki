# Entering Property Template Guidance
***The `guidance_set` and all of its child elements are optional.***

The `prop_set` structure allows for recording detailed guidance on recording values in Sinopia property templates. This guidance will be available for catalogers to view on the resource template's HTML reference page.

Guidance information may be entered in a `guidance_set` element, which contains multiple child elements to record various types of guidance information.

```
   <prop localid_prop="uwmaps_rdax_p00k_xP00029">
      <prop_iri iri="http://rdaregistry.info/Elements/x/P00029"/>
      <prop_label xml:lang="en">has category of RDA entity</prop_label>
      <prop_domain iri="http://rdaregistry.info/Elements/c/C10013"/>
      <sinopia>
         <uwsinopia:toolkit url="http://element/page/in/Toolkit"/>
         <uwsinopia:guidance_set>
            <uwsinopia:general rt_id="default">
               <uwsinopia:p>General-purpose guidance text. Some formatting options available.</uwsinopia:p>
               <uwsinopia:ul>
                  <uwsinopia:li>List item one</uwsinopia:li>
                  <uwsinopia:li>List item two, <uwsinopia:a href="http://example.com">a hyperlink</uwsinopia:a>.</uwsinopia:li>
               </uwsinopia:ul>
            </uwsinopia:general>
            <uwsinopia:entity_boundary>true</uwsinopia:entity_boundary>
            <uwsinopia:recording_method rt_id="UWSINOPIA:WAU:rdaEntity:format:user">
               <uwsinopia:recording_method_option>IRI</uwsinopia:recording_method_option>
               <uwsinopia:recording_method_option>structured description</uwsinopia:recording_method_option>
               <uwsinopia:recording_method_option>identifier</uwsinopia:recording_method_option>
               <uwsinopia:recording_method_option>unstructured description</uwsinopia:recording_method_option>
            </uwsinopia:recording_method>
            <uwsinopia:ses rt_id="default">
               <uwsinopia:p>Provide information about a string encoding scheme.</uwsinopia:p>
               <uwsinopia:p>Formatting options, as in <uwsinopia:strong>general</uwsinopia:strong>, are available.</uwsinopia:p>
            </uwsinopia:ses>
            <uwsinopia:transcription_standard rt_id="UWSINOPIA:WAU:rdaEntity:format:user">basic</uwsinopia:transcription_standard>
            <uwsinopia:options rt_id="default">
               <uwsinopia:a href="http://link/to/option/text/in/Toolkit">Option text in Toolkit</uwsinopia:a>
               <uwsinopia:a href="http://link/to/option2/text/in/Toolkit">Option two text in Toolkit</uwsinopia:a>
            </uwsinopia:options>
            <uwsinopia:mgds>
               <uwsinopia:mgd>MG: Basic Cataloging Decisions</uwsinopia:mgd>
               <uwsinopia:mgd>MG: Aggregates</uwsinopia:mgd>
               <uwsinopia:mgd>MG: Expressions</uwsinopia:mgd>
            </uwsinopia:mgds>
            <uwsinopia:examples rt_id="default">
               <uwsinopia:p>An example value which might be entered in this property template</uwsinopia:p>
               <uwsinopia:p>Another example value which might be entered</uwsinopia:p>
            </uwsinopia:examples>
         </uwsinopia:guidance_set>
         <uwsinopia:implementation_set localid_implementation_set="UWSINOPIA:WAU:rdaEntity:format:user">
            [...]
         </uwsinopia:implementation_set>
      </sinopia>
   </prop>
```

## `rt_id` attribute
The `rt_id` attribute is required for most guidance_set child elements. Use either 'default' or a specific resource template ID here in the format `UWSINOPIA:institution:resource:format`. When publishing guidance to HTML reference templates, guidance specific to each resource template will be presented for the property template in that resource template. If no RT-specific guidance is available, default guidance will be presented. If neither are available no guidance will appear in reference templates.

## `general` guidance
_Requires an rt_id value_
```
<uwsinopia:guidance_set>
    <uwsinopia:general rt_id="default">
        <uwsinopia:p>General-purpose guidance text. Some formatting options available.</uwsinopia:p>
        <uwsinopia:ul>
            <uwsinopia:li>List item one</uwsinopia:li>
            <uwsinopia:li>List item two, <uwsinopia:a href="http://example.com">a hyperlink</uwsinopia:a>.</uwsinopia:li>
        </uwsinopia:ul>
    </uwsinopia:general>
[...]
</uwsinopia:guidance_set>
```
The `general` element, and it's subelements, may be used to enter general-purpose guidance text. This guidance may be entered as paragraphs (`uwsinopia:p`), and/or as ordered or unordered lists (`uwsinopia:ul/uwsinopia:li` and/or `uwsinopia:ol/uwsinopia:li`, allowing nested lists). Paragraphs and list items may include emphasized text (`uwsinopia:strong`) and hyperlinks (`uwsinopia:a/@href`).

## `entity_boundary` guidance
```
<uwsinopia:guidance_set>
    [...]
    <uwsinopia:entity_boundary>true</uwsinopia:entity_boundary>
    [...]
</uwsinopia:guidance_set>
```
If a significant difference in the value of the property or properties available in the property template may indicate an entity boundary, record the boolean value true in the `uwsinopia:entity_boundary` element. If not, the element is not needed.  
*For additional details on entity boundaries, see RDA Toolkit [guidance on entity boundaries](https://access.rdatoolkit.org/Guidance/Index?externalId=en-US_topic_g34_ppn_ylb).*  
The `rt_id` attribute is not required here. It is not expected that an element's relation to determining an entity boundary will change between different applications of the same element.

## `recording_method` guidance
_Requires an rt_id value_
```
<uwsinopia:guidance_set>
    [...]
    <uwsinopia:recording_method rt_id="UWSINOPIA:WAU:rdaEntity:format:user">
        <uwsinopia:recording_method_option>IRI</uwsinopia:recording_method_option>
        <uwsinopia:recording_method_option>structured description</uwsinopia:recording_method_option>
        <uwsinopia:recording_method_option>identifier</uwsinopia:recording_method_option>
        <uwsinopia:recording_method_option>unstructured description</uwsinopia:recording_method_option>
    </uwsinopia:recording_method>
    [...]
</uwsinopia:guidance_set>
```
Use the `recording_method` element to enter one between one and four [RDA recording methods](https://access.rdatoolkit.org/Guidance/Index?externalId=en-US_ala-a06b3aa1-d994-31b1-b961-e4ce37c1a4d3), in order of preference from highest to lowest, which may be used to record a value for a property available in this property template.

## String encoding scheme (`ses`)
_Requires an rt_id value_
```
<uwsinopia:guidance_set>
    [...]
    <uwsinopia:ses rt_id="default">
        <uwsinopia:p>Provide information about a string encoding scheme.</uwsinopia:p>
        <uwsinopia:p>Formatting options, as in <uwsinopia:strong>general</uwsinopia:strong>, are available.</uwsinopia:p>
    </uwsinopia:ses>
    [...]
</uwsinopia:guidance_set>
```
The `ses` element may be used to provide guidance related to one or more string encoding schemes which should be used to record a value in the property template. This guidance may be presented using the same [formatting options](#general-guidance) which are available for `general` guidance.

## `transcription_standard` guidance
_Requires an rt_id value_
```
<uwsinopia:guidance_set>
    [...]
   <uwsinopia:transcription_standard rt_id="UWSINOPIA:WAU:rdaEntity:format:user">basic</uwsinopia:transcription_standard>
    [...]
</uwsinopia:guidance_set>
```
The `transcription_standard` element may be used to indicate whether `basic` or `normalized` transcription should be used. A link to Toolkit guidance for the selected transcription standard will be presented in HTML guidance.

## `options` guidance
_Requires an rt_id value_
```
<uwsinopia:guidance_set>
    [...]
   <uwsinopia:options rt_id="default">
      <uwsinopia:a href="http://link/to/option/text/in/Toolkit">Option text in Toolkit</uwsinopia:a>
      <uwsinopia:a href="http://link/to/option2/text/in/Toolkit">Option two text in Toolkit</uwsinopia:a>
   </uwsinopia:options>
   [...]
</uwsinopia:guidance_set>
```
The `options` element may be used to provide a set of links to selected options in the RDA Toolkit.

## PCC RDA metadata guidance documents
```
<uwsinopia:guidance_set>
   [...]
   <uwsinopia:mgds>
      <uwsinopia:mgd>MG: Basic Cataloging Decisions</uwsinopia:mgd>
      <uwsinopia:mgd>MG: Aggregates</uwsinopia:mgd>
      <uwsinopia:mgd>MG: Expressions</uwsinopia:mgd>
   </uwsinopia:mgds>
   [...]
</uwsinopia:guidance_set>
```
The `uwsinopia:mgds` element and child `uwsinopia:mgd` elements may be used to list [Resource Description & Access (RDA) Metadata Guidance Documentation](https://www.loc.gov/aba/rda/mgd/) which is related to entering a value in the given property template. Select from among the available values for the `mgd` element. Links to the corresponding metadata guidance documents will be output in HTML guidance.

## Example values
_Requires an rt_id value_
```
<uwsinopia:guidance_set>
   [...]
   <uwsinopia:examples rt_id="default">
      <uwsinopia:p>An example value which might be entered in this property template</uwsinopia:p>
      <uwsinopia:p>Another example value which might be entered</uwsinopia:p>
   </uwsinopia:examples>
   [...]
</uwsinopia:guidance_set>
```
The `uwsinopia:examples` element and child `uwsinopia:p` elements may be used to provide examples of well-constructed values for the property template. No formatting is supported within the `uwsinopia:p` elements.

## *NEXT*
...[final steps to publish resource templates to Sinopia](author_09_final_steps)
