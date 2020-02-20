# Overview

# AccessAlly

# Site Maintenance

## Plugins

When updating plugins, make sure you first create a backup in ManageWP to roll back to in case a plugin update breaks the site.

Start by updating all plugins with a patch update first, where the version number increments only the third set in the number, e.g. 1.1.4 -> 1.1.5. Those updates are generally safe to update all at once, after which you should check the front end of the site for any problems.

Then, update all plugins with a minor version update, the second set in the number, e.g. 1.1.4 -> 1.2. While those updates are also generally safe, they occasionally contain code that can conflict with something else installed on a site, so it's a good idea to check the front end of the site for any problems after updating each one.

Finally, update all plugins with a major version update, the first set in the number, e.g. 1.1.4 -> 2.0. These updates tend to be safe, but can have unexpected results. As with minor version updates, the front end should be checked for problems after updating each one.

The following plugins have special considerations when applying updates to them.

* AccessAlly
* Elementor, Elementor Pro
* MailOptin Lite
* PowerPack Elements