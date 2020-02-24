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

* x Purchased - triggered upon purchase; grants access to a course and sends a follow-up email to welcome new members or inform existing members that their purchase is available in the members area.
* x Revoke Access - triggered by AccessAlly when a recurring payment fails or a manual revoke action is taken in the AccessAlly panel. Sends out several notices before revoking access to the product in question.
* x Restore Access - triggered by AccessAlly when a recurring payment is successful after a failure, or a manual restore action is taken. Restores access to the product in question.