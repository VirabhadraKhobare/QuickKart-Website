# QuickKart – Grocery & Quick-Commerce Website

QuickKart is a responsive grocery-shopping storefront concept built with **HTML, CSS, JavaScript, and Bootstrap 5**. It presents a quick-commerce shopping experience with product categories, promotional banners, product cards, a product-details page, and shopping/login interface modals.

> This repository contains a front-end website/demo. The current implementation does not include a connected backend, real authentication, payment processing, or live order fulfilment.

## ✨ Features

- **Responsive storefront** – Bootstrap-based layout for desktop, tablet, and mobile screens.
- **Shopping categories and promotions** – Banner areas and category/product sections for browsing.
- **Product cards** – Product imagery, names, pack sizes, prices, and offer labels.
- **Product details page** – Dedicated product view with image thumbnails, product information, and an add-to-cart interface.
- **Cart interface** – Off-canvas-style cart modal with sample items, quantity controls, savings, and a bill summary.
- **Login / sign-up interface** – Mobile-number login modal UI.
- **Location selector** – Choose a displayed delivery location; the home page stores the selection in browser local storage.
- **Horizontal product browsing** – Scrollable product rows with a smooth-scroll interaction.
- **Iconography** – Bootstrap Icons and Font Awesome.

## 🧰 Tech Stack

| Technology | Purpose |
| --- | --- |
| HTML5 | Page structure and content |
| CSS3 | Custom styling and responsive presentation |
| JavaScript | Browser-side interactions |
| Bootstrap 5.3 | Layout, responsive utilities, components, and modals |
| Bootstrap Icons | Interface icons |
| Font Awesome 6 | Additional icons |

The Bootstrap and icon stylesheets/scripts are loaded from CDNs. No Node.js build step or package installation is required for the current static site.

## 📁 Project Structure

```text
QuickKart-Website/
├── index.html          # Main storefront / home page
├── product.html        # Product details page
├── css/
│   ├── style.css       # Storefront and cart styling
│   └── product.css     # Product page styling
└── images/             # Product images, banners, logos, and app badges
```

The pages reference image assets from the `images/` directory. Keep those paths and filenames intact when moving or adding assets.

## 🚀 Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Edge, or Safari).
- A local static web server is recommended.

### Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/VirabhadraKhobare/QuickKart-Website.git
   ```

2. Open the project folder:

   ```bash
   cd QuickKart-Website
   ```

3. Start a local server. For example, with Python:

   ```bash
   # Python 3
   python -m http.server 8000
   ```

4. Visit [http://localhost:8000](http://localhost:8000) in your browser.

You can also open `index.html` directly, but using a local server more closely matches a normal website environment.

## 🧭 Pages

| Page | Description |
| --- | --- |
| `index.html` | Main shopping page with navigation, promotional content, product sections, cart modal, and login modal |
| `product.html` | Product information page with product imagery, details, and cart/login interface |

## 🖱️ Interactions

- Use the location dropdown on the home page to change the displayed location. The selection is saved in local storage in that browser.
- Browse product rows horizontally; supported rows include smooth-scroll controls.
- Open the cart and login interfaces using the navigation buttons.
- Open a product details view from product links/cards.

Some interface elements are demonstration UI only. Product data, cart totals, delivery estimates, and account flows are currently presented as sample content and are not connected to a live commerce service.

## ⚙️ Customization

- **Storefront styles:** edit `css/style.css`.
- **Product page styles:** edit `css/product.css`.
- **Home page content and markup:** edit `index.html`.
- **Product details content and markup:** edit `product.html`.
- **Images:** replace or add assets in `images/`, then update the relevant `src` attributes in the HTML.

Bootstrap and icon libraries are referenced through CDN URLs in the page markup, so an internet connection is needed to load those external resources.

## 🔮 Possible Improvements

Ideas for taking the demo further:

- Connect product listings and search to a data source.
- Implement a persistent, fully functional cart and checkout flow.
- Add backend-powered authentication and user profiles.
- Add product filtering, sorting, and category navigation.
- Improve accessibility with keyboard-friendly controls and complete form labels.
- Add automated UI tests and deployment instructions.

## 🤝 Contributing

Contributions and suggestions are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`.
3. Make and test your changes locally.
4. Commit your work: `git commit -m "Add: your feature"`.
5. Push the branch and open a Pull Request.

## 📄 License

No license file was found during the README review. Unless the repository owner adds a license, the project should be treated as **all rights reserved**; please contact the owner before reusing or distributing the code.

---

**Repository:** [VirabhadraKhobare/QuickKart-Website](https://github.com/VirabhadraKhobare/QuickKart-Website)
