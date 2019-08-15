## Jump to
* [**Feature a Collection**](#how-to-feature-a-collection-or-work) - Dashboard > Collections (sidebar) > All Collections > [Pick a collection] > Feature/Unfeature
* [**Feature a Work**](#how-to-feature-a-collection-or-work) - Dashboard > Works (sidebar) > All Works > [Pick a work] > Feature/Unfeature
* [**Feature a Researcher**](#how-to-feature-a-researcher) - Dashboard > Settings > Content Blocks (sidebar) > Featured Researcher tab
* [**Change the order of featured collections/works**](#how-to-change-the-order-of-featured-collections-or-works) - Home page (scroll down) > Drag and drop grey handle > Save order button

Featured collections and featured works are displayed on the home page ([vault.library.uvic.ca](http://vault.library.uvic.ca)). Currently, we can feature up to six collections and up to six works. Click each tab below the main heading to cycle between categories (collections, works, researchers).  

To feature a collection or work, these three criteria must be met:
1. You have the right permissions (e.g. you are an admin) to feature the collection or work
2. There are five or fewer featured items in that category already (the one you are about to add being the sixth)
3. The collection or work you want to feature is public

![Screenshot of the Vault home page](https://raw.githubusercontent.com/eltiffster/vaultWikiImages/master/homepage_featured_collections.png)

## How to Feature a Collection or Work
To feature a collection or work, go to its page in the Dashboard by clicking **Collections or Works** in the sidebar, depending on what you want to feature. Pick the collection or work from the list. Then click the **Feature button**. If you can't feature a collection or work, there will be a message explaining why the button is disabled. 
 
This is the same page for unfeaturing a collection or work.

![screenshot of dashboard sidebar](https://raw.githubusercontent.com/eltiffster/vaultWikiImages/master/sidebar.png)
![screenshot of toolbar for unfeaturing collections](https://raw.githubusercontent.com/eltiffster/vaultWikiImages/master/collection_toolbar.png)

## How to Feature a Researcher
Go to the Dashboard and **click Settings** on the sidebar. A dropdown list will appear. Click on **Content Blocks** and then the **Featured Researcher** tab. Here, you can edit the text or upload an image/thumbnail to display on the homepage.

![Sidebar links for content blocks](https://raw.githubusercontent.com/eltiffster/vaultWikiImages/master/content_blocks.png)
![Interface for changing featured researcher](https://raw.githubusercontent.com/eltiffster/vaultWikiImages/master/content_blocks_all.png)

## How to Change the Order of Featured Collections or Works
On the home page below the "Featured" cards, you'll find a sortable list of the currently featured works and collections. **Drag and drop the grey handle** of the collection or work you want to move. Then **click Save Order** to save these changes.

![home page interface for changing order of featured items](https://raw.githubusercontent.com/eltiffster/vaultWikiImages/master/change_featured_order.png)

## Notes for Developers
### Related Files
These partials are in views/hyrax/homepage
`_home_content` is everything that isn't the header/footer
`_sortable_featured` is the partial for the "change order" interface
`_card` is rendered for every featured collection or work. It needs a local variable `presenter` that takes each item in `@featured_collection_list.collection_presenters` or `Hyrax::WorkShowPresenter`.

### How Vault Determines Which Button to Show (Feature/Unfeature)
To change the max number of featured works or collections, ...