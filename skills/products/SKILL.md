---
name: products
description: Use when an OrdersTime owner wants to add, edit, price, describe, photograph or categorise products in their online shop.
---

# Products and categories

Show products as cards with photo, name, price and description (the `show-it-visually` skill,
"Product cards") — when listing, after adding, after editing and after a photo is set.

## Adding

- Use `create_product` once per product. Ask for anything that is missing and matters to a buyer:
  the price and the unit (1 kg, 500 g, piece, box). Never guess a price.
- For several products from a list or a photo of a menu, read them back as a short table first,
  then add them after the owner says it is right.
- A product photo (`set_product_image`) comes from a photo the owner shares in the chat (sent as
  base64), an https image link, or a free photo found online (below). The shop resizes it.

## Photos from online (when the owner asks)

When the owner asks for a photo from online ("find a picture for my blue mojito", "add photos from
the internet"), do it — do not refuse:

1. Search for a free photo of that item on **Pexels or Unsplash** (their licences allow use in a
   shop with no credit). Wikimedia Commons or Openverse only when the photo is marked **CC0 or
   Public Domain**. Skip Pixabay: it blocks downloads by the shop. Never Unsplash+ (`plus.unsplash.com`, paid), never a photo from another shop,
   restaurant or brand, nothing with a watermark, a logo or a person's face.
2. Show **3–4 choices** first as pictures (cards with the photo, a number and where it is from) and
   let the owner pick. Pick photos that look like the item they described (a green mojito is not a
   blue mojito).
3. Upload the chosen one with `set_product_image` (or `set_shop_image` for logo, cover, banner,
   gallery, category). Send the image file's own link first (`images.pexels.com/…`,
   `images.unsplash.com/…`, `upload.wikimedia.org/…`). Only if you have no such link, send that
   one photo's own page link — the shop then takes the page's main photo (photo sites sometimes
   block this). Never a search-results page: it gives the site's banner, not the photo. If a link fails, try the next choice; never say photos cannot be added.
4. Show the product card with its new photo, and say once: "This is a sample photo — a photo of
   your own item sells better; send one any time and I'll swap it."

Several products at once: find choices for each, show them together, upload after the owner picks.

## Editing

- Find the product with `list_products` first. If more than one matches, ask which.
- `update_product` changes only the fields you send. Send only what the owner asked to change and
  say what changed, for example "Price: 4500 → 4800".
- Products cannot be deleted from here. To take one off the shop, set `active: false` on
  `update_product` (it stays in the OrdersTime app and can be shown again). A real delete is done
  in the OrdersTime app.

## Categories (Pro and Business)

- `create_category` and `update_category` set the name, order and photo. Put a product in a
  category with `categoryId` on `create_product` or `update_product`.
- On a Free shop these return a message that categories need Pro. Tell the owner once and carry on
  without categories.

## Descriptions

If the owner gave a description, use their words as they are (fix only spelling and capitals).
Offer a longer version as a suggestion; never write extra sentences into the product unasked.
When they ask you to write one: two or three plain sentences in the shop's language: what it is, what it tastes or looks like, and
what it is good for. No claims the owner has not made (organic, sugar-free, same-day delivery).
