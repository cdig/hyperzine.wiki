This is an overview of Hyperzine's features, plus general tips, tricks, and advice.

To file bug reports or request new features, please [open an issue](https://github.com/cdig/hyperzine/issues).

To catch up on recent changes, jump down to the [changelog](#changelog).

<br>

# Setup Assistant
The first time you launch Hyperzine, the Setup Assistant will guide you through initial configuration.

<br>

# Browser Window
Use the Browser window to explore our library of assets, make quick changes, and open assets for editing.

#### Stuff You Should Know
* The asset name is an editable field.
    * Changes are saved when the name field loses keyboard focus or when you press return.
    * Press Esc to revert your changes.
* When no search query is entered, the most recently edited assets are displayed first.
  * This sort ordering is based on data from Dropbox and Finder, so it might differ between computers.
* When the **size slider** (top right) is moved all the way to the left, the browser switches to a compact display mode.
    * The size slider setting is shared across all browser windows, and is saved.
* When searching, every individual word in your search query must be present in an asset, or that asset won't be included in the search results.

#### Known Issues
* The list of tags under an asset is truncated after a few rows. This looks weird, but it's necessary for performance.
* You'll notice a bit of "pop-in" when scrolling or typing quickly, where assets take a split second to appear. This is a deliberate tradeoff made to keep searching, scrolling, and resizing lightning fast by only rendering assets the moment they're needed, and un-rendering them as soon as they leave the screen.

<br>

# Asset Window
The Asset window allows you to edit the content and metadata of an individual asset in the library.

#### Stuff You Should Know
* When adding files to an asset, the files are *copied*. The original files are left in place.
* The asset name and file names are editable fields. Changes are saved when the field loses keyboard focus or when you press return.
    * It's recommend to name assets with just letters, numbers, spaces, *maybe* parentheses, and no other punctuation. This will avoid certain issues, and make it easier to search for your assets.
    * Punctuation like slashes, colons, and periods are disallowed, because they're reserved for the filesystems on Mac and Windows.
* Click on a folder's thumbnail icon to expand its contents.
* Click on a file's thumbnail to open a Quick Look preview. Press spacebar or esc to close the preview.
* Click and drag on a file or folder thumbnail to quickly move a copy of that file out of Hyperzine (eg: by dragging to the Finder, or into Transmit, or other places where file drag-and-drop is supported).
* The leftmost button beside each file — the one that looks like a file icon — will reveal that file in the Finder.* To delete files or the entire asset, press and hold on the delete button.
* Click the **eye** button next to a file to use that file for the asset's thumbnail.
* The window is split into two panes.
    * You can drag the separator between the panes to resize them. Drag all the way to the left or right edge to completely hide a pane.
    * Double click the pane separator to reset it to the center.
* When searching files, the text you enter is directly matched against the file name. There's no advanced fuzzy-searching like in the Browser window (yet).
* Tags are generated automatically when Hyperzine loads from the tags that are associated with assets. To delete a tag, just remove all instances of it being used. (you may need to close and reopen Hyperzine before the deleted tags are cleared.)
* Add descriptions to tags by editing Tag Descriptions.json, found in Dropbox/System/Hyperzine/System

#### Known Issues
* Searching for files is kinda wonky.
* Adding a new file with the same name as an existing file in an asset will overwrite the existing file.
* Hyperzine will not display files whose names contain the following characters: `< > : ? " * | / \`
    * These are the characters that are disallowed by Windows or Mac, so you shouldn't use them in filenames.

<br>

# Changelog
Newest to oldest, grouped by version:

#### 0.5.1
* Bug fixes and minor improvements.
* You can scroll the tag suggestion list with the mouse wheel.

#### 0.5.0
* You can add notes to an asset. These notes are synced using LunchBox Sessions.
* To integrate with LunchBox Sessions, you can now set up an API Token using the Setup Assistant.
* The tag suggestion list is more helpful, and tags can now include descriptions.
* You will now see tag suggestions when searching the browser window.
* Double click the pane separator to reset it to the center.
* Some files weren't being displayed because their names contained a `,` character. This is fixed.
