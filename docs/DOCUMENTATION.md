# Tourvexa documentation

Tourvexa theme 1.0.6 and Tourvexa Toolkit plugin 1.4.3
Author: Dan Larin, camlife73@gmail.com

Tourvexa turns WordPress into a travel portal: destinations, tours, hotels, flights, sights, routes, events, travel guides, a journal, a map with markers, online booking, reviews, a traveller account and a one-click demo in English or Russian. Everything is set up with buttons in the WordPress dashboard. You never need FTP, a terminal or code.

## Contents

1. Requirements
2. What is in the package
3. Install the theme
4. Install the Tourvexa Toolkit plugin
5. Elementor (optional)
6. Import the demo in one click
7. Switch the demo to another language
8. Logo, site name and favicon
9. Menus
10. Colors, fonts and layout
11. The Tourvexa settings panel
12. Content: destinations, tours, hotels and more
13. Map
14. Booking, payment link and emails
15. Traveller account and support requests
16. Reviews
17. Widgets, sidebars and Elementor widgets
18. Custom header, footer and sections (Layouts)
19. Language and translations
20. Mobile app, REST API and push notifications
21. Update to a new version
22. Remove the demo
23. Troubleshooting and FAQ
24. Credits and licenses
25. Support

---

## 1. Requirements

- WordPress 6.6 or newer (tested up to 7.2).
- PHP 7.4 or newer.
- Recommended PHP settings for the demo import: memory_limit 256M, max_execution_time 120. Your host can raise them; the import also works on smaller limits, it just runs in more steps.
- Elementor is optional. The whole site works in the WordPress block editor.

## 2. What is in the package

| File | What it is |
|---|---|
| `tourvexa.zip` | The theme. Upload it in Appearance > Themes. |
| `tourvexa-toolkit.zip` | The plugin with all travel features and the demo content. Upload it in Plugins. |
| `DOCUMENTATION_EN.md` | This document. |
| `DOCUMENTATION_RU.md` | The same document in Russian. |

Do not unzip the archives. WordPress takes them as they are.

## 3. Install the theme

1. In the dashboard open **Appearance > Themes**.
2. Click **Add New Theme**, then **Upload Theme**.
3. Choose `tourvexa.zip` and click **Install Now**.
4. Click **Activate**.

After activation the theme shows a notice that recommends the Tourvexa Toolkit plugin. You can install the plugin from that notice once it is in the WordPress.org directory, or from the zip file as shown below.

## 4. Install the Tourvexa Toolkit plugin

1. Open **Plugins > Add New Plugin**.
2. Click **Upload Plugin**, choose `tourvexa-toolkit.zip`, click **Install Now**.
3. Click **Activate Plugin**.

New menu items appear on the left: Destinations, Tours, Hotels, Flights, Attractions, Routes, Guides, Events and the **Tourvexa** section (Settings, Demo import, Booking requests, Departures and seats, Reviews, Support requests, Subscribers, Layouts, System status).

## 5. Elementor (optional)

Every page works without Elementor. If you prefer Elementor:

1. **Plugins > Add New Plugin**, search for "Elementor", click **Install Now** and **Activate**.
2. Install Elementor **before** the demo import if you want the demo pages built with Elementor.
3. In the Elementor editor, the Tourvexa widgets are in the **Tourvexa** category at the top of the widget panel (39 widgets: hero with search, destinations, tours, hotels, deals, map, reviews, FAQ, counters, team, contact form and more).

Already imported the demo for the block editor? Open **Tourvexa > Demo import** and click **Build demo pages with Elementor**.

## 6. Import the demo in one click

1. Open **Tourvexa > Demo import**.
2. **Demo language**: English or Russian.
3. **Pages built with**: Block editor or Elementor.
4. **Demo images**:
   - *Real travel photos from the WordPress.org Photo Directory (recommended)*: about 100 photos are downloaded once into your media library.
   - *Bundled illustrations only*: nothing is downloaded from the internet.
   If a photo cannot be downloaded, a bundled illustration is used instead and the import goes on.
5. **Options**: keep all four boxes checked for the full demo:
   - Create menus and assign them to the theme menu locations.
   - Use the demo home page and journal page.
   - Apply the demo look (header, footer, currency and colors as on the demo).
   - Switch the site language to the demo language, so buttons and labels match the demo texts.
6. Click **Import demo** and wait until the progress bar is full (1 to 3 minutes with photos). The page reloads by itself.
7. Click **View site**.

What you get: 28 destinations, 16 tours, 14 hotels, 12 flights, 15 sights, 4 routes, 6 events, 5 guides, 12 reviews, 12 articles, 8 pages, 4 menus and the images.

Your own posts, pages and settings are not changed. Everything you had before (home page, menus, language, look) comes back when you remove the demo.

## 7. Switch the demo to another language

The demo is imported in one language. To change it:

1. **Tourvexa > Demo import > Remove demo content**. Wait until it says the demo is removed.
2. Choose the other language in **Demo language** and click **Import demo** again.

The button **Update demo pages** does not change the language. It only rebuilds the pages of the language you imported.

## 8. Logo, site name and favicon

All three are in **Appearance > Customize > Site Identity**.

- **Logo**: click **Select logo** and upload your image. Recommended size 260 x 80 px (any size works; PNG or SVG with a transparent background looks best). The logo replaces the compass icon and the site name in the header.
- **Site Title** and **Tagline**: the name shown next to the icon when there is no logo, and in the browser tab. Clear the tagline if you do not want it under the logo.
- **Site Icon (favicon)**: click **Select site icon** and upload a square image of at least 512 x 512 px. It is used in the browser tab, in bookmarks and on phones.

Click **Publish** to save.

Footer logo, footer text and copyright are in **Tourvexa > Settings > Footer**.

## 9. Menus

**Appearance > Menus** (or **Appearance > Customize > Menus**).

Menu locations:
- **Primary Menu**: the header menu.
- **Footer Menu 1, 2 and 3**: the footer columns.
- **Social Links Menu**: links to your social profiles; icons are added automatically.

Mega menu: open **Screen Options** at the top of the Menus page and turn on **CSS Classes**. Then type `tourvexa-mega` into the CSS class field of a top-level item. Its sub-items are shown as a wide panel with columns.

## 10. Colors, fonts and layout

Two places, both with live preview:

**Appearance > Customize > Tourvexa Options** (theme settings, work without the plugin):
- General: container width, corner radius, back to top button, breadcrumbs, page title band, sidebar on pages.
- Colors: brand, accent, text, background.
- Typography: heading and body fonts and sizes (fonts are stored inside the theme, nothing loads from Google).
- Top Bar, Header, Footer.
- Blog and Archives, Single Post.
- Dark Mode: allow a dark theme switch in the header.

**Tourvexa > Settings > Colors and style** and **Typography** (plugin): colors and fonts of the travel blocks, cards and buttons.

## 11. The Tourvexa settings panel

**Tourvexa > Settings** has 22 tabs with a search field at the top, plus Export, Import and Reset buttons:

General, Header, Footer, Colors and style, Typography, Blog, Tours, Hotels, Flights, Destinations, Catalog headers, Search, Map, Currency, Favorites and compare, Booking, Reviews, Newsletter, Contacts and social, Performance, Modules, Mobile app.

Useful ones:
- **Currency**: main currency code, symbol and its position, decimals, thousands separator, other currencies and rates. The currency switcher in the header is turned on in **Header**.
- **Contacts and social**: phone, email, address, working hours and social links used in the header, footer and contact blocks.
- **Modules**: switch off any part you do not need (tours, hotels, flights, attractions, routes, guides, events, reviews).
- **Catalog headers**: a photo behind the title at the top of each catalog (Tours, Hotels, Flights, Destinations, Attractions, Routes, Guides, Events) and how dark the layer over it is. Without a photo the colour band stays. For a travel type, season, amenity, meal plan or airline, open it (for example Tours > Travel types > Beach) and choose **Header image**. For ordinary pages (About, Contacts) use the page **Featured image**.
- **Performance**: load plugin styles on every page or only where needed, count page views for popular items, structured data for search engines.

Export saves all settings to a file. Import on another site loads them back.

## 12. Content: destinations, tours, hotels and more

Each type has its own menu item and its own fields under the editor:

- **Destinations**: countries and cities with facts (currency, language, visa, best season), a map point and a gallery.
- **Tours**: price, old price, duration, departures with dates and seats, extras and options, what is included, a day-by-day program, a map point.
- **Hotels**: stars, price per night, rooms, amenities, check-in and check-out times, a map point.
- **Flights**: from, to, airline, dates, price.
- **Attractions**, **Routes**, **Events**, **Guides**: the same idea, with their own fields.
- **Posts**: the journal (blog).

The image of a card is the **Featured image** of the item. To replace a demo picture, open the item, click the featured image and choose **Replace**.

## 13. Map

**Tourvexa > Settings > Map**:
- Enable maps.
- Tile server address and Map attribution: OpenStreetMap by default; you can set another tile server.
- Default center latitude, longitude and zoom.
- Marker color, zoom with the mouse wheel.

Each destination, tour, hotel and sight has **Latitude** and **Longitude** fields. Items with coordinates appear on the map automatically. Add the map to any page with the Tourvexa Map widget (block editor or Elementor) or the shortcode `[trtk_map]`.

## 14. Booking, payment link and emails

**Tourvexa > Settings > Booking**:
- Send new requests to: the email that receives bookings.
- Phone is required, consent text, message after sending.
- Send a copy to the visitor; email the customer when the status changes.
- Child price (% of the adult price), deposit to confirm (%).
- New requests hold seats right away.
- Notes under the booking button and next to the Pay button.

Where to work with bookings:
- **Tourvexa > Booking requests**: every booking with 7 statuses (New, In progress, Confirmed, Deposit paid, Paid, Completed, Cancelled). Change the status from the row or in bulk.
- **Tourvexa > Departures and seats**: seats left on every departure date.
- Tour editor: blocks **Departures and prices** and **Extras and options**. Hotel editor: **Rooms**.

Payment: the plugin never takes money and never sees card details. When you confirm a booking, paste a payment link from your own payment service (Stripe Payment Links, PayPal, or any other) into the **Payment link** field of the booking. The traveller then sees a **Pay** button in the account, in the status email and in the mobile app. When the money arrives, set the status to Paid.

## 15. Traveller account and support requests

The demo creates the **My account** page. To use your own page, put the shortcode `[trtk_account]` on it and pick it in **Tourvexa > Settings > Booking > Customer account page**.

In the account, travellers sign up and sign in, edit their profile and photo, see their trips and statuses, pay by your payment link, leave reviews and write to support.

- Allow sign-ups: **Tourvexa > Settings > Booking > Visitors can create an account**.
- Email confirmation for new accounts is off by default; turn it on in the same tab.
- Support messages arrive in **Tourvexa > Support requests**. Answer there; the traveller gets an email and sees the answer in the account.

## 16. Reviews

Visitors leave reviews with stars on tours, hotels and sights. New reviews wait in **Tourvexa > Reviews** until you approve them. Settings: **Tourvexa > Settings > Reviews**.

## 17. Widgets, sidebars and Elementor widgets

**Appearance > Widgets**. Widget areas:
- Sidebar (blog) and Page sidebar (theme).
- Travel listings sidebar, Travel item sidebar and Account page sidebar (plugin).
- Footer Column 1 to 4.

The plugin adds 23 widgets whose names start with "Tourvexa" (trip finder, tours and hotels lists, hot deal, destinations, map, currency converter, visa info, best time to go, reviews, newsletter, contacts, social links and others).

Turn sidebars off: pages in **Appearance > Customize > Tourvexa Options > General**; catalog pages in **Tourvexa > Settings > General**.

Affiliate widgets (for example flight search from an affiliate network): paste their code into a **Custom HTML** widget, an Elementor HTML widget or a post.

## 18. Custom header, footer and sections (Layouts)

**Tourvexa > Layouts** lets you build your own header, footer or reusable section in the block editor or Elementor, and choose where it is shown. Insert a layout anywhere with the shortcode `[trtk_layout id="123"]`.

## 19. Language and translations

- Site language: **Settings > General > Site Language**. English and Russian are built in for the theme, the plugin and the plugin admin pages.
- Other languages: translate with the free Loco Translate plugin, or use the `.pot` files in `tourvexa/languages/` and `tourvexa-toolkit/languages/`.
- Multilingual sites: `wpml-config.xml` is included for WPML and Polylang.

## 20. Mobile app, REST API and push notifications

**Tourvexa > Settings > Mobile app** shows the ready Tourvexa mobile app for Android and iOS (Flutter source code) and its settings.

- The app is ready and available now. Price **$25**, one-time payment, source code for Android and iOS. To buy, write to **camlife73@gmail.com**.
- The app works with your site through the REST API `travelora/v1`. Its address is shown on the tab with a Copy button. The API can be switched off on the same tab.
- Push notifications (optional, off by default): create a free Firebase project, then fill in the Firebase project ID, sender ID and service account key on the tab. Travellers get notifications about booking status, support answers and published reviews.
- The full API reference is in `tourvexa-toolkit/docs/api.md`.

The plugin and the theme are complete without the app. Nothing in the plugin is locked.

## 21. Update to a new version

1. **Appearance > Themes > Add New Theme > Upload Theme**, choose the new `tourvexa.zip`, click **Replace active with uploaded**.
2. **Plugins > Add New Plugin > Upload Plugin**, choose the new `tourvexa-toolkit.zip`, click **Replace current with uploaded**.
3. Clear the cache if you use a caching plugin or host cache.
4. If the release notes say so: **Tourvexa > Demo import > Update demo pages**.

Your content and settings stay. After the theme and plugin are approved on WordPress.org, updates arrive in **Dashboard > Updates** like any other.

## 22. Remove the demo

**Tourvexa > Demo import > Remove demo content**. Only what the import created is removed, with its images. Your previous home page, menus, language and look come back.

## 23. Troubleshooting and FAQ

**A tour or hotel page says "Page not found".**
Open **Tourvexa > System status** and click **Refresh links**, or open **Settings > Permalinks** and click **Save Changes**.

**The demo import stops.**
Click **Import demo** again; it continues where it stopped. If it still stops, ask your host to raise memory_limit to 256M and max_execution_time to 120, or choose *Bundled illustrations only*.

**Some photos were not downloaded.**
Your host may block outgoing connections. Illustrations are used instead. Replace them with your own photos in the featured image of each item.

**Changes do not show on the site.**
Clear the cache of your caching plugin and of the browser (Ctrl+F5).

**Where do I change the currency?**
**Tourvexa > Settings > Currency**.

**How do I hide a section of the home page?**
Edit the Home page (block editor or Elementor) and remove or move the section. Each section is its own block or widget.

**Can I use Tourvexa without the plugin?**
Yes. The theme works on its own as a travel magazine. Tours, hotels, booking, map and the demo need the plugin.

**Does the plugin take payments?**
No. It shows your own payment link. Card details never touch your site.

## 24. Credits and licenses

- Theme and plugin: GNU General Public License v2 or later.
- Fonts in the theme: Inter and Playfair Display, SIL Open Font License 1.1.
- Icons, illustrations and layout previews: made for Tourvexa, GPLv2 or later.
- Theme screenshot photos: public domain (CC0), listed in `tourvexa/readme.txt`.
- Demo photos (only when you choose real photos): WordPress.org Photo Directory (https://wordpress.org/photos/), every photo released under the CC0 license. Each photo keeps a link to its page in the media library.
- Map: OpenStreetMap contributors.

## 25. Support

Email: camlife73@gmail.com
Please include your WordPress version, PHP version, the theme and plugin versions (shown in **Tourvexa > System status**) and a screenshot of the problem.
