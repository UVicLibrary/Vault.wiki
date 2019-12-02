## Cheatsheet (Jump to)
* **[Notes for Developers](#notes-for-developers)**
  * Return the path to a PDF thumbnail image, given a file set: `FileSet.pdf_thumbnail_path`
  * **[Views Where Thumbnails Appear](#views-where-thumbnails-appear)**  

By default, Vault/Hyku uses the [Hydra Derivates gem](https://github.com/samvera/hydra-derivatives) and Mini Magick to generate PDF thumbnails (see code [here](https://github.com/samvera/hyrax/blob/5a9d1be16ee1a9150646384471992b03aab527a5/app/services/hyrax/file_set_derivatives_service.rb#L49)). This works fine for PDFs that contain only either text or image, but we often have PDFs that contain images and text (the latter is often produced with [OCR](https://en.wikipedia.org/wiki/Optical_character_recognition)). The automatically generated thumbnails for this kind of PDF turn out black and white with just text and no images.

<img alt="example of a bad PDF thumbnail" src="https://raw.githubusercontent.com/eltiffster/vaultWikiImages/master/bad_pdf_thumbnail.png" height="300" />
<img alt="example of a good PDF thumbnail" src="https://raw.githubusercontent.com/eltiffster/vaultWikiImages/master/71079320-a6ad-4102-9c5f-f26181bd8165-thumb.jpg" height="300" />

*The default thumbnail (left) and the modified thumbnail (right)*

To get around this, we use an alternative image-processing software called [poppler-utils](https://en.wikipedia.org/wiki/Poppler_(software)) and other code libraries. PDF thumbnails are now automatically generated on item upload. To see the old instructions for running a script to generate thumbnails, see [here](https://github.com/eltiffster/vaultWikiImages/blob/master/old_pages/pdf_thumbnails.md).

## Notes for Developers
Uploading an item triggers the Create Derivatives job, which in turn triggers a whole bunch of other files until it gets to `services/hyrax/file_derivative_service`. This is where the call to the Hydra Derivatives gem finally happens:

```ruby
      def create_pdf_derivatives(filename)
        Hydra::Derivatives::PdfDerivatives.create(filename,
                                                  outputs: [{
                                                    label: :thumbnail,
                                                    format: 'jpg',
                                                    size: '338x493',
                                                    url: derivative_url('thumbnail'),
                                                    layer: 0
                                                  }])
        extract_full_text(filename, uri)
      end
```
We swap out the call with our own thumbnail generation method, which uses the [CombinePDF](https://github.com/boazsegev/combine_pdf) and [pdftoimage](https://github.com/robflynn/pdftoimage) gems. This creates a new image in `public/pdf_thumbnails/[collection_name]/[file set id]-thumb.jpg`.

```ruby
          first_page = CombinePDF.load(new_filename).pages[0]
          new_pdf = CombinePDF.new
          new_pdf << first_page
          first_page_path = "/usr/local/rails/vault/working/#{File.basename(new_filename).split(".")[0].gsub("&","_")}-cover.pdf" # & in a file name causes this to fail
          new_pdf.save first_page_path
          # Resize, create and save a thumbnail in assets directory
          # Find what collection the fileset belongs to and create a folder named after it
          collection = Collection.find(@file_set.parent.first.member_of_collection_ids.first)
          collection_title = collection.title.first.parameterize.underscore
          # If directory doesn't already exist, create one
          path_prefix = "/usr/local/rails/vault/public/pdf_thumbnails/#{collection_title}"
          unless File.directory?(path_prefix)
            FileUtils.mkdir_p(path_prefix)
          end
          target_path = "#{path_prefix}/#{@file_set.id}-thumb.jpg"
          image = PDFToImage.open(first_page_path).first.resize("50%").save(target_path) # Change to assets folder named by collection
          File.delete(first_page_path)
```

To get the file path to a PDF file set's thumbnail, use the `FileSet.pdf_thumbnail_path` method.

### Views Where Thumbnails Appear
I'm hoping to change and (re)index the paths for new and existing items in future.
All the following views are partials.  

In `views/catalog`
* `index_gallery`
* `index_masonry`
* `index_slideshow`
* `thumbnail_list_default`  

In `views/collections`
* `list_works`
* `show_document_list_row`   

In `views/hyrax/base`
* `member`  

In `views/hyrax/homepage`
* `featured_fields`
* `list_works`  

In `views/dashboard`
* `/collections/show_document_list_row`
* `/works/list_works`


