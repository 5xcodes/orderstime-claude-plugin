---
name: better-shop-name
description: Use when an OrdersTime owner wants a better shop name or web address, or when get_shop shows an auto-made address such as karthi-shop-9fm3k.
---

# Find a better shop name and web address

1. Use what `get_shop` already returned: business name, town and country
   (`businessProfile.address`, `country`), categories, sample products and language.
2. If that is enough, think of 5–8 names: short (ideally under 15 letters), easy to say and spell
   on the phone, about what they sell and/or where — for example `jaffna-cakes`, `ammas-kitchen`,
   `colombo-blooms`. Use the owner's language if it reads well in English letters. No random letters
   or numbers, and no "shop-shop".
3. Check them all with `check_shop_address` (up to 10 at once). If too few are free, try more
   variations.
4. If the shop has little to go on, or nothing good is free, ask 2–3 short questions first: what
   do you sell most? which town or area do you serve? a word you like (homemade, fresh, premium)?
   a name you already use on WhatsApp or Instagram?
5. Show 3–5 free choices, each as a business name and its matching address, and let the owner pick.
6. Only after the owner says yes to one: call `change_shop_address` with `ownerApproved: true`, and
   `update_business_profile` too if they also want the new business name.
7. Tell them the old address forwards to the new one for 30 days, and when they can change it again
   (`get_shop` returns that date).
