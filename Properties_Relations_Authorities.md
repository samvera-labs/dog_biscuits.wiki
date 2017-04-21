# Properties, Relations and Authorities


## Controlling Input

1. External (Geonames, LC etc.) - where someone else maintains the authority and provides an API
2. Local File-Based - where the list of terms is short and relatively static
3. Local Table-Based – where the list of terms is longer than sensibly supported by YAML file (eg. languages); and/or where new terms need to be added dynamically
4. Local Object-based – where we want to store the referenced resource as a repository object


## Example - Creator

| property name in hydra app | predicate | has_and_belongs_to_many | default solr field | custom solr fields |
| --- | --- | --- | --- | --- |
| creator* | dc11.creator | false | creator_string_tesim; creator_string_si | creator_value_tesim; creator_value_sim ||
| creator_resource | marc_relator.cre | true | creator_ssim (object id)| creator_value_tesim (related object preflabel); creator_value_ssim (ditto); creator_value_sim (ditto); creator_value_alt_tesim (related object altlabel); values_tesim (object id) |

In solr, the default behaviour for has_and_belongs_to_many is to ignore the 'property' name (creator_resource) and use the predicate name (cre). If we want a creator property to house string values in addition to the HABM, then if we'd  'dc.creator' for the predicate, we would end up with a mixture of creator and creator_resource in the solr field for creator. The predicate name must be different to the property name (not the property predicate, this doesn't matter) ... hence using MARC Relator cre for creator instead of dc.creator. The same applies to publisher.

