The Trader's Plan uses a free Zapier account to connect various services easily with automated actions.

# Stripe

There is currently one automation in Zapier involving Stripe. When a charge fails in Stripe, [this zap](https://zapier.com/app/editor/52639404) is triggered, and Zapier will check to see if the description of the attempted charge includes "Stock Watch List". If it does, the contact will be added to the list "Zapier Temp" in Active Campaign, and have the tag **stockwatchPaymentFailed** added.

This will trigger the automation [Stock Watch List - Payment Failed](https://thetradersplan.activehosted.com/series/18). Currently, that automation has 3 wait steps that are meant to separate dunning emails over a period of 7 days, but those emails have not been written.

At the end of the payment failure automation sequence, the tag **stockwatchHasAccessPAYF** is added, which lets AccessAlly know that access is revoked temporarily (instead of just removing the stockwatchHasAccess tag).

# ClickFunnels

There is currently one automation in Zapier involving ClickFunnels. When a new contact comes through the Our Retirement Income Funnel, and specifically passes through the Retirement Income Video step, [this zap](https://zapier.com/app/editor/79665352/nodes/79665352) is triggered. Zapier will check whether the contact exists in Aweber, and if it does not, will create it and add it to the list **Watched Video**, with the tag **Clicked button on retirement income video** added.