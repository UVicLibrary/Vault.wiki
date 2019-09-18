Vault organizes digital objects into 3 different categories:
* **Works** are the main building blocks of a collection and the metadata (such as title, description, contributor) for a specific object is attached to a work.
* **Collections** are groups of works. A single work can be a member of one or more collections.
* **File Sets** are the digital objects themselves, which contain minimal metadata and can be downloaded by public users. One work can have multiple file sets. For example, a work may have two different versions or editions where each version/edition gets its own file set but is associated with the same work.

File sets are members of works, and works are members of collections.

There is a fourth category called an admin set, but since only administrators have access to this, we won't talk about it very much here. For our purposes, an admin set is a template for creating works with some pre-determined, default settings for release or visibility.

<img alt="diagram of the relationship between Collections, Works, and File Sets" src="https://raw.githubusercontent.com/eltiffster/vaultWikiImages/master/hierarchy.png" width="100%" />

For more information about these categories, see the section on ["Definitions"](https://docs.google.com/document/d/1BN7_YnaCZXhbRTOqWooXhGz2SBojpLI-js5d28db6lU/edit) in the official Hyku Documentation (draft).