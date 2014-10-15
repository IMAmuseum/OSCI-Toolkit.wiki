## Manual Install

1. Download Drupal from https://www.drupal.org/project/drupal
2. Extract files into desired directory install directory
3. Create MySQL database
4. Ensure existence proper permissions on sites/default/settings.php, sites/default/files, sites/default/modules, sites/default/themes
4. Install Drupal
5. Clone OSCI Toolkit from GitHub into Drupal install (https://github.com/IMAmuseum/OSCI-Toolkit.git for typical install put it in sites/default)
6. From the build directory run build-dependencies.sh (requires wget, unzip)
7. Enable OSCI Toolkit Modules through Drupal
8. Add ePub Links block to sidebar (restrict to content types publication & section)
9. Add Nodetree Navigation block to sidebar (restrict to content types publication & section)
10. Set proper role permission on the OSCI Toolkit Default Format (text format, admin/config/content/formats)
11. Enable ckeditor for the OSCI Toolkit Default Format (/admin/config/content/wysiwyg)
12. Add the following CKEditor buttons (bold, italic, underline, paste from word, OSCI - Footnote reference, OSCI - Figure Reference, OSCI - Figure, block quote, html block format)
13. Setup web-app preview settings (/admin/osci/webapp)