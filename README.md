# RETROfooty

Website for RETROfooty, a football jersey shop in Gatundu, Kiambu County, Kenya.
Live at https://retrofooty.co.ke

Customers browse jerseys, clothing and branded items, add what they want to an order, and send it to the shop on WhatsApp. There is no online payment: the shop confirms the price and delivery by message before the customer pays.

## What the site has

- **Jersey designer** at the top of the page: type a name and number, pick a colour, and add the custom jersey to the order.
- **Shop** with filters: Club jerseys, National teams, Clothing and Branding. Jerseys and clothing have a size picker.
- **Order cart** that builds a WhatsApp message with the items, sizes, customer name and delivery area. Prices are not shown on the site.
- **Inside RETROfooty** photo gallery and a **Visit** section with Google Maps links.
- Light and dark mode, and a layout that works on phones.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole website: page, styles, code and photos in one file |
| `CNAME` | Tells GitHub Pages to serve the site at retrofooty.co.ke |
| `README.md` | This file |

The photos are stored inside `index.html`, so there is no image folder to manage. The page also loads two fonts (Barlow Condensed and Work Sans) from Google Fonts.

## Changing the site

Open `index.html` in a text editor and search for these.

**Shop settings.** Near the top of the `<script>`:

```js
const CONFIG={whatsapp:"254796433834",currency:"KES ",customPrice:5500};
```

- `whatsapp`: the order number in international format, digits only, no `+`.
- `currency` and `customPrice`: not shown at the moment, because prices are hidden.

**Products.** The list starts at `const P=[`. Each product is one line:

```js
{id:1,n:"Kenya black",t:"jersey",c:"#2447f5",c2:"#fff",p:0,cat:"National teams",sz:1,img:"data:image/jpeg;base64,..."}
```

- `id`: a unique number.
- `n`: the product name shown on the card.
- `cat`: the filter group (`Club jerseys`, `National teams`, `Clothing` or `Branding`). A new name creates a new filter.
- `sz:1`: shows the size picker. Leave it out for items without sizes.
- `img`: the photo. Without it the card shows a simple drawing (`t` can be `jersey`, `tee`, `hoodie`, `cap`, `mug` or `tote`).
- To remove a product, delete its line.

Adding photos by hand is awkward because they are encoded inside the file. It is easier to ask for the photos to be added and download a new `index.html`.

**Text.** Headings, the About-style copy, the footer and the WhatsApp message wording are plain text in the HTML and script. Search for the words you want to change.

## Publishing on GitHub Pages

1. Put `index.html`, `CNAME` and `README.md` in the main folder of a public repository.
2. Go to **Settings, then Pages**. Choose the `main` branch and the `/ (root)` folder, then save.
3. Set the custom domain to `retrofooty.co.ke` and tick **Enforce HTTPS** when it appears.

**DNS records** at the domain registrar:

| Type | Name | Value |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `<github-username>.github.io` |

DNS changes can take from a few minutes to a day. GitHub's Pages documentation lists the current values.

## Updating the live site

Replace `index.html` in the repository with the new version, using **Add file, then Upload files** and committing the change. The site updates within a minute or two. Keep `CNAME` in place, or the custom domain will stop working.

## Before you launch

- Check the WhatsApp number by sending a test order from your phone.
- Use only photos you took or have permission to use.
- If the jerseys are replicas or fan editions rather than official licensed kits, say so on the site, because club names and badges are trademarks.

## Contact

WhatsApp: 0796 433 834
Gatundu, Kiambu County, Kenya
