**Note:** You must have [upgraded Universal Viewer](https://github.com/UVicLibrary/Vault/wiki/Upgrading-Universal-Viewer) to the Hyrax 3 version first.

...

By default, Universal Viewer (UV) shows work-level metadata in the "More Information" panel on the right side. We have changed this to show file set-level or page-level metadata, mainly so that users can view a page's transcription alongside its image. Whenever a user selects or views a different page, the metadata panel refreshes with metadata for the newly selected page.

Below is an example of a file set's abstract/transcript on its dedicated page, followed by a screenshot of what it looks like in the viewer.

...
...

## Developer Notes

### Overview
1. Integrate file set data into the IIIF manifest used by Universal Viewer (add /manifest.json to the end of a show page link for a work)
2. When a user changes images/pages, update the metadata in the right panel to the page currently selected
3. Insert a hook that detects when a user selects a new page
4. Make a request to the manifest link
5. Receive and parse the JSON response for the correct page-level metadata
6. Update the metadata panel with that page's information
