As of April 2020, we are using Hyrax version 2.3.3, which uses the [PulUvRails](https://github.com/pulibrary/pul_uv_rails) gem by Princeton University Libraries. The latter is deprecated and has been removed from Hyrax 3. We want to upgrade our [Universal Viewer](https://universalviewer.io/) to be like the one in Hyrax 3.

Check [this commit](https://github.com/UVicLibrary/Vault/commit/4fe385597a263af19acf4a6871bc91fd0fd0d5f5) for a list of file changes (Note: some of these changes are for adding page-level metadata to the upgraded viewer. For some reason, `rake hyrax:universal_viewer:install` didn't work for us.)

The following steps to finish the upgrade are based on [this issue](https://github.com/samvera/hyrax/pull/3696) and [this rake task](https://github.com/samvera/hyrax/blob/master/lib/tasks/universal_viewer.rake):

1. Clone this [minimal UV example](https://github.com/UniversalViewer/uv-hello-world)

     `git clone https://github.com/UniversalViewer/uv-hello-world.git`

2. Install and copy it to Hyku app.
     ```
     cd uv-hello-world
     npm i
     cp uv-hello-world/uv [path to hyku or hyrax]/node_modules/universalviewer/ -r
     cd [path to hyku or hyrax]
     yarn install
     ```
    Or, if your node or npm version is not high enough, or you can't install yarn, run through the tasks in [package.json](https://github.com/UVicLibrary/Vault/blob/master/package.json) manually using files extracted from installing uv-hello-world.
    ```
    cd [path to hyku or hyrax]
    git clone https://github.com/eltiffster/uv.git
    mv uv public/
    ```

3. Rename/replace files to apply changes
     ```bash
     mv app/views/hyrax/base/_new_representative_media.html.erb app/views/hyrax/base/_representative_media.html.erb
     mv public/uv.html public/uv.html
     ```
     **Note:** There is already a `uv.html` file in the `public` folder that you will have to rename or delete
     
4. Make sure you've copied over all the other files from the commit referenced above (`iiif_helper.rb`, `child_types.rb`, `uv-config.json`, etc.). Otherwise, you will get errors saying Hyku/Hyrax can't find these files.

