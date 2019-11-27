**Start the rails console for vault.library.uvic.ca**
* log in as sufia
* cd into `home/sufia/vault`
```bash
rails c -e production
AccountElevator.switch! "vault.library.uvic.ca"
```

**Find the solr document attached to a collection, generic work, or file set**
* where object is the Collection, GenericWork, or FileSet object:
`SolrDocument.find(object.id)`

**Find all works in a collection**
```ruby
GenericWork.where(member_of_collection_ids_ssim: collection_id)
```


**Find *all* collections a work is in**

**Find *the first* collection a work is in**

**Search a directory recursively for a string of text**
* recursive = search that directory and all the directories and files it contains
* searches file names as well as the text within those files
```bash
grep -rnw path/to/dir -e "search text"
```

**Create a new work show presenter with admin privileges**