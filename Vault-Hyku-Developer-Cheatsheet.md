**Start the rails console for vault.library.uvic.ca**
* log in as sufia
* cd into `home/sufia/vault`
```bash
rails c -e production
AccountElevator.switch! "vault.library.uvic.ca"
```
**Restart the server (i.e. Apache)**
* pushes changes into production. `sudo systemctl restart httpd`
* Remember to also exit and restart the rails console!

**Search a directory recursively for a string of text**
* recursive = search that directory and all the directories and files it contains
* searches file names as well as the text within those files
```bash
grep -rnw path/to/dir -e "search text"
```
**Change the permissions or ownership of a file**

**Clear the rails console**
* Press `cntrl + l`

**Find the solr document attached to a collection, work, or file set**
* where object is the Collection, GenericWork, or FileSet object:
`SolrDocument.find(object.id)`

**Find all works in a collection**
```ruby
GenericWork.where(member_of_collection_ids_ssim: collection_id)
```

**Find *all* collections a work is in**

**Find *the first* collection a work is in**

**Create a new work show presenter with admin privileges**

**Run a job immediately**