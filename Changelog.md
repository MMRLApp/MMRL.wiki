<img src="https://dergoogler.com/mmrl/assets/MMRL-Cover.png"/>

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
