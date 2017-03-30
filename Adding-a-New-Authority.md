# Adding a New Authority

## Choosing which kind of authority

1. External (Geonames, LC etc.) - where someone else maintains the authority and provides an API
2. Local File-Based - where the list of terms is short and relatively static
3. Local Table-Based – where the list of terms is longer than sensibly supported by YAML file (eg. languages); and/or where new terms need to be added dynamically
4. Local Object-based – where we want to store the referenced resource as a repository object

## Local Object-Based Authorities
 If you're new model needs a new authority list, eg. Journal Article needs a list of Journals here is what to
 do:
 
 If the terms in the list are one of the existing authority types, you don't need to do any new models:
 * Agents
 * Person (historical person)
 * CurrentPerson
 * Group (historic organisation or group)
 * CurrentOrganisation
 * Place
 * Concept ("an idea or notion; a unit of thought" SKOS ... something abstract, like a subject heading)
 
If you need a new model (eg. Journal), extend one of the existing ones (agent, concept) and add it
 into the 'has_many' list in ConceptScheme (eg. journals)
 
Add a block like the following to /lib/dog_biscuits/services/terms.rb following the exact convention ModelTerms for the name of the class (eg. JournalTerms) and 'models' plural for the value returned by terms_list (eg. 'journals')
 
 ```
 	class SubjectTerms < TermsService
 		def terms_list
 			'subjects'
 		end
 	end
 
 ```
 
 #### What does this mean?
 
 It means that in order to generate a list of journals, we need a ConceptScheme object with a preflabel of 'journals'. All Journal concepts should be added to this ConceptScheme with
 
 ```
 concept_scheme_object.journals << journal_object
 ```
 * In the application using dog_biscuits, re-run the auths generator with the -f flag to force overwriting
 
 ```
 rails generate dog_biscuits:auths -f
 ```
 
 The new authority list can be used to generate a pick list or autosuggest in a view in the calling application.
 
 Both File-based and Object-based authorities use the questioning authority gem. The same gem allows us to query external services like library of congress and FAST:
 
 Have a look at lib/dog_biscuits/services/terms_service.rb to see the methods you can use to query the local terms lists, eg. get value from id, get id from value, search

 And have a look at the qa documentation to see how you can use them more generally:
 https://github.com/projecthydra-labs/questioning_authority

#### What's the difference between a file-based and an object-based authority?
A File-based authority is natively supported by questioning authority and is as simply as adding a .yml file into the config/authorities directory. We use File-based authority for simple lists of terms that are unlikely to grow and do not need support for variant names.

```
# /config/authorities/qualification_levels.yml
terms:
 - id: Masters (Postgraduate)
 term: Masters (Postgraduate)
 active: true
 - id: Bachelors (Undergraduate)
 term: Bachelors (Undergraduate)
 active: true
 - id: Doctoral (Postgraduate)
 term: Doctoral (Postgraduate)
 active: true
```

An object-based authority uses custom-code in dog_biscuits. The 'terms' for the authority are represented by Fedora objects that form our 'Authorities'. These may be persons, places, organisations or concepts.
Object-based authorities give us the flexibility to easily extend the list and to have variant names, eg. Peri Strachhino also goes by the name of Rock Hard Climbing Lass - both these names can be stored in the Person object and both can be indexed in solr to return results. See the section on Indexers above.

