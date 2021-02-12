* Install [Draper](https://github.com/drapergem/draper) gem: `gem 'draper', '~> 4.0'`

## Transferred

### Controllers
* `concerns/hyku/iiif_manifest`

### Models
* `concerns/hyrax/solr_document_behavior.rb`
* `concerns/hyrax/solr_document/metadata.rb`

### Services
* `hyrax/manifest_builder_service.rb`
* `hyrax/custom_manifest_builder_service.rb` (inherits from above)

## To Do

### Presenters
* `hyrax/iiif_manifest_presenter.rb`
* `hyrax/custom iiif_manifest_presenter.rb`

### Config
* `features.rb`

See https://github.com/samvera/hyrax/pull/4412/files