**Note:** You must have [upgraded Universal Viewer](https://github.com/UVicLibrary/Vault/wiki/Upgrading-Universal-Viewer) to the Hyrax 3 version first.

### Overview
1. Integrate file set data into the IIIF manifest used by Universal Viewer (add /manifest.json to the end of a show page link for a work)
2. When a user changes images/pages, update the metadata in the right panel to the page currently selected
3. Insert a hook that detects when a user selects a new page
4. Make a request to the manifest link
5. Receive and parse the JSON response for the correct page-level metadata
6. Update the metadata panel with that page's information
