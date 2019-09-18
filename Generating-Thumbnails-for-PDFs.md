**Note:** The following instructions are for developers.

By default, Vault/Hyku uses the [Hydra Derivates gem](https://github.com/samvera/hydra-derivatives) and ImageMagick to generate PDF thumbnails (see [code here](https://github.com/samvera/hyrax/blob/5a9d1be16ee1a9150646384471992b03aab527a5/app/services/hyrax/file_set_derivatives_service.rb#L49)). This works fine for PDFs that contain only either text or image, but we often have PDFs that contain images and text (the latter is often produced with [OCR](https://en.wikipedia.org/wiki/Optical_character_recognition)). The automatically generated thumbnails for this kind of PDF turn out black and white with just text and no images.

Currently, the workaround for this involves manually generating thumbnails with plans to hook it into the upload process in the future. We generate one set of thumbnails per collection.

## General Overview
1. Generate a CSV with 2 columns: a) the local file path (on the server) for the PDF, b) the file set ID in Vault
2. Run another script to generate thumbnails with the name `#{first_fileset.id}-thumb.jpg` (e.g. `0c99c0d9-5ecf-4c04-a9c5-eb3a00310b1b-thumb.jpg`)
3. Place the thumbnails in a directory `apps/assets/images/thumbnails/#{Collection.title.parameterize.underscore}` (e.g. thumbnails for the Official Gazettes of British Columbia go in `apps/assets/images/thumbnails/official_gazettes_of...`). The latter part of the path gives us a directory name that corresponds to the collection title in [snake case](https://simple.wikipedia.org/wiki/Snake_case).
4. Get Vault to check if an item is a PDF and, if so, point to this new thumbnail instead of the old one. I've already changed Vault to search for the correct thumbnail. See [here](#) for the list of views I've changed.

## Generating the CSV
There is a script in the `home/sufia/vault` directory titled `create_fileset_csv.rb`. It has the following code:
```ruby
require 'csv'
require 'fileutils'

CSV.open("clippings_filesets.csv", "a+") do |csv|
  csv << ["file_path", "fileset_id"]
  clippings_works.each do |work|
    work.members.each do |file_set|
      file_path = file_set.import_url
      if file_path.split(".").last == "pdf"
        fileset_id = file_set.id
        csv << [file_path, fileset_id]
      end
    end
  end
end
```
To use it, copy/paste and enter each line into the rails console.




