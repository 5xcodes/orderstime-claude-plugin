---
name: shop-design
description: Use when an OrdersTime owner wants to change how their online shop looks or works - home page, banners, theme, photos, about text, social links, settings, opening hours or order rules.
---

# Shop design and settings

## Looks

- Themes and fonts are presets (`set_shop_look`). There is no free colour choice. When the owner
  asks what looks best, show 3 previews of their own shop side by side (the `show-it-visually`
  skill, "Choosing colours, theme and font"), say which you would pick and why, and change it only
  after they choose.
- Home-page sections (`set_home_sections`) replace the whole list, so start from what `get_shop`
  returned and change only what the owner asked. A sensible order for most shops: banner, featured
  products, categories, reviews, gallery.
- Photos (`set_shop_image`) come from a photo the owner shares in the chat, an https image link or
  a free photo found online (see the `products` skill, "Photos from online": 3–4 choices first,
  Pexels / Unsplash or CC0 only): logo, cover, banner, gallery or category. Banner and gallery sections then use
  those uploaded photos.
- Banner text is plain words only — no links and no HTML.
- Keep the about text (`update_shop_text`) short and true; ask for anything you do not know.

## Settings

- `set_shop_settings`: open or closed, prices shown, language, delivery or takeaway, contact shown.
  Ask before closing the shop.
- `set_social_links`: at most 5 links.
- `set_opening_hours` and `set_order_rules` (minimum order, delivery fees): read the current values
  back, show the new ones, and change them only after the owner says yes.

## Free shops

On Free, home-page sections, cover/banner/gallery photos, the about text, the heading font and
category style, opening hours and order rules need Pro or Business. The logo, theme, settings and
social links work on Free. When a tool says a feature needs Pro, tell the owner once and offer what
works on their plan.
