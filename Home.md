Welcome to the Wiki for Vault, an instance of Hyku at UVic Libraries!

If you're completely new to Vault, we suggest starting with [What are Collections, Works, and File Sets?](https://github.com/UVicLibrary/Vault/wiki/What-are-Collections,-Works,-File-Sets%3F). More general information about Hyku's features can be found in the [Hyku Duraspace Wiki](https://wiki.duraspace.org/display/hyku/Hyku+Documentation).

You can
* click on the sidebar to the right to explore the wiki or
* add a new page (top right corner) or
* edit an existing one

General instructions for adding and editing wiki pages can be found [here](https://help.github.com/en/articles/adding-or-editing-wiki-pages).

General instructions for editing or adding content to a page are [here](https://help.github.com/en/articles/editing-wiki-content).

See more detailed instructions below:
  * [Conventions](#conventions)
  * [Adding Images to This Wiki](#adding-images-to-this-wiki)
  * [Cheatsheet (Jump to)](#cheatsheet-jump-to)
  * [Notes for Developers](#notes-for-developers)

## Conventions
The instructions in this wiki assume that you have access to edit collections and works, are logged in, and know how to get to the Dashboard.

Github has a graphic interface for editing pages (similar to WordPress). Underneath that, this wiki is written in [Markdown](https://www.markdownguide.org/getting-started). For more information about editing in Markdown, click on the help icon in the editing interface or see [this cheatsheet](https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet).

To add an empty line, end a line with two spaces and then hit Enter twice.  

For navigating the interface, instructions are written like this: <br/>Dashboard > Collections > All Collections tab > [Pick a collection]  

&gt; means click the button, tab, etc. with the name following the >. [Square brackets] indicate that the following word or phrase is *not* the name of a label but a literal instruction to click the name of a collection. In the example above, you would reach the page for a specific collection. Except for the cheatsheet, instructions **are generally bolded**.

## Adding Images to This Wiki

Adding images to a wiki is different from adding images to an issue on Github. Wiki images must have a URL (i.e. images be hosted and accessible online). If you're using an image you found online, this is fine. But we often want to include screenshots in our documentation.

I've created a Github repo (repository) for [Vault wiki images here](https://github.com/eltiffster/vaultWikiImages). To upload and embed an image into a wiki page, follow these steps:
1. Go to the [repo page](https://github.com/eltiffster/vaultWikiImages) and **drag and drop** the image from an Explorer window. Repeat this step with as many images as you like.
2. Click the green **Commit changes** button.
3. Your image should now appear in the list of files. **Click the name of your image** to view it.
4. Click **Download**. Then **copy the URL to the clipboard**. It should start with "raw.githubusercontent..."
5. In the editing interface for a page, click on the image icon. ![Add image button on Github Wiki](https://help.github.com/assets/images/help/wiki/wiki_add_image.png) **Paste the URL** there and **Click ok**.
6. **Click the preview tab** to see your image, or **click Save Page** to commit your changes.

## Cheatsheet (Jump to)
At the top of some pages, you'll see a bullet list or "table of contents" that contains links to other headings/sections on the same wiki page. You can see another example at the [page for featuring items](https://github.com/UVicLibrary/Vault/wiki/Featured-Collections,-Works,-or-Researchers).  

To make one, follow these steps:
1. The text you want to link to should be a heading (highlight the text and use the **h1**, **h2**, or **h3** buttons).
2. To make the cheatsheet, **make a bullet list** of all your heading titles. **Enclose each title** in square brackets.
3. After the closing square bracket, type (#) and, after the hash, type the heading title in lowercase with hyphens between words (see the example below).
4. **Preview** the changes or **click Save Page** to save them.  

The image on the left is what the "jump to" looks like in the edit box. The image on the right is what that text looks like when published.  

<img src="https://raw.githubusercontent.com/eltiffster/vaultWikiImages/master/editing_cheatsheet.png" width="55%"/>
<img src="https://raw.githubusercontent.com/eltiffster/vaultWikiImages/master/cheatsheet_preview.png" width="40%"/>

## Notes for Developers
These are notes about files and code for Vault's backend. (Feel free to ignore them if they're not relevant to you.)

They contain things like file names and locations, or explanations of methods/scripts. File paths and names are enclosed in backticks (\`) so that, for example, I could direct you to `views/catalog/some_file_name`. It's assumed that you know where to find the models, controllers, and views folders.

Larger blocks of code are enclosed in 3 backticks with explanations that follow. In most cases, the code is Ruby, but sometimes it's in JavaScript or HTML.

```ruby
# This is a code block. Include the name of the language in lowercase (e.g. ruby) after the 3 backticks for syntax highlighting.
  def new
    @document = Document.new
    @current_folder = File.join("/mnt","qdrive","/Digitization")
    @folders = Dir.entries(@current_folder).select {|entry| File.directory?(File.join(@current_folder, entry)) and !(entry =='.' || entry == '..') }.sort
  end
```