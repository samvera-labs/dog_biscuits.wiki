# Defining a New Model

1. create a template for the model (eg. this one for [Journal Article](https://docs.google.com/document/d/1ddfN96a8lsy8mM-BLcJ-Cj7TOnnwI0gDBwCOUmmewgU/edit) ) 
2. create the model
3. add new properties (and tests)
4. add new vocabs (if needed)
5. add new authorities if needed
6. create the metadata and indexer concerns
7. Autoload any new models / concerns in dog_biscuits.rb

## The Template

* What objects are being described?
* What properties are needed?
* What predicates represent these properties?
* Is the property multi-valued or single?
* How will it be indexed in solr? 
* Is it required?
* What is the object of the property? (free-text, a value from a controlled list, another object in the repository)

## Create the model

Create a model.rb where model is the name of the model (eg. thesis.rb)
  * for a work, add it to the /works folder
  * for an authority, add it to the /authorities folder

The work model will contain:
* includes statements for concerns
* an rdf type value
* a method that returns true for the name of the model
* a custom indexer class named ModelIndexer (where model is the name of the new model, eg. ThesisIndexer


Create a concern to list all of the the metadata: /app/models/concerns/add_metadata/add_MODEL_metadata.rb and include this in the model.rb
* If the properties are already defined, include them in this file
* Add any new properties as concerns, observing the convention for has_and_belongs_to_many for related objects and indexing extra fields to solr as required.
* If the value of any of the properties should use a new file-based authority, add a yml file following the same convention as the existing ones into lib/generators/dog_biscuits/templates/authorities/
* If the value of any of the HABMs should use an object-based authority, define it in lib/dog_biscuits/services/terms.rb ... if the new authority is anything other than CurrentPerson, CurrentOrganisation, Place, Concept ... you'll need to create a new model for it.

## Tests
* Write tests.
* Create a mock object in /spec/factories/works.rb
* Test concerns in 'support'
* Add a spec test in /spec/models/works/XXXX_spec.rb
* Make sure tests pass!  
 