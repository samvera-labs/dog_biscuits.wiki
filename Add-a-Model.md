# How to Add a Model

1. [create a template for the model](#The_Template)
2. [write tests](#Tests_(1))
3. [create the model](#Create_the_Model)
    1. add new properties (and tests)
    2. add new authorities if needed
    3. create the metadata and indexer concerns
    4. Autoload any new models / concerns in dog_biscuits.rb
4. [pass tests](#Tests_(2))

## The Template

Before writing any code, it's sensible to establish the requirements for the new model.

I've created some templates in Google Docs to help with this:

* [Common Data Model](https://docs.google.com/document/d/1AZjF3tlLr-cRgzMYseTVqTPDNb77ZHUFQNuqHd9YYdU/edit?usp=drive_web)
 - draft specification for the common metadata available to all works
* [Journal Article](https://docs.google.com/document/d/1ddfN96a8lsy8mM-BLcJ-Cj7TOnnwI0gDBwCOUmmewgU/edit)
- draft specification for Journal Articles
* [Thesis/Dissertation](https://docs.google.com/document/d/15x6g9cm16IP0gcXDyxNjFb8egbeBeHLJ3yb2rob6Bm4/edit)
- draft specification for Theses

These templates attend to address these questions:

* What objects are being described?
* What properties are needed?
* What predicates represent these properties?
* Is the property multi-valued or single?
* How will it be indexed in solr? 
* Is it required?
* What is the object of the property? (free-text, a value from a controlled list, another object in the repository)

## Tests (1)
* Write tests!!!
* Create a mock object in /spec/factories/works.rb
* Test concerns in 'support'
* Add a spec test in /spec/models/works/XXXX_spec.rb

## Create the Model

Create a model.rb where model is the name of the model (eg. thesis.rb)
  * for a work, add it to the lib/dog_biscuits/models/works folder
  * for an authority, add it to the lib/dog_biscuits/models/authorities folder
  * for an agent, add it to the lib/dog_biscuits/models/authorities/agents folder

The work model should contain:
* includes statements for concerns
* an rdf type value
* a method that returns true for the name of the model
* a custom indexer class named ModelIndexer (where model is the name of the new model, eg. ThesisIndexer

In addition, the model may contain
* extra methods and callbacks

Create a concern to list all of the the metadata: lib/dog_biscuits/models/concerns/metadata_groups/add_MODEL_metadata.rb and include this in the model.rb
* If the properties are already defined, include them in this file
* Add any new properties, observing the conventions
    * add individual concerns if the new properties are useful beyond the current model
    * add to the model itself if they are specific to the current model 
    (or, if there are a lot of properties create lib/dog_biscuits/models/concerns/metadata_groups/add_MODEL_properties.rb )
    * name has_and_belongs_to_many relations as PROPERTY_resource
* If the value of any of the properties should use a new file-based authority, add a yml into lib/generators/dog_biscuits/templates/config/authorities/ - [how to](Add-an-Authority.md)
* If the value of any of the HABMs should use an object-based authority, define it in lib/dog_biscuits/services/terms.rb - [how to](Add-an-Authority.md)
* Add indexes_model.rb into lib/dog_biscuits/models/concerns/indexers and specify any indexing rules
* Finally, autoload all new code in the correct place in lib/dog_biscuits.rb - if you don't do this, everything is broken
 
## Tests (2)
* Make sure tests pass!  