Changelog
=========

1.3.0 (Unreleased)
--------------------
- Fix: The time picker registers its source in `init()`, as the Vue runtime of the core 1.20 is an ES module (humhub/humhub#8878)
- Fix: The participant picker applies the user visibility rules of the core, e.g. "Invisible" users are hidden (humhub/humhub#8811)
- Enh: Sizes in rem and the text styles of the core 1.20 (humhub/humhub#8777)
- Enh: Colour tokens of the core 1.20 instead of the deprecated ones (humhub/humhub#8707)
- Enh: Compatibility with the core picker that replaces Select2 (humhub/humhub#8677)
- Enh: Compatibility with the notification API of the core 1.20 (humhub/humhub#8576)
- Enh: Tabler icons, new namespaces of `Icon`, `DatePicker`, `BasePicker` and stream classes, content menu entries as `MenuLink`
- Enh #50: Redacted messages of the invite and everyone-voted notifications ("Hide content" privacy mode)
- Fix: Update acceptance test selectors for compatibility with Symfony CSS Selector 7.4.26

1.2.2 (November 4, 2026)
------------------------
- Fix #46: Fix "Using null as an array offset" deprecation in votes_row.php (PHP 8.5)
- Fix #47: Disable already selected days in the day picker and reject duplicated days
- Fix #48: Create permission check; Voting limited to participants of open meetings; Escaped notifications; Close/Reopen via POST; Invite notifications; 500 errors

1.2.1 (July 8, 2026)
--------------------
- Fix: Make m250121_092111_initial migration resilient when module is not bootstrapped
- Enh #45: Add aria-label attribute for icon-only buttons

1.2.0 (June 5, 2026)
--------------------
- Enh #36: Update for HumHub 1.19

1.1.5 (July 8, 2026)
--------------------
- Fix: Make m250121_092111_initial migration resilient when module is not bootstrapped

1.1.4 (May 15, 2026)
--------------------
- Enh #43: UI/UX improvements
- Fix #44: Yii2 2.0.55 compatibility

1.1.3 (February 24, 2026)
-------------------------
- Fix #33: Show scroll buttons only when necessary
- Fix #40 Add/delete buttons title

1.1.2 (October 29, 2025)
------------------------
- Fix #31: Fix deprecated `humhub\helpers\Url`

1.1.1 (October 29, 2025)
------------------------
- Enh #27: Improved Module Test GitHub Actions
- Enh #28: Implemented `module-coding-standards`

1.1.0 (August 27, 2025)
-----------------------
- Enh #24: Migration to Bootstrap 5 for HumHub 1.18
- Fix: Layout issues
- Enh: 12-hour vs. 24-hour Time Format & Language
- Enh: Removed `composer.json`
- Enh: Removed unnecessary `controllers/rest` directory

1.0.0 (March 6, 2025)
---------------------
Initial release