## I/O

- `binary` — If set for a file, file browser will open it with external program when double clicked. Mainly makes sense when targetting specific globs.
- `encoding` — Set to the file’s encoding. This will be used during save but is also fallback during load (when file is not UTF-8). Load encodinng heuristic is likely going to change. The value for the encoding must be one of the libiconv codes (e.g., for "Windows - Western", use "CP1252").
- `fileType` — The file type given as scope, e.g. text.plain.
- `useBOM` — Used during save to add BOM (for those who insist on putting BOMs in their UTF-8 files).
- `lineEndings` — Used during save to specify the line endings to use, value should be "\n" or "\r\n".
- `atomicSave` - See below for possible values and explaination.
- `disableExtendedAttributes` - Disable extended attributes when saving files.


## Display

- `showInvisibles` — Sets the initial value. Can also be changed via View menu.
- `softTabs`, `tabSize`
- `spellChecking`, `spellingLanguage` — Enable/disable spelling and set language. (See below for `spellingLanguage` values.)


## Projects

- `projectDirectory` — the project directory, generally set to $CWD in a .tm_properties file at the root of the project. This affects `TM_PROJECT_DIRECTORY` and default folder for ⇧⌘F.
- `windowTitle` — override the window title. The default is `$TM_DISPLAYNAME` but could e.g. be changed to `$TM_FILEPATH`. Should add a `$TM_SCM_BRANCH`.
- `excludeSCMDeleted` - Set to `true` to hide the “ghost” items that appear after deleting a file on disk which is still tracked by your version control system.
- `tabTitle` - Set the title of tabs (defaults to $TM_DISPLAYNAME)


## Other

- `scopeAttributes` — The value is added to the scope of the current file.


## File Filtering Keys

These are all globs and perhaps a bit arcane.

The file browser, if it has a file, checks that file against the first key with a value in this order: `excludeFilesInBrowser`, `excludeInBrowser`, `excludeFiles`, `exclude`. If neither match, it then does the same with include keys, and if one match, it is included. Directories work the same, except using the `Directories`

- `InFileChooser` is "Go → Go To File… ⌘T"
- `InBrowser` is the sidebar.
- `InFolderSearch` is "Edit → Find → Find in Project ⇧⌘F"

The default include key is * (so no hidden files, although see the default `.tm_properties` which include `.htaccess` and `.tm_properties`). The default exclude key is the empty string (nothing matches).

##### Exclude Keys

- `exclude`
- `excludeFiles`
- `excludeDirectories`
- `excludeInBrowser`
- `excludeInFolderSearch`
- `excludeInFileChooser`
- `excludeFilesInBrowser`
- `excludeDirectoriesInBrowser`

##### Include Keys

- `include`
- `includeFiles`
- `includeDirectories`
- `includeInBrowser`
- `includeInFileChooser`
- `includeFilesInBrowser`
- `includeDirectoriesInBrowser`
- `includeFilesInFileChooser`

----

### `spellingLanguage` Values

These values depend on which dictionaries you have installed so not all may be available. (You can see a list of what is available from the Edit → Spelling menu.)

en → English  
en_AU → English (Australia)  
en_GB → English (United Kingdom)  
en_CA → English (Canada)  
da → Danish  
fr → French  
de → German  
es → Spanish  
it → Italian  
pt → Portuguese  
pt_BR → Portuguese (Brazil)  
nl → Dutch  
sv → Swedish  
ru → Russian  
pl_PL → Polish (Poland)

----

### Atomic Saving - `atomicSave` Values

TextMate has been using `exchangedata` for atomic saving. This API allows writing an updated file to a new location and then swap the data part atomically with the old file’s. This ensures that the saved file is never in a partially written state, it preserves all file metadata (of which there is a lot), it preserves the file’s inode, so any potential hardlinks are not broken, etc.

Unfortunately APFS, the new default file system for macOS, does not support `exchangedata`.

TextMate falls back on `rename` when `exchangedata` is unavailable.

This require that all metadata of the old file be copied to the new one, but there is no way to preserve the inode, so hardlinks will break, furthermore, as this is effectively a completely new file, the date of its parent diretory will be updated. Some software will monitor directories for new files and do a rescan each time the directory is updated, which previously would only be when files were created or deleted, but now each save may also trigger such rescan.

For this reason, there is a new setting to control when and how TextMate should use atomic saving. It can be controlled by setting `atomicSave` in `.tm_properties` to one of the following values:

- `always`: Using `NSFileManager` API (so no inode preservation even on HFS+).
- `externalVolumes`: Disable atomic saving only for internal disks.
- `remoteVolumes`: This is the default, uses atomic saving only for remote drives (e.g. network mounts).
- `never`: Never use atomic saving.
- `legacy`: This will use `exchangedata` when available and fallback on `rename`. This option will be removed in the future.