## Cheatsheet (Jump to)
* **Dashboard Sidebar** >  ** Cdm Migrator dropdown** (under Tasks) > **File Path Checker**

If Vault can't find a file at the path in the url column, it will throw an error and the entire batch upload will stop and restart. To avoid this, we created a "file path checker" tool that checks if a file exists at the path provided. If the checker can't find anything, it will print out a list of empty file paths and the corresponding line in the CSV.

To use the file path checker, click on **Cdm Migrator** in the Dashboard sidebar to expand the menu, and then click **File Path Checker**.

![dashboard sidebar with cdm migrator expanded](https://raw.githubusercontent.com/eltiffster/vaultWikiImages/master/path_checker_sidebar.png)

Then simply upload your CSV file via the **"Choose file"** button in the image below and **click Check CSV**. The file path checker will generate a table with the line numbers and file paths that are empty.

![file path checker table of empty paths](https://raw.githubusercontent.com/eltiffster/vaultWikiImages/master/bad_file_paths.png)

If all the file paths are valid, the file path checker will refresh with the message below.

![Success message: All file paths are valid](https://raw.githubusercontent.com/eltiffster/vaultWikiImages/master/valid_file_paths.png)
