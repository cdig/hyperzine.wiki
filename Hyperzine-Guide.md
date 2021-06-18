This guide will outline the various features of Hyperzine, with particular focus on details that might not be immediately obvious.

### General
* Use the menu bar to learn common keyboard shortcuts, access advanced features, and submit bug reports.
* To reposition windows, click and drag in the empty space near the top of the window (in the **title bar** area).

### Setup Assistant
* The first time you launch Hyperzine, the Setup Assistant window will open and guide you through initial configuration.
* You can press the Return key to proceed to the next step, or Esc to return to the previous step.
* To change the configuration again in the future, open Hyperzine > Preferences (⌘,).

### Browser Window
* You may open as many browser windows as you wish (⇧⌘N).
* Click an asset's thumbnail image to open the asset.
* When no search query is entered, assets are displayed in alphabetical order by name.
* Assets that do not have a thumbnail image are displayed with a randomly coloured **frustrated face**.
* When the **size slider** (top right) is moved all the way to the left, the browser switches to a compact display mode.
* The list of tags shown below each asset is truncated after a few rows.
* You'll notice a lot of "pop-in" when scrolling or typing quickly, where assets take a split second to appear. This is a deliberate tradeoff made to keep searching, scrolling, and resizing lightning fast by limiting the number of assets that are pre-rendered.

### Search
* The text you enter is fuzzy-matched against only the **name, tags, and files** of each asset. Other metadata, like the asset ID or file size, is not yet searchable.
* Results are ranked based on the number of times your search query matches the contents of each asset. For example, an asset whose name and 3 tags match your query will rank higher than an asset with only 2 tags that match the query.

### Asset Window
* The asset's ID and file size are shown in the **title bar**.
* Use the **tool bar** to change the size of thumbnails, search for files inside the asset, add new files, or perform common actions.
* The left pane of the asset window lists the files contained by the asset. The right pane is devoted to asset metadata.
* Videos in the files list will autoplay (muted).
* In the metadata pane, the asset name is editable. Changes are automatically saved.
* The **Add Tag** field will suggest tags based on the text you enter. Use the Up/Down arrow keys to select a suggestion, and press the Return key to confirm.
* Press the Esc key to clear and defocus the Add Tag field.
* **Known Issue**: Occasionally, tags added in quick succession won't "stick", and will need to be re-added. If you experience this issue please report it to Ivan.


### Advanced
* You can view a log of background activity by selecting Window > Show Debug Log (⇧⌘D).