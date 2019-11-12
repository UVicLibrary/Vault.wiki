## Cheatsheet (Jump to)
* **Dashboard Sidebar** >  ** Cdm Migrator dropdown** (under Tasks) > **File Path Checker**

If Vault can't find a file at the path in the url column, it will throw an error and the entire batch upload will stop and restart. To avoid this, we created a "file path checker" tool that checks if a file exists at the path provided. If the checker can't find anything, it will print out a list of empty file paths and the corresponding line in the CSV.

![file path checker table of empty paths](https://raw.githubusercontent.com/eltiffster/vaultWikiImages/master/bad_file_paths.png)


