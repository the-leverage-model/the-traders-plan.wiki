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

For each membership offering sold by The Traders Plan, there are a number of sequences designed to process various actions when triggered by AccessAlly, such as:

* **x Purchased** - triggered upon purchase; grants access to one or more courses, subscribes the buyer to the list(s) corresponding to the course(s) purchased, and sends a follow-up email to welcome new members or inform existing members that their purchase is available in the members area.
* **x Revoke Access** - triggered by AccessAlly when a recurring payment fails or a manual revoke action is taken in the AccessAlly panel. Sends out several notices before revoking access to the product in question.
* **x Restore Access** - triggered by AccessAlly when a recurring payment is successful after a failure, or a manual restore action is taken. Restores access to the product in question.

Access to content is granted and revoked using status tags that AccessAlly checks for whenever a member tries to access a protected page in WordPress. Tags for granting access are written in the format **xHasAccess**, with x being a shortened version of the name of the course in question. For example, The Five Cornerstones is shortened to fivecornerstones.

# Syncing with AccessAlly

AccessAlly's connection to Active Campaign only works in one direction, to Active Campaign, not from. When automations run in Active Campaign, AccessAlly is not aware of what has happened, so we use a webhook to notify AccessAlly that an event has occurred and to pass along the relevant data. The webhook is typically placed at the end of an automation, after all actions have been processed. The webhook URL is: https://thetradersplan.com/?aal_updateuser=WOysGi

Most purchase automations will have a check at the end to see if a buyer is a new or existing member, then split the logic based on the answer. The branches will have emails specific to new and existing members, and for new members, the webhook above will be replaced with: https://thetradersplan.com/?aal_genpass=WOysGi

This webhook triggers AccessAlly to generate a password for the user, which will be stored both in WordPress's database and the user's Active Campaign record.