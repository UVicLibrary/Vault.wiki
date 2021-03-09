Sometimes values are missing from the label field for controlled properties, such as "exhibition catalogs" from the genre (label) field. Reindexing a work with the correct label fields does persist the right values, but it breaks faceting/filtering behaviour for all values, meaning the correct works don't show up in filtered search results.

In this guide,

**URI field** refers to the Solr field that contains URIs (e.g. `genre_tesim`).

**Label field** refers to the field that contains the corresponding label values (e.g.`genre_label_sim`).

**Shadow field** refers to a custom field configured in Blacklight, created specifically to handle an exception that is missing from the label field (e.g.`genre_sim`). This field must end in `sim` (as opposed to `tesim`) in order to facet properly.

## How to Fix It

We create a [shadow field](#create-and-configure-the-shadow-field) that will give us the faceting functionality that we want for the missing value. Then we configure it to imitate the label field. So, for example, the text for a link should be the missing value ("exhibition catalogs") and it should display the proper number of hits (i.e. items with the corresponding URI for the missing value).

Then we divert searches that would normally lead to the label field to use this shadow field instead. This includes links on a work show page as well as links in the facet partial.

- [Create and Configure the Shadow Field](#create-and-configure-the-shadow-field)
- [Create a Facet Partial](#create-a-facet-partial)
- [Link to the Facet on a Work Show Page](#link-to-the-facet-on-a-work-show-page)

### Create and Configure the Shadow Field

Create/configure a "shadow field" that consists of only one value based on the URI field ("genre_sim"). This is set in `app/controllers/catalog_controller.rb`. Configure it with the following options:

1. **Solr name** for the shadow field should be the same as the corresponding label field. If I have a shadow field "genre_sim", the label should be the same as "genre_label_sim". The latter is equivalent to `solr_name('genre_label')`.

2. **label**: should be the same as the label field ("Genre").

3. **query**: The field should link to a query hash:
   1.  The first key is the query string (e.g. `exhibition_catalog`) that will appear in the params and search path
   2.  The value for this key is a hash. The hash should contain a label for the value that will appear as a link in the facet parital (i.e. `label: "exhibition catalogs"`). The hash should also contain an `fq` for the URI field that filters out all values except the URI you're looking for (the URI for "exhibition catalogs" is http://vocab.getty.edu/aat/300026096).

3. Example of the full query hash:
    ```
       query: { 
         exhibition_catalogs: {
             label: "exhibition catalogs",
             fq: 'genre_tesim: "http://vocab.getty.edu/aat/300026096"'
           } 
       }
    ```
4. **Show**: once you're satisfied with how the shadow field looks, set the property `show: false`.

### Create a Facet Partial

See `app/views/catalog/_genre_label_facet.html.erb` for details.

1. Create a facet partial that will render the missing value. The partial should be stored in `views/catalog`. Example: `app/views/catalog/_genre_label_facet.html.erb`.

2. Do an [RSolr](https://github.com/rsolr/rsolr#querying-) search for items covered by the query. This is so we can display the correct number of hits for the missing value. See the file for details on how to include the missing item in the paginator so that it renders items in the proper order.

3. In `app/helpers/blacklight/facets_helper_behaviour.rb`, add an exception inside `render_facet_value`. Example:
```
    if facet_field == "genre_label_sim" and item.value == "exhibition catalogs"  
	path = path_for_facet(facet_field, item).gsub('genre_label_sim','genre_sim').gsub('exhibition+catalogs','exhibition_catalogs')
    else
    	path = path_for_facet(facet_field, item)
    end
```

### Link to the Facet on a Work Show Page
1. Edit `app/views/hyrax/generic_works/attribute_rows.html.erb` to use a custom renderer and pass in the URI field values. We are going to use the URI field values to check if the genre label values should include "exhibition catalogs".

   ```
   <%= presenter.attribute_to_html(:genre_label, render_as: :genre_label, genre_tesim: presenter.genre) %>
   ```

2. Create this custom renderer (e.g. `app/renderers/hyrax/genre_label_renderer.rb`) and make sure it inherits from `Hyrax::AttributeRenderer`. This new renderer has access to the URI field values via `options.fetch(:genre_tesim)`. Check for the proper URI and then add "exhibition catalogs" when needed. See `app/renderers/hyrax/genre_label_renderer.rb` for more details.
3. Divert the search path to the shadow field rather than the label field by editing the `search_path(value)` method.

   ```
   if value == "exhibition catalogs"
      Rails.application.routes.url_helpers.search_catalog_path(:"f[genre_sim][]" => value.gsub(" ","_"))
   else
      Rails.application.routes.url_helpers.search_catalog_path(:"f[#{field.to_s}_sim][]" => value)
   end
   ```

Done!