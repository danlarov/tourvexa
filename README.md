<h1 align="center">Tourvexa — Free Travel Portal for WordPress</h1>

<p align="center">
  <b>Tourvexa</b> theme + <b>Tourvexa Toolkit</b> plugin: tours, hotels, flights, destinations, maps, online booking, reviews and a traveller account — everything a travel agency or travel blog needs.
</p>

<p align="center">
  <a href="https://github.com/danlarov/tourvexa/releases/latest/download/tourvexa.zip"><img src="https://img.shields.io/badge/Download-Theme%20tourvexa.zip-2ea44f?style=for-the-badge&logo=wordpress" alt="Download theme"></a>
  <a href="https://github.com/danlarov/tourvexa/releases/latest/download/tourvexa-toolkit.zip"><img src="https://img.shields.io/badge/Download-Plugin%20tourvexa--toolkit.zip-2ea44f?style=for-the-badge&logo=wordpress" alt="Download plugin"></a>
</p>

<p align="center">
  <a href="https://ko-fi.com/danlarin"><img src="https://ko-fi.com/img/githubbutton_sm.svg" alt="Support me on Ko-fi"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/license-GPLv2%20or%20later-blue" alt="License GPLv2 or later">
  <img src="https://img.shields.io/badge/WordPress-6.6%2B-21759b" alt="WordPress 6.6+">
  <img src="https://img.shields.io/badge/PHP-7.4%2B-777bb4" alt="PHP 7.4+">
  <img src="https://img.shields.io/badge/price-100%25%20free-2ea44f" alt="100% free">
</p>

<p align="center">
  <img src="screenshots/home.png" alt="Tourvexa home page" width="100%">
</p>

---

## 100% free. No hidden payments.

The Tourvexa theme and the Tourvexa Toolkit plugin are **completely free** and released under the **GPLv2 (or later)** license.

- Every feature works out of the box. Nothing is locked, limited or hidden behind a "Pro" version.
- No license keys, no trials, no subscriptions, no ads, no tracking.
- No payment is ever required to use the theme or the plugin on any number of sites.
- The only paid product is an **optional** mobile app (see [Mobile app](#mobile-app-flutter-source-code)). The website works fully without it.

If you find this project useful, you can support its development with a [donation on Ko-fi](https://ko-fi.com/danlarin). Thank you!

---

## Screenshots

| | |
|---|---|
| ![Tours catalog](screenshots/tours.png) | ![Tour page](screenshots/tour-page.png) |
| **Tours catalog** with a header photo, filters and sorting | **Tour page** with program, dates, prices and booking |
| ![Hotels](screenshots/hotels.png) | ![Destination](screenshots/destination.png) |
| **Hotels** with stars, rooms and meal plans | **Destination page** with quick facts and sights |
| ![Destinations](screenshots/destinations.png) | ![Flights](screenshots/flights.png) |
| **Destinations** catalog | **Flights** with routes, airlines and prices |
| ![Travel journal](screenshots/journal.png) | ![Traveller account](screenshots/account.png) |
| **Travel journal** (articles and guides) | **Traveller account**: sign in, sign up, find a booking |
| ![Settings panel](screenshots/admin-settings.png) | ![Demo import](screenshots/demo-import.png) |
| **Settings panel**: everything in one place | **One-click demo import** (English or Russian) |

---

## Features

### Travel content
- **Destinations** (continents, countries, regions, cities) with quick facts, visa and safety notes and a climate table by month.
- **Tours** with departures and prices, a day-by-day program, what is included, a route map, hot offer badges and a countdown.
- **Hotels** with stars, rooms, meal plans, amenities and check-in times.
- **Flights** with a price calendar by month, airlines, stops and baggage.
- **Attractions, routes, travel guides and events.**
- **Reviews** with ratings and moderation.

### Booking and customers
- Online booking: tour departures with seats, hotel rooms by dates, adult and child prices, extras, live total and deposit.
- Booking statuses (new, in progress, confirmed, deposit paid, paid, completed, cancelled) with emails to the customer and the manager.
- Optional payment link per booking that you paste yourself (the plugin stores no card data).
- Front-end **traveller account**: sign in / sign up, trips, bookings, favorites, support requests.
- Booking lookup for guests and online cancellation of unconfirmed bookings.

### Tools for visitors
- Search with tabs for tours, hotels, flights and destinations, plus filters and sorting.
- **Map page** with search, type and price filters, coloured icon markers, clusters, photo popups and a live "In this area" list (Leaflet + OpenStreetMap).
- Favorites and comparison, currency converter and switcher, visa checker, weather by month.

### Design and editing
- One **settings panel** (Tourvexa > Settings) with search, instant saving, import/export and reset.
- A header photo for every catalog and travel category, or a colour band.
- Layout builder for headers and footers.
- Works in the **block editor** (shortcodes) and in **Elementor** (39 widgets, optional).
- 23 classic WordPress widgets for sidebars.
- English and Russian included, WPML-ready.

### Demo content
- **One-click demo import** in English or Russian: destinations, tours, hotels, flights, attractions, events, guides, reviews and articles with CC0 photos.

### REST API
- REST API (`travelora/v1`) for mobile apps: settings, menus, home screen, catalogs, search, reviews, favorites, booking and traveller accounts.

---

## Download

Latest versions: **Tourvexa theme 1.0.6** and **Tourvexa Toolkit plugin 1.4.4**. You need both files:

- **Theme:** [tourvexa.zip](https://github.com/danlarov/tourvexa/releases/latest/download/tourvexa.zip)
- **Plugin:** [tourvexa-toolkit.zip](https://github.com/danlarov/tourvexa/releases/latest/download/tourvexa-toolkit.zip)

All versions are on the [Releases](https://github.com/danlarov/tourvexa/releases) page.

> Please do not use the green **Code > Download ZIP** button: it downloads this page (README and screenshots), not the theme and plugin.

---

## Requirements

- WordPress 6.6 or newer
- PHP 7.4 or newer
- Elementor — optional

---

## Installation

1. Download **tourvexa.zip** and **tourvexa-toolkit.zip** from the [Releases](../../releases) page.
2. In WordPress go to **Appearance > Themes > Add New > Upload Theme**, upload `tourvexa.zip` and activate it.
3. Go to **Plugins > Add New > Upload Plugin**, upload `tourvexa-toolkit.zip` and activate it.
4. Open **Tourvexa > Demo import** and import the demo (English or Russian), or start adding your own content.
5. Adjust everything in **Tourvexa > Settings** and **Appearance > Customize**.

Full guide: [docs/DOCUMENTATION.md](docs/DOCUMENTATION.md)

---

## Mobile app (Flutter source code)

<p>
  <img src="screenshots/app-1.png" width="15%" alt="App: home">
  <img src="screenshots/app-2.png" width="15%" alt="App: explore">
  <img src="screenshots/app-3.png" width="15%" alt="App: map">
  <img src="screenshots/app-4.png" width="15%" alt="App: hotel page">
  <img src="screenshots/app-5.png" width="15%" alt="App: travel journal">
  <img src="screenshots/app-6.png" width="15%" alt="App: hotels">
</p>

A ready-made **Flutter app for Android and iOS** that connects to your Tourvexa site through the REST API is available as **full source code**, sold separately by the author.

- Home screen, catalogs with filters, tour and hotel pages, map, booking, sign-in, traveller cabinet, support chat, push notifications, light and dark mode.
- Content, prices and bookings come from your WordPress site automatically.
- **Price: $25** (one-time, full source code).
- To buy, write to **camlife73@gmail.com**.

> The app is optional. The theme and the plugin are fully functional and free without it.

---

## Support the project

Tourvexa is built and maintained by one developer in free time. If it helps you, please consider:

- ☕ [Buying me a coffee on Ko-fi](https://ko-fi.com/danlarin)
- ⭐ Starring this repository
- 🐞 Reporting bugs and ideas in [Issues](../../issues)

---

## WordPress.org

- Tourvexa Toolkit — submitted to the WordPress.org plugin directory, awaiting review.
- Tourvexa theme — will be submitted to the WordPress.org theme directory next.

---

## Credits

- Demo photos: CC0 images from the [WordPress.org Photo Directory](https://wordpress.org/photos/).
- Map: [Leaflet](https://leafletjs.com/) (BSD-2-Clause) and [OpenStreetMap](https://www.openstreetmap.org/copyright) tiles.
- Full list of third-party resources is in the `readme.txt` files of the theme and the plugin.

---

## License

The theme and the plugin are licensed under the **GNU General Public License v2 or later**. See [LICENSE](LICENSE).

Author: **Dan Larin** — [profiles.wordpress.org/danlarin](https://profiles.wordpress.org/danlarin/)
