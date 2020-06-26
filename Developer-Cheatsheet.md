## Quick Links
#### Command Line
  * [Restart the server (i.e. Apache)](#restart-the-server-ie-apache)
  * [Change the permissions or ownership of a file or folder (recursively)](#change-the-permissions-or-ownership-of-a-file-or-folder)
  * [Search recursively for a string (of text) in a directory or file](#search-recursively-for-a-string-of-text-in-a-directory-or-file)
#### Navigating the Rails Console
  * [Start the rails console for vault.library.uvic.ca](#start-the-rails-console-for-vaultlibraryuvicca)
  * [Clear the rails console](#clear-the-rails-console)
  * [Search for a string within a list of an object's methods](#search-for-a-string-within-a-list-of-an-object's-methods)
#### Find [. . .] , given a [. . . ]
  * [Find the corresponding solr document, given a collection, work, or file set](#find-the-corresponding-solr-document-given-a-collection-work-or-file-set)
  * [Find all works in a collection, given that collection's ID](#Find-all-works-in-a-collection-given-that-collections-ID)
#### Create a Sample or Test Object
  * [collection presenter with admin privileges](#collection-presenter-with-admin-privileges)
  * [work show presenter with admin privileges](#work-show-presenter-with-admin-privileges)
  * [file set presenter with admin privileges](#file-set-presenter-with-admin-privileges)
#### Working with Metadata
  * [List IIIF metadata fields](#list-iiif-metadata-fields) (which appear in the IIIF manifest)
  * [List controlled vocabulary fields](#list-controlled-vocabulary-fields) (also called authority fields)
  * [List required fields](#list-required-fields)
  * [List primary terms](#list-primary-terms) (fields above the fold)
  * [List secondary terms](#list-secondary-terms) ("additional fields" below the fold)
  * [List all terms](#list-all-terms)
#### The Solr Admin Panel
  * [Finding a document by ID](#finding-a-document-by-id)
  * [Common query parameters](#common-query-parameters)
  * [Limiting results by model](#limiting-results-by-model) (collection, work, file set)
  * [Updating or posting information](#updating-or-posting-information)
  * [Return all index entries where a field is blank](#return-all-index-entries-where-a-field-is-blank)
  * [Return all index entries where a field is NOT blank](#return-all-index-entries-where-a-field-is-not-blank)
#### Miscellaneous
  * Change the visibility of a work, collection, or file set
  * Link_to tag with URL helpers (main_app)
  * Reindex an item (.update_index)
  * See the manifest for a specific work - add /manifest.json after the work ID
  * Return the current host/tenant - Account.find_by(tenant: Apartment::Tenant.current).&cname
***

## General Navigation (Command Line)

#### Start the rails console for vault.library.uvic.ca
* login and cd into `home/sufia/vault`
```bash
rails c -e production
AccountElevator.switch! "vault.library.uvic.ca"
```
#### Restart the server (i.e. Apache)
* `sudo systemctl restart httpd`
* pushes changes into production
* remember to also exit and restart the rails console!
* if a job is running, remember to restart sidekiq too

#### Change the permissions or ownership of a file or folder (recursively)
* Change ownership: `sudo chown [username] [file name or path] -R`
* Change group writing permissions (when logged in as the eponymous user of a group): `sudo chmod g+w [file name or path] -R`
* See who a group's members are: `groups [group name]` or just `groups` to see members of current user's group
 

#### Clear the rails console
* Press `cntrl + l`

#### Search recursively for a string (of text) in a directory or file
* recursive = search that directory and all the directories and files it contains
* searches file names as well as the text within those files
```bash
grep -rnw path/to/dir -e "search text"
```

#### Search for a string within a list of an object's methods
* For when you think there's already a method that returns what you want, but you don't remember what it's called
```
GenericWork.methods.grep(/string/)
```

## Find [. . .] , given a [. . . ]

#### Find the corresponding solr document, given a collection, work, or file set
* where object is the Collection, GenericWork, or FileSet object:
`SolrDocument.find(object.id)`

#### Find all works in a collection, given that collection's ID
`GenericWork.where(member_of_collection_ids_ssim: collection_id)`

#### Find an array of *all* collection IDs that a work is in, given that work
`GenericWork.member_of_collection_ids`


## Create a Sample or Test Object
Every collection/work/file set presenter needs two parameters:
  1. a `solr_document`, which you can [find like this](#find-the-corresponding-solr-document-given-a-collection-work-or-file-set)
  2. a current_ability (we'll set this to admin)

#### Collection presenter with admin privileges
`Hyrax::CollectionPresenter.new(solr_document, "admin")`

#### Work show presenter with admin privileges
`Hyrax::WorkShowPresenter.new(solr_document, "admin")`

#### File set presenter with admin privileges
`Hyrax::FileSetPresenter.new(solr_document, "admin")`

## Working with Metadata

#### List IIIF metadata fields
`Hyrax.config.iiif_metadata_fields`
* This is defined in `lib/hyrax/configuration.rb`

#### List controlled vocabulary fields
```ruby
fs = FileSet.last # Pick a specific file set or generic work
FileSet.controlled_properties
=> [:creator, :contributor, etc.]
```

#### List required fields
* For a generic work: `Hyrax::GenericWorkForm.required_fields`
* For a file set: `Hyrax::FileSetForm.required_fields`
* See hyrax list of [notable methods](https://samvera.github.io/customize-metadata-edit-form.html#notable-workform-methods)

#### List primary terms
* For a generic work: `Hyrax::GenericWorkForm.primary_terms`
* For a file set: `Hyrax::FileSetForm.primary_terms`
* See hyrax list of [notable methods](https://samvera.github.io/customize-metadata-edit-form.html#notable-workform-methods)

#### List secondary terms
* For a generic work: `Hyrax::GenericWorkForm.secondary_terms`
* For a file set: `Hyrax::FileSetForm.secondary_terms`
* See hyrax list of [notable methods](https://samvera.github.io/customize-metadata-edit-form.html#notable-workform-methods)

#### List all terms
* For a generic work: `Hyrax::GenericWorkForm.terms`
* For a file set: `Hyrax::FileSetForm.terms`
* See hyrax list of [notable methods](https://samvera.github.io/customize-metadata-edit-form.html#notable-workform-methods)

## The Solr Admin Panel

#### Finding a document by ID
* Navigate to a show page for a work or file set
* Copy its ID from the URL
* Go to the Query page in the Solr dashboard
* In `fq`, type `id:` and then paste in the item ID
* Click Query

#### Common query parameters
* See Solr documentation [here](https://lucene.apache.org/solr/guide/7_3/query-screen.html) and [here](https://lucene.apache.org/solr/guide/7_3/common-query-parameters.html)

#### Limiting results by model
* Go to the Query page in the Solr dashboard
* In `fq`, type `has_model_ssim:` and then the model name (e.g. `GenericWork`, `FileSet`)
* Click Query

#### Updating or posting information
* See [Solr Documentation](https://lucene.apache.org/solr/guide/7_3/documents-screen.html)

#### Return all index entries where a field is blank
* Example: a field called `year_tesim`
* In the `fq` box:
    `-year_tesim:["" TO *]`

#### Return all index entries where a field is NOT blank
* Example: a field called `year_tesim`
* In the `fq` box:
    `-year_tesim:[* TO *]`

## Miscellaneous

#### Change visibility of a collection, work, or file set
* See [instructions](https://github.com/UVicLibrary/Vault/wiki/Visibility-and-Permissions) on how to do this through the interface
* For a generic work, for example:
```ruby
gw = GenericWork.last
gw.visibility = "open"
gw.save
```
* To make a work private, you would do `gw.visibility = "restricted"` and `gw.save`

#### Link_to tag with helpers
* If you are using a helper path that is outside the hyrax namespace (e.g. `toggle_downloads_path`), you will have to format the `link_to` tag like this:
```ruby
<%= link_to "link text", main_app.toggle_downloads_path(local_variable: value...), remote: true, method: post, class: "some-class" %>
```
* See `views/hyrax/dashboard/collections/_form_discovery.html.erb` as [an example](https://github.com/UVicLibrary/Vault/blob/master/app/views/hyrax/dashboard/collections/_form_discovery.html.erb)

#### Reindex an item
* `gw.update_index` (same for collections and file sets)

#### Return the current host/tenant
* `request.base_url` (for views) or `Account.find_by(tenant: Apartment::Tenant.current).&cname` (where `request.base_url doesn't work)
* As a true/false statement to check which tenant:
  * `request.base_url.include? "vault"` or `Account.find_by(tenant: Apartment::Tenant.current).&cname.include? "vault"`