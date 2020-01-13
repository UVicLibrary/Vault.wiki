EDTF or Extended Date/Time Format is a standardized way of expressing dates/times as a text string. From the [Library of Congress website](https://www.loc.gov/standards/datetime/):
> The Extended Date/Time Format (EDTF) was created by the Library of Congress with the participation and support of the bibliographic community as well as communities with related interests. It defines features to be supported in a date/time string, features considered useful for a wide variety of applications.

At time of writing, Hyku does not support EDTF. We have integrated EDTF into Vault using the [edtf ruby gem](https://github.com/inukshuk/edtf-ruby), created by Sylvester Keil.

For example, Vault saves dates in EDTF notation (e.g. `["1913/1921"]`) but displays them in humanized form to users (see image below). This conversion is handled by the edtf gem.  

*Human-readable label on a work's display page*

We've also added the ability to sort works by title and date created in the following pages:
* public collection pages - [example](https://vault.library.uvic.ca/collections/6576cedf-1282-4089-8351-08f73f4199b4?locale=en)
* search results (sort results in ascending/descending order by title/date) - [example](https://vault.library.uvic.ca/catalog?utf8=%E2%9C%93&locale=en&search_field=all_fields&q=dickens)
* faceted search results (filter results by date) - [example](https://vault.library.uvic.ca/catalog?utf8=%E2%9C%93&locale=en&search_field=all_fields&q=dickens)

## Notes for Developers

Hyku saves almost every metadata field as a multiple, i.e. an array with one or more string values (see below). However, Solr can't sort on a multiple field like `tesim`. To get around this, we've modified Vault to create two new indexing fields called `title_sort_tesi`, `year_sort_dtsi`, and `year_sort_dtsim`

Note that these extra data fields will show up only in the Solr interface and not in the rails console.

### Related Files
* `controllers/catalog_controller`
* `indexers/work_indexer`

### Sorting by Title

### Sorting by Date Created
Dates are saved in Solr format (see ["Working with Dates"](https://lucene.apache.org/solr/guide/7_7/working-with-dates.html)). Here are some examples of how we want to sort dates.


