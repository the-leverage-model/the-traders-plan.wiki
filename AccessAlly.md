AccessAlly is the access control plugin that is used to sell and manage membership access to The Trader's Plan. It connects to [[Active Campaign]] for various logic and CRM purposes, and to Stripe for payment processing.

# Overview

AccessAlly provides a powerful access control system that allows any content within a WordPress site to be protected, without that content having to be placed within a specific structure or system of organization defined by the plugin.

It also provides a decent e-commerce feature, allowing access to content to be sold, and payments to be processed by PayPal and Stripe. Payments can be one-time or recurring, courses and content can be bundled into packages, and coupons can be issued for percentage or fixed discounts.

# Structure

## Course

AccessAlly uses the term "course" to describe a discrete bundle of content. When a course is created, there are some initial settings that must be configured, but otherwise the relevant access tags for that course can be applied to any page in WordPress, and those pages will then be included in the access protections for that course.

## Products

Courses can then be added to products in AccessAlly. Products are the "items" that are purchased, the building blocks of order forms. Products are where you configure the price and payment settings, as well as providing a name, description, and image to be shown on order forms.

## Offers

An offer in AccessAlly is essentially a configuration for an order form. An offer can contain more than one product, and prices for products can be overridden in offer settings. Offers also include settings for automations, payment success, and 1-click order forms.

## Promos

Promos are coupons within AccessAlly. Promos can be used to apply a percentage-based or fixed discount, and can be limited to one or more offers. Promos can also replace one offer with another, and can be set to expire after a certain time or number of uses, or work indefinitely.

## Upsells

Order bumps are upsell offers that appear at checkout just before payment, and can be used to replace the original offer with another one.

Post-purchase upsells can also be created by setting an offer's thank you page to a custom page where another order form is displayed. If one-click ordering is turned on, which it is in The Trader's Plan, that order form will display as a one-click upsell button instead.