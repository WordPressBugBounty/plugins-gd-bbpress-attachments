=== forumAttachments for bbPress ===
Contributors: GDragoN, freemius
Donate link: https://www.dev4press.com/plugins/gd-bbpress-attachments/
Stable tag: 5.1
Tags: dev4press, bbpress, attachments, upload, limit
Requires at least: 6.6
Requires PHP: 8.0
Tested up to: 7.2
License: GPLv3 or later
License URI: https://www.gnu.org/licenses/gpl-3.0.html

Implement attachment upload to the topics and replies in bbPress plugin through a media library and add additional forum-based controls.

== Description ==
`forumAttachments for bbPress` (AKA: GD bbPress Attachments) is an easy-to-use plugin for WordPress and bbPress for implementing file upload for bbPress Forums topics and replies. You can control file sizes from the main plugin settings panel, or you can change some attachment settings for each forum individually. Currently, included features:

* Attachments are handled through the WordPress media library.
* Limit the number of files to upload at once.
* Embed a list of attached files into topics and replies.
* Attachment icon in the topic list for topics with attachments.
* Attachments icons for file types in the attachment list.
* Option to control if visitors can see a list of attachments.
* Display uploaded images as thumbnails.
* Control thumbnail size.
* Control thumbnail CLASS and REL attributes.
* Upload errors can be logged.
* Post authors and administrators can see errors.
* Tool to clean up uploads error log entries from postmeta table.
* Administration: attachments count for topics and replies.
* Administration: metabox for settings override for forums.
* Administration: metabox with attachment list and errors for topics and replies.

= bbPress Plugin Versions =
forumAttachments for bbPress 5.0 supports bbPress 2.6.2 or newer. Older bbPress versions are no longer supported!

= More free Dev4Press plugins for bbPress =
* [forumManager for bbPress](https://wordpress.org/plugins/gd-forum-manager-for-bbpress/) - quick and bulk forums and topics edit
* [membersDirectory for bbPress](https://wordpress.org/plugins/gd-members-directory-for-bbpress/) - add a new page with a list of all forum members
* [powerSearch for bbPress](https://wordpress.org/plugins/gd-power-search-for-bbpress/) - add advanced search to the bbPress topics
* [topicPolls for bbPress](https://wordpress.org/plugins/gd-topic-polls/) - add polls to the bbPress topics
* [forumTools for bbPress](https://wordpress.org/plugins/gd-bbpress-tools/) - various expansion tools for forums

= Upgrade to forumToolbox for bbPress =
AKA: GD bbPress Toolbox Pro. The Pro version contains 63 features, with over 500 options to control the integration:

* Enhanced attachments features
* Attachments upload drop zone
* Multiple files upload and validation
* Limit file types attachments upload
* Add custom file types for upload
* BBCodes editor toolbar
* Report topics and replies
* Say thanks to forum members
* Various SEO features
* Various privacy features
* Enable TinyMCE editor
* Private topics and replies
* Auto closing of inactive topics
* Notification email control
* Show user stats in topics and replies
* Track new and unread topics
* Mute Forums and Users
* Great new responsive admin UI
* Setup Wizard
* Forum-based settings overrides
* Edit: BuddyPress support
* 40 BBCodes (including Hide and Spoiler)
* 19 more Topics Views
* 9 additional widgets
* Many great tweaks
* And much, much more

With more features on the roadmap exclusively for a Pro version.

* More information about [forumToolbox for bbbPress](https://www.dev4press.com/plugins/gd-bbpress-toolbox/)
* More Premium plugins with [bbPress Plugins Club](https://www.dev4press.com/bbpress-club/)

== Installation ==
= General Requirements =
* PHP: 8.0 or newer

= WordPress Requirements =
* WordPress: 6.6 or newer

= bbPress Requirements =
* bbPress Plugin: 2.6.2 or newer

= Basic Installation =
* Plugin folder in the WordPress plugins folder should be `gd-bbpress-attachments`
* Upload folder `gd-bbpress-attachments` to the `/wp-content/plugins/` directory
* Activate the plugin through the 'Plugins' menu in WordPress

== Frequently Asked Questions ==
= Where can I configure the plugin? =
Open the Forums menu, and you will see the `Attachments` item. This will open a panel with global plugin settings.

= Why is a Media Library required? =
All attachment uploads are handled by the WordPress Media Library, and the plugin uses native WordPress upload functions. When the file is uploaded, it will be available through Media Library. Consult WordPress documentation about Media Library requirements.

= Sometimes upload fails without any error? =
If there is no error to log, it means that PHP during upload has not provided any information about upload, and that upload has failed before reaching WordPress. Usually, this is related to the file size limit in the PHP.

= How can I increase the PHP file size limit? =
This has to be done on server, in the PHP.INI file (depends on the hosting) with the directive called `upload_max_filesize`. Also, you need to increase the `post_max_size` value also. If you allow MAX file size of 32MB, and you want to have 4 files uploaded at once, `upload_max_filesize` has to be 32MB and `post_max_size` has to be 128M or more.

= Does this plugin work with bbPress and BuddyPress groups? =
forumAttachments for bbPress 5.0 is tested with BuddyPress 10.0 and newer, using bbPress for Groups forums. Make sure you enable JavaScript and CSS Settings Always Include option in the plugin settings.

= What are the common problems that can prevent upload to work? =
In some cases, it can happen that jQuery is not included on the page, even so, the bbPress requires it to be loaded. That can happen if something else is unloading jQuery. If the jQuery is not present, the upload will not work.
Another common issue is that WordPress Media Library upload is not working. If that is not set up, attachment upload can't work.

= Will this plugin work with standalone (non-WordPress) bbPress installation? =
No. This plugin requires the plugin versions of bbPress 2.6.2 or higher.

== Upgrade Notice ==
= 5.1 =
Few updates and improvements.

= 5.0 =
Few updates and improvements.

= 4.9 =
Few updates and improvements.

= 4.8 =
Few updates and improvements.

== Changelog ==
= 5.1 (2026.12.17) =
* New: tested with WordPress up to 7.2
* New: reorganized CSS/JS files and build process
* Edit: document plugin actions and filters in the source code

= 5.0.1 (2026.11.13) =
* Edit: restrict attachment deletion and detachment to the specified topic or reply
* Fix: empty attachment fields incorrectly logged as failed uploads
* Fix: hide a single logged file-not-uploaded error on the frontend

= 5.0 (2026.10.25) =
* New: plugin name change in line with other plugins rebranding
* Edit: improvements to the attachment upload handling
* Edit: security hardening with improved escaping and sanitization
* Edit: Freemius SDK 2.13.5
* Fix: potential issues with the missing escaping and sanitization

= 4.9.4 (2026.04.12) =
* Edit: Freemius SDK 2.13.1

= 4.9.3 (2025.12.26) =
* Fix: issue with composer installation content hash

= 4.9.2 (2025.12.17) =
* Fix: server reported upload errors were not handled properly

= 4.9.1 (2025.11.14) =
* New: tested with `WordPress` 6.9
* New: tested with `bbPress` up to 2.6.14
* Edit: Freemius SDK 2.13.0

= 4.9 (2025.05.31) =
* New: tested with `WordPress` 6.8
* New: tested with `bbPress` up to 2.6.13
* Edit: additional validation and sanitization
* Edit: various minor tweaks and updates
* Edit: Freemius SDK 2.12.0
* Fix: early triggering of the translation functions

= 4.8 (2025.02.15) =
* New: integration with `Freemius SDK`
* New: option to upgrade to `forumToolbox for bbPress`
* Edit: a lot of small PHP code related updates
* Edit: changes to many of the links nad plugin names
* Fix: problem with the plugin directory name
* Fix: issue with loading plugin translation files

Full changelog: [forumAttachments for bbPress Changelog](https://www.dev4press.com/plugins/gd-bbpress-attachments/changelog/)

== Screenshots ==
1. Main plugins settings panel
2. Images settings panel
3. Advanced settings panel
4. Reply with attachments and file type icons
5. Attachments upload elements in the form
6. Single forum meta box with settings
7. Icons for the forums with attachments
8. Thumbnails displayed in line
9. Attachments with delete and detach actions
10. Image attachments with upload errors
