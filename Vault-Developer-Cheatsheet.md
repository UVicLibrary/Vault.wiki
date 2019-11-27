**Start the rails console for vault.library.uvic.ca**
* log in as sufia
* cd into `home/sufia/vault`
```
rails c -e production
AccountElevator.switch! "vault.library.uvic.ca"
```

**Find the SolrDocument attached to a Collection, GenericWork, or FileSet**
* where object is the Collection, GenericWork, or FileSet object:
`SolrDocument.find(object.id)`

**Find all works in a collection**
```ruby
collection_id = Collection.find(id).id
GenericWork.where(member_of_collection_ids_ssim: collection_id)
```


**Find *all* collections a work is in**

**Find *the first* collection a work is in**