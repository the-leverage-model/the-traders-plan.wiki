thetradersplan.com is the primary site for The Traders Plan, and houses public-facing informational pages, membership content, and various other pages for special use.

# Overview

This site contains over 60 pages, most of which are used for sales and membership content delivery. 

The site is built on WordPress, using the theme GeneratePress, with the Elementor page builder. It utilizes AccessAlly to provide member access control for protected content, as well as to sell various membership packages.

# AccessAlly

AccessAlly is an extremely versatile learning management plugin that provides a wide range of functionality, including:

* Course/content management
* Digital product sales
* Access control
* Affiliate system
* CRM integration

The heart of thetradersplan.com is AccessAlly's integration with Active Campaign, which powers AccessAlly's access control through numerous tags that trigger various automation sequences. Those sequences grant and revoke access to members, follow up on abandoned carts, send upsell campaigns, send renewal reminders for subscriptions, and other member management actions.

# Site Maintenance

Maintenance for thetradersplan.com is fairly straightforward. The site is connected to Jamie's ManageWP account, which keeps the site backed up daily. Most plugins can be updated without any special consideration, but follow the procedures below for best results.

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

## Themes

There are four themes and one child theme currently installed on the site. The customized child theme is a child of GeneratePress. All themes should be up-to-date at all times, even when not activated, to ensure they don't contain any vulnerabilities that could potentially be used by malicious actors.