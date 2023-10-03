<img src="https://mmrl.dergoogler.com/assets/MMRL-Cover.png"/>

Check out the [releases](https://github.com/DerGoogler/MMRL/releases) page to stay up to date with MMRL

# 1.7.5

- Fixed a bug were the app is trying to grain monet colors on non-Android 12 roms
- Some terminal improvements

# 1.7.4

<h4><strong>IF YOU FACE A "We're it a brick", PLEASE OPEN SETTINGS AND DELETE YOUR LOCAL REPOS.</strong></h4>

- **Initial explore installer ([MMRL Install Tools](https://github.com/Googlers-Repo/mmrl_install_tools) required)**
- Added more filters to explore
- Migrated to new Repo API, also dropping support for FoxMMM (AMM)
- The installer should not deadlock anymore
- Added a playground for configure page in modules

## Notes

- Filters for installed modules will come in future update.
- **The explore installer may be unstable and varies by device or rom**
- Avoid installing big modules such as `GCC` and `code-server`, it may crashes the app

# 1.7.3

*Nothing provided*

# 1.7.1

- ModConf improvements
- Added a About activity
- Added a build date
- "Last update" includes now hour and minutes

# 1.7.0

Introduce **ModConf** the tool which can change MMRLs module system, allowing users with the know-how to change specific paths.

- Introduced ModConf
- Performance fixes
- Splitting MMRL app into their architecture's 
- Others

# 1.6.5

<img height="500" src="https://github.com/DerGoogler/MMRL/assets/54764558/e46614a8-f058-4807-99ed-6c732506593e"/>

Allowing installation with Magisk and KernelSU CLI and a new way to detect Magisk and KernelSU with the same logic. We've avoided the Shell method to prevent performance issues, creating subprocesses etc.

- Performance improvements
- Fixed [#33](https://github.com/DerGoogler/MMRL/issues/33). MMRL can handle now it's disable system
- Fixed [#32](https://github.com/DerGoogler/MMRL/issues/32). MMRL doesn't detects the root manager via regex anymore instead it uses native call to determine which root solution is installed.
- Started using new API (https://api.mmrl.dergoogler.com/mmar.json), other will result in a crash
- KernelSU can now use the experimental local installer
- Reworked filter dialog
- Others

## Notes

If you get an crash while opening your local repositories, don't worry. Simply open settings from there and clear your local repositories.

# 1.6.4

- Added filters in explore tab
- Fixed DAPI preview crash
- Other minor fixes

# 1.6.3

- Users are now able to copy the content of code boxes
- Improved the updating date of modules
- Fixed the module covers
- Access MMRL in browser hides now the tabs 
- Repos getting validated before going added
- ~Added account creation for creator~
  - ~Added profiles~
- UI design changes and improvements
- Reworked the way you view modules
- Removed ability to disable module covers
- Added KernelSU support
- Modules can now configured

## Note

- The update removes the option to disable the cover from any module
- There maybe dark mode bugs, it hard to manage multiple themes
- Comments on modules may be unavailable
- ~Module install has been disabled due to the new KernelSU support~
   - Only for KernelSU users 

# 1.6.2

- Fixed Description API overflow
- Added a check for low quality modules
- Some D-API improvements

# 1.6.1

- Added comments to modules (can also disabled via your `module.prop` file)
- Added an Activity to view the module specs
- Update NoRootActivity
- Updated translations
- Modules can now shared
- Better support for large screens
- Added Eruda console

## Note

With the 1.6.1 update we're removing the option to download modules from the card. You'll have to open the module's readme to download the module.

### Why?

There is a reason why module developers providing a readme for their module, you should read it and then download it.

## Highlights

### New Description API editor

Allows you preview description before you release it to MMRL!

> Shows the new "No icon trick"

![image](https://github.com/DerGoogler/MMRL/assets/54764558/df9ff8fa-3a09-4bb7-86a0-72932c6d4e9b)


# 1.6.0 (Beta)

- Complete redesign
- Intoduce custom repos
- Using an pagination tp handle larger lists
- **<open page="request" title="Description API" url="https://raw.githubusercontent.com/wiki/DerGoogler/MMRL/Description-API.md">Description API</open>** has been changed. Some components may be removed or not available.
- Some settings has been removed
- Added options to change the accent color
- Improved dark mode
- Improved search

# 1.4.1

- Fix white statusbar
- Design improvements
- Added option to move the navigation bar to the bottom (only Android)
- Added component to make the view better on large screens
- Markdown `<checkicon>` and `<dangericon>` are now `<checkmark>` and `<dangermark>`
- Some parts has been migrated to react-onsenuix
- App gets rendered over `googlers-tools` `dom.render(...args)`
- New translations added
- Added Repo Generator
- Added support for large screens
