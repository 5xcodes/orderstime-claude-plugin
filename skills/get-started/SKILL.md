---
name: get-started
description: Use when an OrdersTime shop owner first connects, asks what OrdersTime can do, asks to look at or improve their online shop, or asks for something the OrdersTime tools never reach - customers, orders, payments, team, bank details, taxes - or to delete anything.
---

# Get started with an OrdersTime shop

OrdersTime tools work on one online shop: its products, categories, home page, settings, opening
hours, order rules, business profile and web address. They cannot see customers, orders, payments,
team, bank details or taxes, and they cannot delete anything. Say so plainly if the owner asks for
any of those, and point them to the OrdersTime app.

## First look

1. Call `get_shop`. It returns the whole shop in one call, so do not call it again unless
   something changed.
2. Show the shop as a picture first (the `show-it-visually` skill: preview + shop score), then
   tell the owner, in a few short lines: the shop name and web address, whether the shop is open,
   how many products and categories it has, and which home-page sections are on.
3. Suggest the two or three changes that would help most, in this order of value:
   - no products, or products without prices or photos;
   - shop closed, or prices hidden, when the owner expects orders;
   - a web address that looks auto-made (`looksAutoMade: true`) — offer the `better-shop-name` skill;
   - an empty home page, no logo, or no about text.
4. Ask which one to do first. Make no change until the owner says what they want.

## Plans

`get_shop` says whether the shop is on Free or a paid plan. On Free, some tools return a message
that the feature needs Pro or Business, and there are 30 assistant calls a day. When that happens,
tell the owner once, in one sentence, what Pro adds and that it is bought in the OrdersTime Android
app. Do not repeat the upgrade message, and never offer a paid-only change to a Free shop as if it
will work.

## Always ask before

Changing the shop address, the business name, the country or currency, opening hours, order rules,
or closing the shop. For everything else, do what the owner asked and then say what changed.

## Writing for the shop

Never invent prices, stock, delivery areas, phone numbers or policies. Ask the owner. Keep product
names short and descriptions to two or three plain sentences in the shop's language.
