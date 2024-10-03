<!-- Translators -->
[@reindex-ot]: https://github.com/reindex-ot

## 4.25.33

- Moved provider info to about
- Using custom tabs to open link
- Some fixes

> Weblate? No. I don't fuck around with their setup nor having interest for it.

## 4.25.32

- Updated strings
- Added back old repo list. You can choose between detailed and compact
- Added reboot protection (enabled by default)
- Added changelog to settings
- Added option to turn on text wrap
- Organized settings tab

## 4.24.32

> [!IMPORTANT]
> Users that used the dev build may have to uninstall the app due to version code changes

This is a huge update and introduces major version 4! This version is based on MRepo with all repos features that MMRL V3 has.

Sadly there are features that have to go... listed below

1. ModConf get's removed in this version because MMRL is now written in Kotlin. There is currently no good way to implant a feature like that in Kotlin.
2. ModFS get's removed because there is no good reason to implant it too here.
3. ModConf Standalone _(see 1.)_

**But we're enchanted this MRepo fork version to support all of the [GR Repo Format](https://github.com/Googlers-Repo/magisk-modules-repo-util) features**

- Added proper null handlers for some properties
- Added support the `root` property to set a required root version for a module
- Added `readme` support to module pages
- Added support for `features` to display what a module can do _(service, post_mount etc)_
- Added support for `note` to give developers a option to display important informations
- Reworked the main repository screen, it displays now as cards
- Added support for `cover`
- Added options to hide verified icons, Anti-Features, covers etc
- Added support for `categories`
- Added support for `track.antifeatures`
- Added support for repo config like `website`, `donate`, `submission`, `support` properties



Looking for older changelog? [Click here](https://github.com/DerGoogler/MMRL/wiki/Changelog-(Old)).