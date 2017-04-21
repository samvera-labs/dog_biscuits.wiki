# Overview


DogBiscuits :dog: :cookie: provides a set of re-usable components. The code makes heavy use of inheritance and mixins.

- [Models](#Models)
  - [Authorities](#Authorities)
  - [Collections](#Collections)
  - [FileSets](#FileSets)
  - [Works](#Works)
- [Concerns](#Concerns)
- [Vocabs](#Vocabs)
- [Validators](#Validators)
- [Services](#Services)
- [Generators](#Generators)


## Models

A range of models for common object types are provided. Models are grouped into four types:

* Authorities
* Collections
* FileSet
* Authorities

### Authorities

Authorities is intended for things which help describe Works, but that are are not classed as works themselves in the context of the repository (and so are not modelled as PCDM objects). 

Authorities are loosely conceived as anything where we need to store more information than can be done a single literal property on a Work.

* All authorities inherit from Authority, which in turn inherits from ActiveFedora::Base
* All agent classes (people, organisations) inherit from Agent class, which in turn inherits from Authority.
* Authorities MUST have a rdfs:label; concepts MUST have a skos:preflabel.
* Authorities MUST be contained within a ConceptScheme if they are to be used with Questioning Authority.

Current authority models are:
* Agents (People, Organisations, Groups)
* Concepts
* Concept Schemes
* Projects

***Note***: 'Authorities' may not be the right term.

### Works

Works represent resources proper, ie. the resources we are managing in our repository and want to describe, such as a thesis, the work depicted by an image, a dataset etc.

* All works from authority, which in turn inherits from ActiveFedora::Base
* Works MUST have a title
* Works include elements from Hyrax::WorkBehavior, in particular Hydra::Works::WorkBehavior, Hyrax::Noid and Hyrax::RequiredMetadata (soon to be CoreMetadata)

Current work models are:
* Dataset
* Exam Paper
* Journal Article
* Package
* Thesis

### FileSets

There is only one FileSet class. This class does not stray far from Hyrax::FileSet and includes Hyrax::FileSetBehavior. FileSets must be a member of a Work. 

It is included here to allow for addition of extra metadata (eg. content version for journal articles) and also for specialized relationships between a Work and a FileSet.

See models/concerns/metadata_properties/dlib/main_file.rb for an example of a specialized relationship being used to indicate which FileSet contains the 'main' file (eg. the thesis, rather than any ancillary files).

### Collections

Collections are collections of Works. They cannot directly contain FileSets. This class does not stray far from Hyrax::Collection and includes Hyrax::CollectionBehavior.

* Collections MUST have a title.

## Concerns

## Vocabs

Each property defined in our models needs to come from a vocab. There are three ways to do this:

* Terms from existing ontologies that are already supported in RDF::Vocab, eg. ::RDF::Vocab::FOAF.name
* Pass the URI for the term, eg. ::RDF::URI.new('http://purl.org/spar/fabio/ExaminationPaper')
* Define our own RDF vocabularies, eg. DogBiscuits::Vocab::Uketd.qualificationLevel or DogBiscuits::Vocab::Generic.formerIdentifier - see lib/DogBiscuits/vocab

The aim is always to use existing properties/predicates wherever possible. Defining our own terms is only used when we can't find a property elsewhere. nb. I defined UKETD locally as it hasn't got an RDF
ontology, only an XML schema.

See Hydra metadata IG work on a Vocab Manager

## Validators

## Services

/app/services contains the code needed to support object-based questioning authority authorities.

## Generators