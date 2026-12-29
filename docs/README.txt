BILLFOLD & CO. STOREFRONT
=========================

What this is
------------
A static, mobile-friendly storefront: index.html (the page), styles.css (the look),
and an images folder (your logos). There is no checkout in it yet. The "Add to cart"
buttons and the cart link are placeholders you connect to a store (steps below).

To preview it: double-click index.html. It opens in your browser.

STEP 1: Put it online for free
------------------------------
Static hosts such as Netlify, Cloudflare Pages and GitHub Pages have free plans
(check each one's current terms). On most of them you can drag the whole
billfold-site folder onto their upload page and get a live link in a minute.
A custom domain costs money, so skip it until you have sales.

STEP 2: Add a store behind the buttons
--------------------------------------
Easiest route: Shopify handles checkout, taxes and orders, and Printful or Printify
(connected through their Shopify apps) handle printing and shipping.

1. Create a Shopify store and connect Printful or Printify from the Shopify app store.
2. Add your products there, using the PNG files from the logo folder.
3. In Shopify, look for its "Buy Button" (embed a product or cart on another site)
   option and copy the embed code for each product. Shopify changes where this lives,
   so search its help center for "Buy Button" if you can't find it.
4. In index.html, find each product's  <a ... data-product="...">Add to cart</a>
   and replace that whole <a> line with the embed code for that product.
5. Replace the "Cart (0)" link at the top (it has data-cart) with Shopify's cart embed
   or a link to your Shopify cart page.

STEP 3: Make it yours
---------------------
- Prices, product names and the free-shipping banner are placeholders. Edit them in index.html.
- Colors are at the top of styles.css (the :root block).
- The email box in "Join the club" needs your email provider's form address
  (MailerLite, Beehiiv, Mailchimp, etc.): change the form's action="#".
- Fill in the footer links (Shipping & returns, Contact, Privacy). You need real policy
  pages before you take orders.

Notes
-----
- The product photos are flat tee mockups, not photos of real shirts. Replace them with
  your Printful/Printify mockups or real photos when you have them, and say "mockup"
  anywhere you show a mockup before you have ordered a sample.
- Fonts load from Google Fonts. If you skip that, the site falls back to Georgia and your
  system sans-serif and still looks fine.
