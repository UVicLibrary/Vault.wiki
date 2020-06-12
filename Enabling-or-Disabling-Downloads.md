## Cheatsheet (Jump to)
* [Set Downloads by Collection](#set-downloads-by-collection) - Dashboard > Edit collection > Discovery tab
* [Batch Uploads](#batch-uploads) - downloadable column > "false" for non-downloadable (omit for downloadable)
* [Single Work](#single-work) - sidebar > check for downloadable (default) or uncheck to disable downloads

## Set Downloads by Collection

To set all works in a collection to be downloadable or non-downloadable
1. Go to **the Edit page** for a collection
2. Click the **Discovery tab**
3. Click the **Allow downloads** or **Disallow downloads** button
4. Vault will process your files automatically and send you an email when it's done

<kbd>![image of downloadable buttons in interface](https://raw.githubusercontent.com/eltiffster/vaultWikiImages/master/downloadable_buttons.png)</kbd>

## Batch Uploads
Here are some sample lines from a CSV:

<kbd>![sample csv](https://raw.githubusercontent.com/eltiffster/vaultWikiImages/master/sample_downloadable_csv.png)</kbd>

If you don't specify the downloadable attribute during a batch upload, **works will default to downloadable**.

To set a work to be downloadable or not, add a column "downloadable" and make each value either
1. **"true"** - downloads enabled (for that specific work)
2. **"false"** - downloads disabled (for that specific work)

## Single Work

To enable or disable downloads for a single work, go to **Edit work** > **sidebar**. When creating a work, the box is checked by default.

<kbd><img src="https://raw.githubusercontent.com/eltiffster/vaultWikiImages/master/work_sidebar.png" width=50% /></kbd>