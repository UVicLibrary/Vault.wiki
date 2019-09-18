Vault organizes digital objects into 3 different categories:
* **Works** are the main building blocks of a collection and the metadata (such as title, description, contributor) for a specific object is attached to a work.
* **Collections** are groups of works. A single work can be a member of one or more collections.
* **File Sets** are the digital objects themselves, which contain minimal metadata and can be downloaded by public users. One work can have multiple file sets. For example, a work may have two different versions or editions where each version/edition gets its own file set but is associated with the same work.

File sets are members of works, and works are members of collections.

There is a fourth category. **Admin Sets**, but we won't talk about it much since only administrators can access them. For our purposes, an admin set is a template for creating works with some pre-determined, default settings for release or visibility.

<img alt="diagram of the relationship between Collections, Works, and File Sets" src="https://raw.githubusercontent.com/eltiffster/vaultWikiImages/master/hierarchy.png" width="100%" />  


For more information about these categories, see the section on ["Definitions"](https://docs.google.com/document/d/1BN7_YnaCZXhbRTOqWooXhGz2SBojpLI-js5d28db6lU/edit) in the official Hyku Documentation (draft).

## Visibility

For all the items in a collection to be viewable, browseable, and searchable, all its works and file sets must be public. Unintentionally leaving works or file sets private results in scenarios where public users can see the metadata for the collection/work but not the file itself.

To avoid this issue, use the "Make Public" or "Make Private" button for a collection. This will set all its works and file sets to public.

To find the button, go to **Dashboard > Collection > [Click a collection] > Make Public or Make Private**. This process can take a while so Vault will email you when it's finished.

![Toolbar for setting visibility of a collection](https://raw.githubusercontent.com/eltiffster/vaultWikiImages/master/public_private_toolbar.png)