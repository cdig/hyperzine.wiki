This is an overview of Hyperzine's features, plus general tips, tricks, and advice.

To catch up on recent activity, jump down to the [changelog](#changelog).

## Setup Assistant
The first time you launch Hyperzine, the Setup Assistant will guide you through initial configuration.
* You can press the Return key to proceed to the next step, or Esc to return to the previous step.
* The **Local Name** field only allows letters, numbers, and spaces to be entered.
* To change the configuration again in the future, open Hyperzine > Preferences (⌘,).
* There's an easter egg if you're somehow able to trick Hyperzine into scanning a folder that doesn't exist. Good luck :)

## Browser Window
Use the Browser window to rapidly explore our library of assets, and make quick changes.
* You may open as many browser windows as you wish (⇧⌘N).
* Click an asset's thumbnail image to open the asset.
* The asset name is an editable field. Changes are saved when the name field loses keyboard focus or when you press return. Press Esc to revert your changes.
* Clicking a tag under an asset adds that tag to the search query.
* When no search query is entered, assets are displayed in alphabetical order by name.
* Assets that do not have a manually set thumbnail image will automatically use the first appropriate file. If there are no files appropriate for use as a thumbnail, the asset will be displayed with a randomized **frustrated face**.
* When the **size slider** (top right) is moved all the way to the left, the browser switches to a compact display mode.
* The size slider setting is shared across all browser windows, and is saved.
* **Known Issue:** Asset thumbnails can't be scaled larger than their natural size, so when the size slider is moved over to the right, some asset thumbnails will be comically small because that's just how big those thumbnail images happen to be. Blame old Hyperzine.
* The list of tags shown below each asset is truncated after a few rows.
* You'll notice a lot of "pop-in" when scrolling or typing quickly, where assets take a split second to appear. This is a deliberate tradeoff made to keep searching, scrolling, and resizing lightning fast by limiting the number of assets that are pre-rendered.

#### Browser Search
* Press ⌘F to quickly focus the search field.
* Each individual word in your search query is fuzzy-matched against the **ID, name, tags, and file names** in each asset. Other metadata is not considered.
* The order of words in your search query doesn't matter.
* Every individual word in your search query must be present in an asset, or it won't be included in the search results. No partial matches.
* You can put a minus sign (-) in front of a word to exclude any assets that fuzzy-match that word.
* You can limit a search term to only match against the name, id, tag, filename, or file extension in an asset. To search just for assets with a file name that includes the text "backup", search for `file:backup`. To find all assets containing PNGs, search for `ext:png`.
* You can combine the above two options, somewhat. A search for `electrical ext:-ai` will find all assets related to electrical stuff, but exclude any assets with files that an "ai" extension.
* Dashes and underscores are usually treated as spaces (except for words excluded with (-)), and most other punctuation is ignored.
* The search algorithm is tuned to minimize false negatives (stuff you wanted but didn't get) at the cost of more false positives (stuff you got but didn't want).
* Results are ranked based on the number of times the individual words of your search query match the contents of each asset. For example, an asset whose name and 3 tags match various words in your query will rank higher than an asset with only 2 tags that match words in the query. When multiple assets have the same result ranking, they are then sorted alphabetically.

## Asset Window
The Asset window gives you advanced control over the content and metadata of an individual asset in the library.
* The asset's ID and approximate file size are shown in the **title bar**.
* Use the **tool bar** to change the size of thumbnails, search for files inside the asset, or perform common actions.
* To delete files or the entire asset, you must press and hold on the delete button.
* The left pane of the asset window lists the files contained by the asset. The right pane is devoted to asset metadata.
* When searching files, the text you enter is directly matched against the file name. There's no advanced fuzzy-searching like in the Browser window (yet).
* You can open the same asset in multiple windows if you want to do that for some reason.
* **Known Issues:** Searching for files is kinda wonky. It won't show files that are in nested folders. Sometimes the sort order can get screwed up.

#### Asset Files
* Press ⌘F to quickly focus the search field.
* File names are editable fields. Changes are saved when the field loses keyboard focus or when you press return.
* When adding files to an asset, the files are *copied*. The original files are left in place.
* Adding a new file with the same name as an existing file in an asset will overwrite the existing file.
* Everything here that refers to a *file* is true of folders, too.
* Click on a folder's thumbnail icon to expand its contents.
* Videos in the files list will autoplay (muted).
* The **Up Arrow** button beside each file will reveal that file in the Finder.
* Click and drag on a file or folder thumbnail to quickly move a copy of that file out of Hyperzine (eg: by dragging to the Finder, or into Transmit, or other places where file drag-and-drop is supported).
* The thumbnail size slider setting is shared across all asset windows, and is saved.
* Click the eye icon next to a file to use that file for the asset's thumbnail.
* The file that is currently being used as the thumbnail will have a colorful eye icon.
* Thumbnails are a bit sticky — if you delete the file that corresponds with the thumbnail, the thumbnail will be unaffected. Just pick a different image to use.


#### Asset Metadata
* The asset name is an editable field. Changes are saved immediately as you type.
* It's recommend to name assets with just letters and numbers, *maybe* parentheses, and no other punctuation. This will avoid certain issues, and make it easier to search for your assets.
* The **Add Tag** field will suggest tags based on the text you enter. Use the Up/Down arrow keys to select a suggestion, and press the Return key to confirm.
* Press the Esc key to clear and defocus the Add Tag field.
* Hover over an existing tag and then click the **X** box to remove the tag.
* **Known Issue**: Occasionally, tags added or removed in quick succession won't "stick", and will need to be added/removed again. If you experience this issue please report it to Ivan.
* You can apply the "Archived" tag to an asset as a signal to other Hyperzine users that the asset is no longer meant to be used, but is being saved for posterity. This is useful for outdated versions of client projects, for instance. Hyperzine will display assets tagged "Archived" with special styling, and hide the files so that they can't be used by accident.

## General
* Use the menu bar to learn common keyboard shortcuts, access advanced features, and quickly submit bug reports.
* To reposition windows, click and drag in the empty space near the top of the window (in the **title bar** area).
* Window positions will be saved. For example, if you open and position two Browser windows, then close them, the next two Browser windows you open will assume the same positions as the windows you closed.
* Hyperzine will switch between a light mode GUI and a dark mode GUI automatically to match your OS.
* New Hyperzine uses the same dropbox format as old Hyperzine, so changes made in one will be visible in the other.
* There's not currently any way to undo changes, so if something goes wrong you'll need to use Dropbox to restore the correct state.
* You can view a log of background activity by selecting Window > Show Debug Log (⇧⌘D).
* User preferences are stored in a `Config.json` file deep inside your ~Library folder. To view this file, select File > Show Config File.
* System state is stored in a `Main State.json` file next to the config file.
* To request new features, please use this doc: [Wouldn't it be great if Hyperzine...](https://docs.google.com/document/d/1U1t5ws2_DjsdBBRG5bPBsRgXeyZvx7GDxpZ8oTvNvPc/edit)
* To file bug reports, please [create an issue](https://github.com/cdig/hyperzine/issues)

## Changelog
Newest to oldest, grouped by version:

#### 0.3.0
* When viewing an asset, click the eye icon next to a file to use that file for the asset's thumbnail.
* The file that is currently being used as the thumbnail will have a colorful eye icon.
* Thumbnails are a bit sticky — if you delete the file that corresponds with the thumbnail, the thumbnail will be unaffected. Just pick a different image to use.
* Press the Esc key while editing a text field (eg: an asset's name, file name, etc) to revert your changes.
* You can limit a search term to only match against the name, id, tag, filename, or file extension in an asset. To search just for assets with a file name that includes the text "backup", search for `file:backup`. To find all assets containing PNGs, search for `ext:png`.
* You can combine the above two options, somewhat. A search for `electrical ext:-ai` will find all assets related to electrical stuff, but exclude any assets with files that an "ai" extension.
* The search algorithm is slightly smarter.

#### 0.2.1
* Clicking a tag under an asset adds that tag to the search query.