Active Campaign is a platform that provides email marketing, marketing automation, and CRM tools in one coherent system. It is used with thetradersplan.com and [[AccessAlly]] to provide access control and a membership database through numerous tags that trigger various automation sequences.

# Overview

Active Campaign is primarily used by The Traders Plan to serve as a back-end for AccessAlly, as the brains of its member access control. It is also used to send transactional and marketing emails for various purposes.

# Automations

We've built numerous automation sequences within Active Campaign that perform various functions, including:

* Processing purchases - granting access to courses, sending welcome emails
* Post-purchase upsell campaigns
* Cart abandonment follow-up
* Payment failure campaigns
* Renewal reminder campaigns
* Administrative tasks
* System logic

## Sequences

For each membership offering sold by The Traders Plan, there are a number of sequences designed to process various actions when triggered by AccessAlly, such as:

(**x** indicates product/course name placeholder)

* **x Purchased** - triggered upon purchase; grants access to one or more courses, subscribes the buyer to the list(s) corresponding to the course(s) purchased, and sends a follow-up email to welcome new members or inform existing members that their purchase is available in the members area.
* **x Revoke Access** - triggered by AccessAlly when a recurring payment fails or a manual revoke action is taken in the AccessAlly panel. Sends out several notices before revoking access to the product in question.
* **x Restore Access** - triggered by AccessAlly when a recurring payment is successful after a failure, or a manual restore action is taken. Restores access to the product in question.

## Tags

Access to content is granted and revoked using status tags that AccessAlly checks for whenever a member tries to access a protected page in WordPress. Other tags are used as triggers and as indicators for various purposes, especially in debugging automation issues.

* **xHasAccess** - status tag indicating that a member has access to particular content. Also used as a trigger for a manual "give access" process in AccessAlly.
* **xRevokeAccess** - status tag indicating that a member's access has been revoked. Also used as a trigger for a manual "revoke access" process in AccessAlly.
* **xManualRestore** - trigger tag for a manual "restore access" process in AccessAlly, that starts an automation sequence to restore a member's access to particular content.
* **xStartedOrder** - status tag indicating that a member has started an order (submitted the first step of an order form in AccessAlly) but has not yet finished the order process.
* **xMadePurchase** - status tag indicating that a member has successfully made a purchase of that product.
* **xPaymentSuccess** - status tag indicating at a payment has been successfully made; is not currently used in any automation.

* **swlACPurchased** - indicates that the contact purchased a Stock Watch List subscription through the cart abandonment campaign.
* **swlUpsellPurchased** - indicates that a contact purchased the Stock Watch List Annual subscription through the upsell campaign.

* **tradingsystem12** - indicates that a contact has an annual subscription to the trading system.
* **tradingsystem18** - indicates that a contact has an 18-month subscription to the trading system.
* **tradingsystemFree** - indicates that a contact has been given free access to the trading system; currently only three contacts have this tag.

* **revokeAllAccess** - trigger tag for a manual "revoke all" process in AccessAlly. This should only be used as a last resort, when a member is being banned from the site. Use this trigger in AccessAlly, and do not delete the contact's record.

# Syncing with AccessAlly

AccessAlly's connection to Active Campaign only works in one direction, to Active Campaign, not from. When automations run in Active Campaign, AccessAlly is not aware of what has happened, so we use a webhook to notify AccessAlly that an event has occurred and to pass along the relevant data. The webhook is typically placed at the end of an automation, after all actions have been processed. The webhook URL is: https://thetradersplan.com/?aal_updateuser=WOysGi

Most purchase automations will have a check at the end to see if a buyer is a new or existing member, then split the logic based on the answer. The branches will have emails specific to new and existing members, and for new members, the webhook above will be replaced with: https://thetradersplan.com/?aal_genpass=WOysGi

This webhook triggers AccessAlly to generate a password for the user, which will be stored both in WordPress's database and the user's Active Campaign record.