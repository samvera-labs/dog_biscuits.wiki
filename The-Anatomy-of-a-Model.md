## The Anatomy of a Model

A model is a set of instructions and rules for constructing an object of a particular type. For example, exam paper, shown below:

```
    module DogBiscuits
  # exam paper
  class ExamPaper < Work

    include DogBiscuits::AddExamPaperMetadata

    type << ::RDF::URI.new('http://purl.org/spar/fabio/ExaminationPaper')

    before_save :add_qualification_name_values

    def exam_paper?
      true
    end

    # Index additional fields into solr
    class ExamPaperIndexer < Hyrax::WorkIndexer # Hydra::PCDM::PCDMIndexer
      include DogBiscuits::IndexesExamPaper
    end

    def self.indexer
      ExamPaperIndexer
    end

  end
end
```

* ExamPaper inherits from Work (Work inherits from ActiveFedora::Base).
* Work includes DogBiscuits::AddWorkBehaviour - this is a concern that bundles together desired behaviours and includes them into all Work objects - most of these behaviours come from Hyrax and HydraWorks (eg. create a Noid as the identifier).
* ExamPaper has a method that is the same as the name of the Model (exam_paper?). The 'exam_paper?' method allows us to test if the given object is an ExamPaper - it returns true.
* ExamPaper includes DogBiscuits::AddExamPaperMetadata - this concern bundles all of the metadata fields and related objects that we can use when creating an exam paper, eg. title, date of award, qualification name, subject
* ExamPaper has a custom solr indexer

All objects have an rdf:type, for ExamPaper, the type is: http://purl.org/spar/fabio/ExaminationPaper. Objects can have multiple types.

### Concerns

Concerns are chunks of re-usable code. They reduce duplication by making properties (and other code) available across multiple models using mixins. They are included in the Model that needs them. They can include other concerns (see the ones in /app/models/concerns/add_metadata). The one below adds a single dublin core field.

```
module DogBiscuits
 # DC.abstract
 module Abstract
    extend ActiveSupport::Concern
   included do
     property :abstract, predicate: ::RDF::Vocab::DC.abstract,
         multiple: false do |index|
         index.as :stored_searchable, :sortable
     end
   end
 end
end
```

### Has and Belongs To Many
Wherever the object of a predicate will be another repository object, use has_and_belongs_to_many. This is a bit misleading as really it's just has_many, but it is only possible to define a 'predicate' and restrict the object to being of a certain 'class' if we use has_and_belongs_to_many.

In the following example we can add a creator object

```
my_creator_object = Agent.new
my_thesis.creator_resource << my_creator_object
```

and in fedora we'd get 

```
<my_thesis> <dc:creator> <my_creator_object>
```

```
    module DogBiscuits
        # DC.creator
        module Creator
            extend ActiveSupport::Concern
            included do
               has_and_belongs_to_many :creator_resource,
                 predicate: ::RDF::Vocab::MARCRelator.cre,
                 class_name: 'DogBiscuits::Agent'
            end
        end
    end
```

#### But how do we search for the creator if all we have is the id of the related creator objects?

By indexing info about the creator into the solr document for the Work. Otherwise if a search for the creator name  wouldn't get any results.

Do this with a custom indexer, like the one shown below.

Convention:
* '_resource' for the name of the relationship to the object (eg. creator_resource)
* '_value' for the name of the solr field for the 'preflabel' of the related object (eg.creator_value_tesim)
* '_value_alt' for the variant names contained in the 'altlabel' field of the related object (eg. creator_value_alt_tesim)

### Indexers

To index any additional fields into solr, do this with a local indexer. For example, when we add a creator, by default we only add the id for the Agent object to solr, but for searching and display we want the 'preflabel' too.

To add an indexer, add this into the model:

```
    # Index additional fields into solr
    class ExamPaperIndexer < Hyrax::WorkIndexer
        include DogBiscuits::IndexesExamPaper
    end
    
    def self.indexer
      ExamPaperIndexer
    end
```

And then create a concern for the indexing behaviour (get_values_to_index is telling the IndexesCommon concern what to index, IndexesCommon does the indexing):

```
module DogBiscuits
  module IndexesExamPaper
    extend ActiveSupport::Concern
    include DogBiscuits::IndexesCommon

    included do
      # Add all properties called *_resource to ensure the preflabel and altlabel of the related object
      #   are indexed in solr
      # Method must exist, but can return an empty array
      def get_values_to_index
        ['creator']
      end
    end
  end
end
```

#### Example - Creator

| property name in hydra app | predicate | has_and_belongs_to_many | default solr field | custom solr fields |
| --- | --- | --- | --- | --- |
| creator* | dc11.creator | false | creator_string_tesim; creator_string_si | creator_value_tesim; creator_value_sim ||
| creator_resource | marc_relator.cre | true | creator_ssim (object id)| creator_value_tesim (related object preflabel); creator_value_ssim (ditto); creator_value_sim (ditto); creator_value_alt_tesim (related object altlabel); values_tesim (object id) |

In solr, the default behaviour for has_and_belongs_to_many is to ignore the 'property' name (creator_resource) and use the predicate name (cre). If we want a creator property to house string values in addition to the HABM, then if we'd  'dc.creator' for the predicate, we would end up with a mixture of creator and creator_resource in the solr field for creator. The predicate name must be different to the property name (not the property predicate, this doesn't matter) ... hence using MARC Relator cre for creator instead of dc.creator. The same applies to publisher.

### Callbacks
Callbacks are a handy way of doing extra stuff. I have used 'before_save' a few times in the code. Caveat: I am not sure they always play nice with Hyrax in so far as I am not sure they are always called. An alternative is to do the same thing in the Hyrax Actor.

### Validators

It's possible to define validators which will ensure objects meet certain rules before they can be saved.

How far we want to go with this, I'm not sure, but as an example there is one in place to validate that all 'authority' objects have a preflabel and everthing else has a title.

```
    module DogBiscuits
    # validates that there is a preflabel (authorities) or title (works etc.)
        class HasLabelValidator < ActiveModel::Validator
 
            def validate(record)
              if record.authority? and record.preflabel.nil?
                record.errors[:preflabel] << 'You must provide a preflabel for authorities'
              elsif record.title.empty?
                record.errors[:title] << 'You must provide a title'
              end
            end
        end
    end
```

## Conventions

* Use directories under models/ for works, authorities, collections and filesets
* Metadata properties go in models/concerns/metadata/scheme_name/property_name.rb
* All properties for a work are listed in models/concerns/metadata/add_metadata/add_workname_metadata.rb - this way the main work model only needs one metadata concern including
* Indexers go in models/concerns/indexers/indexes_workname.rb
* HABM relationships are called habm-name_resource
* Solr fields for indexing the preflabel for a HABM object in the work's the solr_document are called habm-name_value
