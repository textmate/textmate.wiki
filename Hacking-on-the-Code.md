The following is a quick list of issues that should be doable without too much familiarity with the codebase and which do not require “design discussions” per se (in random order):

* The `BundlesPreferences.mm` source is currently using the `BundlesManager` singleton as storage for its progress strings. It should instead use a local dictionary or similar for this.
* Our key equivalent string format should support symbolic names from `NSEvent.h` (like Apple do). This could likely be handled in `ns::normalize_event_string` though it might also be nice to use the symbolic names when generating event strings (which are stored in bundle items).
* Find Window: The ancestor folders in the search result headers should be clickable as a shortcut to change the search folder.
* Find Window: The search and replace text fields should be `NSComboBox` instances and `OakPasteboardSelector` should be retired. The only advantage that this class has (over the regular history menu) is that the user can delete items from the list.
* File Browser: Support for tags instead of just one label color.
* When pressing a key equivalent that triggers a bundle item the _Bundles_ menu should flash. [Relevant code](https://github.com/textmate/textmate/blob/7e01d3d153231e58020dad82ccdb52e23a081c83/Applications/TextMate/src/OakMainMenu.mm#L71).
* Our implementation of `- moveSelectedRowByOffset:extendingSelection:` does not correctly extend the selection. Try e.g. shift page up/down in a dialog that uses this code. This is because it only adds a single index to the selection, rather than a range. I don’t think we can replicate proper behavior because we do not know where the search is anchored, but we can definitely do better than now.
* If the user sets a file type for a document we should disable the first line sniffing. [Relevant code](https://github.com/textmate/textmate/blob/7e01d3d153231e58020dad82ccdb52e23a081c83/Frameworks/document/src/OakDocument.mm#L1036).
* The dialog shown via _Show Find History_ should support multi-select. When multiple items are selected, we should search for any of the items, similar to how using ⌘E with multiple selections puts a regex on the find clipboard. In this case though, we need to handle the search options for each item (ignore case and regex).
* Let option-clicking a tab be the same as option-clicking its close button (which changes it to “Close Other”).
* Find Window: When searching a non-open file and the encoding is not valid UTF-8 we should show this in the header row. Possibly also when it is not `LF`-delimited. [Relevant code](https://github.com/textmate/textmate/blob/7e01d3d153231e58020dad82ccdb52e23a081c83/Frameworks/document/src/OakDocument.mm#L1189) though this one probably requires a bit of refactoring.
* When holding down F2 or F3 (which is _Jump to Next Mark / Bookmark_) then we should show a menu of all candidates.
* Our handling of `kSelectionExtendToWordOrTypingPair` does not account for identical typing pairs (like quotes). This could likely be done by looking if left/right of the typing pair is whitespace, and/or which side of the typing pair has the “deepest” scope (similar to _Select Scope_).
* File Browser: When renaming an item with hidden extension but using escape to abort the rename, the row value is not updated to show the display name (without extension).
* There is a `volume::settings` that reads from user defaults. This should be changed to use the `settings_t` system (i.e. `.tm_properties`), ideally with “migration code” for anyone who has disabled extended attributes for a volume.
* Improve visualization of search results in the HTML output windows (presumably `NSTextFinder` can be used for this).
* Ability to “star” clipboard items. This would be a per-item property. The star would be set/unset in the clipboard history window where there is already a (disabled) source called “Starred”. Setting/unsetting the star would be done by clicking a per-row ★ or ☆.

An older item (still somewhat relevant):

12. **Implement `OakTabTriggerImage`**
	
	This should be an `NSImage` subclass which simply renders a tab trigger. It would be used in the menus and bundle item selector (and probably, also bundle editor). 
	
	Making it an `NSImage` subclass should allow embedding it in attributed strings. This is what we use for the menu items, since it isn’t really possible to augment menu rendering in Cocoa. (The only workaround is to replace the full item with a custom view.) 
	
	For how to do this, check out the implementation of [`OakFileIconImage.mm`][].

[`OakFileIconImage.mm`]: https://github.com/textmate/textmate/blob/master/Frameworks/OakAppKit/src/OakFileIconImage.mm
