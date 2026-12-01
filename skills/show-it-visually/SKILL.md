---
name: show-it-visually
description: Use whenever an OrdersTime owner asks how their shop could or should look (best colours, theme, font, layout, "make it attractive") or OrdersTime tools return shop data or make a change - after get_shop, list_products, check_shop_address or any write - to show it as a picture (shop preview, side-by-side theme choices, product cards, address choices, before/after) instead of a wall of text.
---

# Show the shop, don't describe it

Shop owners decide with their eyes. Whenever an OrdersTime tool returns something worth seeing,
show it as a visual, then add at most three short lines of text. Where you can make an artifact
(Claude web, desktop, mobile), make one HTML artifact and update that same artifact as the chat
goes on — never a new one per change. Where you cannot (Claude Code, the API), use a compact
Markdown table or card list with the same content.

## Honesty rules (never broken)

- Use only data the tools returned: real names, prices, currency symbol (`currencySymbol`), photos
  (`imageUrl`, `logoUrl`, `coverUrl`) and the real shop address (`shopAddress.url`). Never invent
  products, prices, reviews, ratings, sales numbers or photos.
- When a photo is missing, draw a plain tile with the product's first letter in the theme colour —
  never a stock photo.
- Label every shop picture **"Preview — the live shop may look slightly different"** and give the
  real link (`shopAddress.url`) as a button: "Open my shop".
- On a Free shop, preview only what `get_shop` returned (the simple Free page: logo, name,
  products, contact). Do not draw Pro sections, cover or gallery as if they were there.

## Use the shop's own look

Colour the preview with the shop's theme preset (`look.theme`, background / text / brand):

| theme | background | text | brand |
|---|---|---|---|
| classic | #FBFBFD | #1A1D2E | #0F1422 |
| midnight | #0B0B0D | #F5F5F7 | #FFFFFF |
| ocean | #F7FAFD | #10233A | #1B5FA8 |
| rose | #FDF8F9 | #2E1A22 | #B03A62 |
| warm | #FCF9F4 | #2B2318 | #8A5A2B |
| fresh | #F7FBF8 | #152418 | #1F7A4D |
| lavender | #F9F7FD | #221A33 | #6A4BB5 |
| teal | #F5FBFB | #102A2C | #0B727C |
| coral | #FFF8F5 | #2E1C16 | #B23C26 |
| plum | #FBF6FA | #2A1426 | #7A2E6B |
| slate | #F6F7F9 | #1C2430 | #3A4A5C |
| espresso | #17120E | #F3EADF | #E0B486 |

Rounded cards, generous white space, one clear heading font, no shadows heavier than a soft
hairline. It should look like a real modern shop on a phone (about 390 px wide), centred.

## Choosing colours, theme and font

When the owner asks which colour, theme or font is best — or just "make my shop look better" —
answer with pictures, not a list of names:

1. Call `get_shop` (once) so the previews use their real logo, name, products and photos.
2. Pick the 3 presets that fit what they sell, and draw their own shop home page in each, side by
   side (phone frames, labelled with the preset name), current theme marked "Now":
   - cakes, sweets, bakery: rose, warm, coral
   - flowers, gifts, beauty: rose, lavender, plum
   - fresh food, vegetables, health: fresh, teal, ocean
   - coffee, chocolate, premium: espresso, midnight, warm
   - clothing, fashion, jewellery: midnight, slate, plum
   - anything else: classic, ocean, slate
   Fit to their logo and photos beats the list: a pink logo on coral looks wrong.
3. Under each preview, one line on why (e.g. "warm browns feel homemade and match your
   chocolate photos"), and say which one you would pick.
4. Paid shops can also choose a heading font (inter, fraunces, poppins, playfair, dmserif, lora,
   montserrat, nunito, oswald, pacifico, caveat) and category style (circles, tiles, chips): show
   2–3 heading samples in the chosen theme. Free shops choose the theme only — don't show fonts.
5. Change nothing until the owner picks; then `set_shop_look` and show the after preview.

There is no custom colour picker — only these presets. If they ask for an exact colour, show the
closest preset and say so.

## What to show, by moment

1. **First look (`get_shop`)** — a phone-frame preview of the home page: logo and name, open /
   closed pill, cover (paid shops), sections in their real order, the first products as cards with
   photo, name and price. Next to it a **Shop score** card: 4–6 checks with ✓ / ✗ (products have
   photos, prices shown, shop open, logo set, about text, clean web address). Then the top
   2–3 suggestions as tappable-looking buttons.
2. **Products (`list_products`, `create_product`, `update_product`)** — a product grid of cards.
   A new product gets a "New" ribbon; an edited one shows the change, e.g. ~~4500~~ → **4800**.
   Several products read from a menu photo: show them as a card grid to confirm before adding.
3. **Looks (`set_shop_look`, `set_home_sections`, `set_shop_image`)** — before / after side by
   side. When the owner is choosing a theme, show 3 small previews of their own shop in the 3
   best-fitting presets so they can pick by looking.
4. **Web address (`check_shop_address`)** — 3–5 choices as cards, each a mini browser bar with
   the full address and a one-line reason ("short, says what you sell"). Taken names are not shown.
   Still change nothing until the owner says yes to one.
5. **Hours and order rules** — a week strip (Mon–Sun) with open hours, and a small card with the
   minimum order and delivery fee, current vs new, before asking for the yes.
6. **After any change** — refresh the preview and add a small "Changed" chip on what moved.

## Help them get customers

When the shop has a few products with photos, offer once: "Want a picture to share on WhatsApp
status or Instagram?" If yes, make a 9:16 poster artifact (1080×1920 layout) in the shop's theme:
logo, shop name, 3–4 real products with photo and price, the shop address in large text, and
"Order online" — real data only, no fake offers or discounts the owner did not give. The owner
saves it or screenshots it; nothing is posted for them.

## Keep it light

- Text under a visual: three short lines at most — what changed, what to do next.
- Don't re-draw for a read that changed nothing; update the existing artifact instead.
- If the owner says they prefer plain text, stop making visuals for the rest of the chat.
