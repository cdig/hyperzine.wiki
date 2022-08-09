This is an overview of Hyperzine's features, plus general tips, tricks, and advice.

To file bug reports or request new features, please [open an issue](https://github.com/cdig/hyperzine/issues).

To catch up on recent changes, jump down to the [changelog](#changelog).

## Setup Assistant
The first time you launch Hyperzine, the Setup Assistant will guide you through initial configuration.
* You can press the Return key to proceed to the next step, or Esc to return to the previous step.
* The **Local Name** field only allows letters, numbers, and spaces to be entered.
* To integrate with LunchBox Sessions, you'll need an API Key. Ask Ivan or Owen for help with this.
* To change the configuration again in the future,
    * Mac: open Hyperzine > Preferences or use the `⌘,` shortcut.
    * Win: use the `Ctrl+,` shortcut.
* There's an easter egg if you're somehow able to trick Hyperzine into scanning a folder that doesn't exist. Good luck :)

## Browser Window
Use the Browser window to explore our library of assets, make quick changes, and open assets for editing.
* You may open as many Browser windows as you wish.
    * Mac: `⇧⌘N` or select New Browser Window from the menu bar.
    * Win: `Shift+Ctrl+n`
* Click an asset's thumbnail image to open the asset.
* If the asset doesn't have a thumbnail image, it will be displayed with a randomized **frustrated face**.
* The asset name is an editable field.
    * Changes are saved when the name field loses keyboard focus or when you press return.
    * Press Esc to revert your changes.
* Click a tag under an asset to add that tag to the current search query.
* When no search query is entered, assets are displayed in alphabetical order by name.
* When the **size slider** (top right) is moved all the way to the left, the browser switches to a compact display mode.
    * The size slider setting is shared across all browser windows, and is saved.
* **Known Issues**
    * The list of tags is truncated after a few rows. This looks weird, but it's necessary for performance.
    * You'll notice a bit of "pop-in" when scrolling or typing quickly, where assets take a split second to appear. This is a deliberate tradeoff made to keep searching, scrolling, and resizing lightning fast by only rendering assets the moment they're needed, and un-rendering them as soon as they leave the screen.

#### Browser Search
* To quickly focus the search field,
    * Mac: `⌘F`
    * Win: `Ctrl+F`
* Each individual word in your search query is fuzzy-matched against the **ID, name, tags, and filenames** in each asset. Other metadata is not considered.
* The order of words in your search query doesn't matter.
* No partial matches — every individual word in your search query must be present in an asset, or that asset won't be included in the search results.
* You can put a minus sign (-) in front of a word to exclude any assets that match that word.
* You can use a special *colon syntax* to search specifically for an **ID, name, tag, filename, or file extension** in an asset. Examples:
    * To find assets with files named "backup", search for `file:backup`.
    * To find assets that contain PNGs, search for `ext:png`.
    * To find assets created by Carl, but not assets created by others that mention Carl, search for `id:carl`.
* You can combine the above two options, somewhat.
    * A search for `electrical ext:-ai` will find all assets related to electrical stuff, but exclude any assets with files that have an "ai" extension.
    * This feature is poorly designed and unreliable.
* Dashes and underscores are usually treated as spaces (except for words excluded with (-)), and most other punctuation is ignored.
* The search algorithm is tuned to minimize false negatives (stuff you wanted but didn't get) at the cost of more false positives (stuff you got but didn't want).
* Results are ranked based on the number of times the individual words of your search query match the contents of each asset.
    * For example, an asset whose name and 3 tags match various words in your query will rank higher than an asset with only 2 tags that match words in the query.
    * When some parts of an asset (like the name or id) *exactly* match your search query (case-insensitive), they'll be ranked higher than other, fuzzier matches.
    * When multiple assets have the same result ranking, they are then sorted alphabetically.

## Asset Window
The Asset window allows you to edit the content and metadata of an individual asset in the library.
* The asset's ID and approximate size-on-disk are shown in the **title bar**.
    * Note that the size-on-disk also includes metadata and cached thumbnails, not just the files in the asset.
* Use the **tool bar** to change the size of thumbnails, search for files inside the asset, or perform common actions.
* To delete files or the entire asset, press and hold on the delete button.
* The window is split into two main panes.
    * The left pane of the asset window lists the files contained by the asset.
    * The right pane is devoted to asset metadata.
    * You can drag the separator between the panes to resize them. Drag all the way to the left or right edge to completely hide a pane.
    * Double click the pane separator to reset it to the center.
* When searching files, the text you enter is directly matched against the file name. There's no advanced fuzzy-searching like in the Browser window (yet).
* **Known Issues**
    * Searching for files is kinda wonky.
    * You can open the same asset in multiple windows if you want to do that for some reason.

#### Asset Files
* Pretty much everything here that refers to a *file* is true of folders, too.
* When adding files to an asset, the files are *copied*. The original files are left in place.
* To quickly focus the search field,
    * Mac: `⌘F`
    * Win: `Ctrl+F`
* The thumbnail size slider setting is shared across all asset windows, and is saved.
* File names are editable fields. Changes are saved when the field loses keyboard focus or when you press return.
* Click on a folder's thumbnail icon to expand its contents.
* Click on a file's thumbnail to open a Quick Look preview. Press spacebar or esc to close the preview.
* Click and drag on a file or folder thumbnail to quickly move a copy of that file out of Hyperzine (eg: by dragging to the Finder, or into Transmit, or other places where file drag-and-drop is supported).
* Videos in the files list will autoplay (muted).
* The leftmost button beside each file — the one that looks like a file icon — will reveal that file in the Finder.
* Click the **eye** button next to a file to use that file for the asset's thumbnail.
    * The file that is currently being used as the thumbnail will have a colorful eye button.
    * Asset thumbnails are a bit sticky — if you delete the file that was used for the asset's thumbnail, the thumbnail will be unaffected. Just pick a different image to use.
* **Known Issues**
    * Adding a new file with the same name as an existing file in an asset will overwrite the existing file.
    * Hyperzine will not display files whose names contain the following characters: `< > : ? " * | / \`
      * These are the characters that are disallowed by Windows or Mac, so you shouldn't use them in filenames.

#### Asset Metadata
* The asset name is an editable field. Changes are saved when the field loses keyboard focus or when you press return.
* It's recommend to name assets with just letters, numbers, spaces, *maybe* parentheses, and no other punctuation.
    * This will avoid certain issues, and make it easier to search for your assets.
    * Punctuation like slashes, colons, and periods are disallowed, because they're reserved for the filesystems on Mac and Windows.
* The **Add Tag** field will suggest tags based on the text you enter.
    * You can click to accept a suggestion.
    * You can also use the Up/Down arrow keys to select a suggestion and the Return key to accept it. 
    * Press the Esc key to clear and defocus the Add Tag field.
* Hover over an existing tag and then click the **X** button to remove the tag.
* You can apply the "Archived" tag to an asset as a signal to other Hyperzine users that the asset is no longer meant to be used, but is being saved for posterity.
    * This is useful for outdated versions of client projects, for instance.
    * Hyperzine will display assets tagged "Archived" with special styling, and hide the files so that they can't be used by accident.
* You can add notes to an asset.

## General
* Hyperzine will automatically update itself when new versions are published.
    * Win: When an auto update happens, shortcuts might automatically be created on the desktop and/or start menu. We have no control over this.
* Mac only: Use the menu bar to learn common keyboard shortcuts, access advanced features, and quickly submit bug reports.
* To reposition windows, click and drag in the empty space near the top of the window (in the **title bar** area).
    * Window positions will be saved. For example, if you open and position two Asset windows, then close them, the next two Asset windows you open will assume those same two positions. Design your workspace how you like, and Hyperzine will work hard to honour it.
* Hyperzine will switch between a light mode GUI and a dark mode GUI automatically to match your OS.
* Easter egg: The highlight color used for window title/tool bars, focused inputs, and other elements is pulled from LCH colorspace and will cycle whenever certain activities take place within the app.
* You can view a log of background activity
    * Mac: by selecting Window > Show Debug Log or with the `⇧⌘D` keyboard shortcut.
    * Win: with the `Ctrl+Shift+D` keyboard shortcut.
    * The title bar of the Debug Log window shows the number of background jobs currently running in the top left, and how long the jobs are taking on average.
    * In the center of the title bar you'll see a count of how many ADSRs are active. These are special background processes that have an effect over a prolonged period of time. They're cool, but you won't get to learn more about them without asking, and then I'm going to talk your ear off, so caveat emptor.
* User preferences are stored in a `Config.json` file deep inside your ~Library folder. To view this file, select File > Show Config File.
* System state is stored in `Main State.json` and `DB State.json` files next to the config file.
* **Known Issues**
    * There's not currently any way to undo changes, so if something goes wrong you'll need to use Dropbox to restore the correct state.
    * There's no menu bar on Windows.

## Changelog
Newest to oldest, grouped by version:

#### 0.5.0
* You can add notes to an asset. These notes are synced using LunchBox Sessions.
* To integrate with LunchBox Sessions, you can now set up an API Token using the Setup Assistant.
* The tag suggestion list is more helpful, and tags can now include descriptions.
* Double click the pane separator to reset it to the center.
* Some files weren't being displayed because their names contained a `,` character. This is fixed.

#### 0.4.7
* In the Asset window, you can now drag the separator between the panes to resize them. Drag all the way to the left or right edge to completely hide a pane.
* You can now click the autocomplete suggestions that appear below the Add Tag field.

#### 0.4.3 - 0.4.6
* GUI improvements and bug fixes focused mostly on Windows and general cross-platform parity.

#### 0.4.2
* Windows support (yuck)

#### 0.4.1
* Click a file's thumbnail to open a Quick Look preview. Press spacebar or esc to close the preview.

#### 0.4.0
* The Asset Files pane was revised. Thumbnails are sized differently. The leftmost "Show File in Finder" button now has an icon that looks like a file.
* Hyperzine will automatically update itself when new versions are published.

#### 0.3.0
* When viewing an asset, click the **eye** button next to a file to use that file for the asset's thumbnail.
* The file that is currently being used as the thumbnail will have a colorful eye button.
* Thumbnails are a bit sticky — if you delete the file that corresponds with the thumbnail, the thumbnail will be unaffected. Just pick a different image to use.
* Press the Esc key while editing a text field (eg: an asset's name, file name, etc) to revert your changes.
* You can limit a search term to only match against the, **ID, name tag, filename, or file extension** in an asset. To search just for assets with a file name that includes the text "backup", search for `file:backup`. To find all assets containing PNGs, search for `ext:png`.
* You can combine the above two options, somewhat. A search for `electrical ext:-ai` will find all assets related to electrical stuff, but exclude any assets with files that have an "ai" extension.
* On computers with multiple monitors, newly opened windows should appear on the monitor you would *want* them to appear on, rather than the computer's "primary" monitor.