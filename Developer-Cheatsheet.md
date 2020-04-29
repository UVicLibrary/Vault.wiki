## Quick Links
#### Command Line
  * [Switching users](#switching-users)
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
#### The Solr Admin Panel
  * Finding a document by ID
  * Limiting results by model (collection, work, file set)
  * Updating or posting information
  * [Return all index entries where a field is blank](#return-all-index-entries-where-a-field-is-blank)
  * [ Return all index entries where a field is NOT blank](#return-all-index-entries-where-a-field-is-not-blank)
#### Miscellaneous
  * Change the visibility of a work, collection, or file set
  * Link_to tag with URL helpers (main_app)
  * Reindex an item (.update_index)
  * See the manifest for a specific work - add /manifest.json after the work ID
  * Return the current host/tenant - Account.find_by(tenant: Apartment::Tenant.current).&cname
***

## General Navigation (Command Line)

#### Switching users
* Typically, we create one central user who owns (and therefore has permissions for) all of the directories and files associated with an app. For Vault, this is sufia.
* Most common reason to switch users: need sudo privileges to install a package, which sufia doesn't have but your user account does
* When we make changes through the command line, we do so as sufia so they retain ownership of the app. That way, any developer can switch users to sufia and make changes without changing permissions.
* Sometimes we need to [change the ownership](#change-the-permissions-or-ownership-of-a-file-or-folder) of a file
```bash
# Switch users to sufia
sudo su sufia
# Switch back to your own user
su tjychan
# Check the current user. In Putty, you can also see this as [tjychan@belinda ~]
whoami
# => tjychan
```

#### Start the rails console for vault.library.uvic.ca
* log in as sufia
* cd into `home/sufia/vault`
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
* For when you think there's already a method that returns what you want, but you don't know/remember the syntax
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

## The Solr Admin Panel

#### Finding a document by ID

#### Limiting results by model (collection, work, file set)

#### Updating or posting information

#### Return all index entries where a field is blank
* Example: a field called `year_tesim`
* In the `fq` box:
    `-year_tesim:["" TO *]`

#### Return all index entries where a field is NOT blank
* Example: a field called `year_tesim`
* In the `fq` box:
    `-year_tesim:[* TO *]`