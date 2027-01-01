moodle-local_sandbox
====================

Changes
-------

### Unreleased

* 2027-01-01 - Align README.md and SECURITY.md with our organization's revised documentation standards.

### v5.3-r3

* 2026-11-14 - Bugfix: Always delete the existing course synchronously before it is recreated, even if asynchronous course deletion is enabled on the site, as the existing course would otherwise only be marked for deletion and would still exist next to the recreated course with the same shortname.
* 2026-11-14 - Improvement: Send the notifications to the admins through the Message API with the new 'Sandbox course restore notifications' message provider instead of sending them directly by email, so that the recipients can route or mute them in their notification preferences.
* 2026-11-12 - Cleanup: Remove the unused list of legacy course backup files from the 2018020902 upgrade step and detect course backup files there by the .mbz extension at the end of the filename instead of a search anywhere in the filename.

### v5.3-r2

* 2026-10-31 - Tests: Implement the Behat scenarios for all settings which were commented out so far, using a new Behat step which backs up the current course content to the sandbox course backup filearea on the fly.
* 2026-10-31 - Improvement: Return the result of sending the notification mails from local_sandbox_inform_admin() instead of returning nothing on its success path.
* 2026-10-31 - Improvement: Move the restore controller class from the legacy class name local_sandbox_restore_controller to the namespaced class name local_sandbox\restore_controller.
* 2026-10-31 - Bugfix: Detect course backup files by a case-insensitive check of the .mbz extension at the end of the filename instead of a case-sensitive search anywhere in the filename, which silently ignored course backup files with an uppercase extension like COURSE.MBZ.
* 2026-10-31 - Bugfix: Shift the course end date by the same offset as the course start date if the 'Adjust course start date' setting is enabled instead of keeping the course end date from the course backup file which might be before the new course start date.
* 2026-10-31 - Improvement: Roll back an unfinished database transaction if the course restore throws an exception, before the next course backup file is processed.
* 2026-10-31 - Improvement: Close the restore log file if the course backup file is not in the Moodle 2 backup format.
* 2026-10-31 - Bugfix: Skip the course backup file and inform the admin if the restore prechecks report errors instead of restoring the course anyway.
* 2026-10-31 - Bugfix: Skip the course backup file and inform the admin if the course restore throws an exception instead of aborting the whole scheduled task run.
* 2026-10-31 - Improvement: Print restore precheck warnings to the scheduled task log.
* 2026-10-31 - Improvement: Destroy the restore controller after each restore.
* 2026-10-31 - Bugfix: Skip the course backup file and inform the admin if the course backup file is not in the Moodle 2 backup format instead of aborting the whole scheduled task run.
* 2026-10-31 - Bugfix: Fix the misspelled language string identifier in the cron log message for failed course database updates.
* 2026-10-31 - Bugfix: Show the course shortname instead of a placeholder in the cron log message for failed unzipping of course backup files.
* 2026-10-31 - Bugfix: Fire the course_updated event instead of the course_created event after the restore if the "Keep course ID" setting is enabled.
* 2026-10-31 - Tests: Add PHPUnit tests for the restore courses scheduled task.
* 2026-10-31 - Documentation: Document the inherited core restore controller code, the used core restore APIs and the PHPUnit tests in UPGRADE.md.
* 2026-10-31 - Documentation: Fix the default state of the scheduled task in the 'Scheduled Tasks' section of README.md.

### v5.3-r1

* 2026-10-05 - Prepare compatibility for Moodle 5.3.

### v5.2-r1

* 2026-04-20 - Prepare compatibility for Moodle 5.2.

### v5.1-r2

* 2026-02-07 - Bugfix: Take restore settings from plugin settings and backup file instead of course restore settings, resolves #8.

### v5.1-r1

* 2025-10-26 - Prepare compatibility for Moodle 5.1.

### v5.0-r3

* 2025-10-15 - Make codechecker happy again
* 2025-10-15 - Tests: Switch Github actions workflows to reusable workflows by Moodle an Hochschulen e.V.

### v5.0-r2

* 2025-05-29 - Feature: Add admin setting to control if the course fullname should be reset as well or not, resolves #6
* 2025-05-29 - Improvement: Print restore precheck errors to the scheduled task log, resolves #9
* 2025-05-29 - Bugfix: Backup directory path was incorrect if CFG->backuptempdir is set, resolves #14.

### v5.0-r1

* 2025-04-14 - Prepare compatibility for Moodle 5.0.

### v4.5-r1

* 2024-10-14 - Upgrade: Adopt changes from MDL-82183 and use new \core\output\html_writer
* 2024-10-14 - Upgrade: Adopt changes from MDL-81960 and use new \core\url class
* 2024-10-14 - Upgrade: Adopt changes from MDL-81031 and use new \core\user class.
* 2024-10-07 - Prepare compatibility for Moodle 4.5.

### v4.4-r1

* 2024-08-24 - Development: Rename master branch to main, please update your clones.
* 2024-08-22 - Upgrade: Make the scheduled task non-blocking as this has been deprecated in Moodle core.
* 2024-08-22 - Upgrade: Replace deprecated Behat steps and fix a Behat scenario which broke on 4.4.
* 2024-08-20 - Prepare compatibility for Moodle 4.4.

### v4.3-r2

* 2024-08-19 - Fix a behat test which broke recently
* 2024-08-11 - Add section for scheduled tasks to README
* 2024-08-11 - Updated Moodle Plugin CI to latest upstream recommendations

### v4.3-r1

* 2023-10-20 - Prepare compatibility for Moodle 4.3.

### v4.2-r1

* 2023-09-01 - Prepare compatibility for Moodle 4.2.

### v4.1-r2

* 2023-10-14 - Add automated release to moodle.org/plugins
* 2023-10-14 - Make codechecker happy again
* 2023-10-10 - Updated Moodle Plugin CI to latest upstream recommendations
* 2023-04-30 - Tests: Updated Moodle Plugin CI to use PHP 8.1 and Postgres 13 from Moodle 4.1 on.

### v4.1-r1

* 2023-01-21 - Prepare compatibility for Moodle 4.1.
* 2023-03-11 - Make codechecker happy again
* 2022-11-28 - Updated Moodle Plugin CI to latest upstream recommendations

### v4.0-r1

* 2022-07-12 - Fix Behat tests which broke with Moodle 4.0
* 2022-07-12 - Prepare compatibility for Moodle 4.0.

### v3.11-r3

* 2022-07-10 - Add Visual checks section to UPGRADE.md
* 2022-07-10 - Add Capabilities section to README.md

### v3.11-r2

* 2022-06-26 - Make codechecker happy again
* 2022-06-26 - Updated Moodle Plugin CI to latest upstream recommendations
* 2022-06-26 - Add UPGRADE.md as internal upgrade documentation
* 2022-06-26 - Update maintainers and copyrights in README.md.

### v3.11-r1

* 2021-10-26 - Prepare compatibility for Moodle 3.11

### v3.10-r2

* 2021-10-07 - Fix a faulty Behat test
* 2021-02-05 - Move Moodle Plugin CI from Travis CI to Github actions

### v3.10-r1

* 2021-01-09 - Prepare compatibility for Moodle 3.10.
* 2021-01-06 - Change in Moodle release support:
               For the time being, this plugin is maintained for the most recent LTS release of Moodle as well as the most recent major release of Moodle.
               Bugfixes are backported to the LTS release. However, new features and improvements are not necessarily backported to the LTS release.
* 2021-01-06 - Improvement: Declare which major stable version of Moodle this plugin supports (see MDL-59562 for details).

### v3.9-r1

* 2020-08-31 - Replaced deprecated function generate_uuid().
* 2020-08-31 - Prepare compatibility for Moodle 3.9.
* 2020-02-17 - Added behat tests.

### v3.8-r1

* 2020-02-13 - Prepare compatibility for Moodle 3.8.

### v3.7-r1

* 2019-08-08 - Prepare compatibility for Moodle 3.7.

### v3.6-r1

* 2019-01-25 - Check compatibility for Moodle 3.6, no functionality change.

### v3.5-r2

* 2019-01-24 - Fixed a bug that could lead to failed tasks when backup did not contain a selected option.
* 2018-12-05 - Changed travis.yml due to upstream changes.
* 2018-07-23 - Remove deprecated strings file as the strings were fully depreated before.

### v3.5-r1

* 2018-05-30 - Check compatibility for Moodle 3.5, no functionality change.

### v3.4-r4

* 2018-05-16 - Implement Privacy API.

### v3.4-r3

* 2018-04-25 - Add dedicated restore settings for restoring sandbox courses.
* 2018-02-09 - Add deprecated.txt for strings which have been removed in v3.4-r2

### v3.4-r2

* 2018-02-09 - Add a new filearea to save the course backup files within Moodle - Please read the "Upgrading from previous versions" section in README.md; Credits to Andrew Hancox.
* 2018-02-09 - Feature: Keep course id on course restore; Credits to joelschmid91.

### v3.4-r1

* 2018-02-08 - Check compatibility for Moodle 3.4, no functionality change.

### v3.3-r1

* 2017-12-12 - Check compatibility for Moodle 3.3, no functionality change.
* 2017-12-05 - Added Workaround to travis.yml for fixing Behat tests with TravisCI.
* 2017-11-08 - Updated travis.yml to use newer node version for fixing TravisCI error.

### v3.2-r3

* 2017-05-29 - Add Travis CI support

### v3.2-r2

* 2017-05-05 - Improve README.md

### v3.2-r1

* 2017-01-17 - Check compatibility for Moodle 3.2, no functionality change
* 2017-01-12 - Move Changelog from README.md to CHANGES.md

### v3.1-r2

* 2016-07-21 - Move the plugin's settings page to Site Administration -> Courses because this is where it logically belongs to

### v3.1-r1

* 2016-07-19 - Check compatibility for Moodle 3.1, no functionality change

### Changes before v3.1

* 2016-02-10 - Change plugin version and release scheme to the scheme promoted by moodle.org, no functionality change
* 2016-01-01 - Remove reference to pre-Moodle 2.7 execution time configuration in language pack and README
* 2016-01-01 - Remove the "Secure path configuration in Moodle 2.5+" section from README file since the underlying problem is solved in Moodle core
* 2016-01-01 - Check compatibility for Moodle 3.0, no functionality change
* 2015-08-21 - Add missing event description to language pack
* 2015-08-21 - Add "Method of operation" section to README file
* 2015-08-18 - Check compatibility for Moodle 2.9, no functionality change
* 2015-01-29 - Check compatibility for Moodle 2.8, no functionality change
* 2014-11-24 - Support new backup format ($CFG->enabletgzbackups), Credits to Dimitri Vorona
* 2014-10-13 - Support new events API
* 2014-10-13 - Bugfix: Sandbox sometimes couldn't finish the scheduled task due to a coding error
* 2014-09-16 - Bugfix: Sandbox didn't restore courses when option to set the course start date to today was set to on
* 2014-09-16 - Fix typo in english language pack
* 2014-09-16 - Update README file
* 2014-08-29 - Update README file
* 2014-08-25 - Support new task API, remove legacy cron functions - Existing execution time settings have _not_ been migrated to the scheduled tasks system. The plugin's scheduled task is disabled after the upgrade and the execution time is set to the plugin's default value, please check Moodle's scheduled task settings to configure and reenable the plugin according to your needs
* 2014-06-30 - Add plugin's name as prefix to function names
* 2014-06-30 - Support new logging API, remove legacy logging
* 2014-06-30 - Check compatibility for Moodle 2.7, no functionality change
* 2014-01-31 - Check compatibility for Moodle 2.6, no functionality change
* 2013-07-30 - Transfer Github repository from github.com/abias/... to github.com/moodleuulm/...; Please update your Git paths if necessary
* 2013-07-30 - Check compatibility for Moodle 2.5, fixed a timezone flaw which caused sandbox to run at the wrong hour when system timezone was not GMT
* 2013-04-23 - Check if we need to specify log events
* 2013-03-18 - Small code optimization, Code cleanup according to moodle codechecker
* 2013-02-19 - German language has been integrated into AMOS and was removed from this plugin. Please update your language packs with http://YOURMOODLEURL/admin/tool/langimport/index.php after installing this plugin version
* 2013-02-18 - Check compatibility for Moodle 2.4, fix language string names to comply with language string name convention
* 2013-01-21 - Bugfix: Fix flaw in german language pack
* 2013-01-08 - Initial version
