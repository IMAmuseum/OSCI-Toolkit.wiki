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
9. Add Nodetree Navigation to sidebar (restrict to content types publication & section)