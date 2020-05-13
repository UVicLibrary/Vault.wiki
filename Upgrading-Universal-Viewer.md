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
    Or, you can install the node modules elsewhere (e.g. in `/usr/local`) and then move the installed module into the `public` folder.
    ```bash
    cd /usr/local
    git clone https://github.com/UniversalViewer/uv-hello-world.git
    cd uv-hello-world
    npm i
    cp uv.zip [path to hyku or hyrax]/public # or mv uv.zip [path to hyku or hyrax]/public
    cd [path to hyku or hyrax]/public
    unzip uv.zip
    ```

3. Hyrax still needs a few extra files or else you will get an error message.
   * `/helpers/hyrax/iiif_helper.rb` - [see here](https://github.com/UVicLibrary/Vault/blob/master/app/helpers/hyrax/iiif_helper.rb)
   * `/services/hyrax/child_types.rb` - [see here](https://github.com/UVicLibrary/Vault/blob/master/app/services/hyrax/child_types.rb)
   * `/public/uv/uv-config.json` - [see here](https://github.com/UVicLibrary/Vault/blob/master/public/uv/uv-config.json)

4. We need to create/modify some files in order to swap out the old viewer for the new one.
   * `/public/uv/uv.html` - [see here](https://github.com/UVicLibrary/Vault/blob/master/public/uv/uv.html)
   * `/views/hyrax/base/iiif_viewers/_universal_viewer.html.erb` - [see here](https://github.com/UVicLibrary/Vault/blob/master/app/views/hyrax/base/iiif_viewers/_universal_viewer.html.erb)
   * `/views/hyrax/base/_representative_media.html.erb` - [see here](https://github.com/UVicLibrary/Vault/blob/master/app/views/hyrax/base/_representative_media.html.erb)

5. Your UV iframe will draw on the following URL (replace stuff in square brackets to fit your install):

   `[tenant base url]/uv/uv.html#?[manifest link]&config=[tenant base url]/uv/uv-config.json`

   * `tenant base url` is the domain name for your tenant (e.g. test.library.uvic.ca)
   * `manifest link` is the link to the work id + manifest.json (`/concerns/generic_works/[work id goes here]/manifest.json`)
