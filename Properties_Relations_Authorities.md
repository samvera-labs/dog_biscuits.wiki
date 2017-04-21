# Properties, Relations and Authorities

This is where things get a bit more speculative.

## An aside 
I see various discussions on these topics in the Hydra slack, some on the modelling side and some of the coding side.
I have certainly seen comments folks who are not in favour of has_and_belongs_to_many but this code, and the documentation on this wiki 
is an attempt to do things a the way AF/PCDM/Works/Hyrax supports, but it isn't necessarily the best way, or the most future-looking way!

There have been some recent changes to Hyrax which may change some of the code here. For example, Justin has removed indexing
 from properties and that is probably a good pattern to adopt.

## Properties and Relations

Properties are good for when the value (the object of the triple being created) is a Literal value, eg. a String, a Date or a non-RDF URI.

But what about when the value is:

1) An RDF Resource in the repository
2) An RDF Resource somewhere else

### RDF Resources in the repository

These can be achieved with has_and_belongs_to_many relations.

### RDF Resources elsewhere

These can be achived with different properties. 

## Controlling Input

The current Hyrax code tends to opt for adding 'Labels' from authorities / controlled lists into the object property. This makes sense from the perspective of 
simplicity and index-ability ... a string value is automatically in the solr document, ready for use in searches, facets and results.

**But**

It isn't very *linked data*

* It prevents us from updating the value if it changes in the source authority.
* It prevents us from dynamically following links or grabbing more information.

## One approach

Two properties and a has_and_belongs_to_many, where:

* each property must have a different name (eg. keyword and subject)
* the predicate for the has_and_belongs_to_many must have a different name to the property names [1]
* a custom indexer creates a single 'merged' field for labels

[1] this is an issue currently as in solr, has_and_belongs_to_many are indexed with the predicate name rather than the 'relation' name.
In cases where the predicate name is the same as a property name, they get mixed togther in solr which is not what we want at all. 
For example, if we want a creator property to house string values in addition to the HABM (creator_resource), using  
'dc.creator' for the predicate of creator_resource results in a mixture of creator and creator_resource in the solr 'creator_' field. 
Solutions are 
* use a different predicate (eg. marcrel.cre)  - not viable if there is no other predicate available
* rename the property-  problematic for creator as it's so widely used in Hyrax but adopting a convention here would be possible (eg. creator_literal)
* change the indexing behaviour to use the relation name

### Example - Subject

| property name  | has_and_belongs_to_many | predicate | default solr field | custom solr fields |
| --- | --- | --- | --- | --- |
| keyword | x | dc11.subject | keyword_* | subject_value_* |
| subject | x | dc.subject | subject_* | subject_value_* (related object label) |
| x | subject_resource | mods:subjectTopic | subjectTopic_ssim | subject_value_* (related object label) |

[*] tesim, ssim or whatever we want - we control the indexer