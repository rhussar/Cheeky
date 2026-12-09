# Cheeky

QuickBite is a food delivery demo. Browse sample restaurants, pick a meal, and try the cart with fictional orders.

![QuickBite’s demo storefront showing restaurant cards, search, and the cart.](docs/media/quickbite-demo.webp)

## Get started

[![Download the QuickBite demo](docs/media/get-started.svg)](https://github.com/rhussar/Cheeky/archive/refs/heads/main.zip)

Unzip the download, open `index.html`, and sign in with the demo account shown on the page. The demo loads its interface over the internet and uses sample menus and orders.

## Run locally

You’ll need **Node.js with npm**. To run the Express API:

```bash
git clone https://github.com/rhussar/Cheeky.git
cd Cheeky
npm ci
node backend-server.js
```

Open `index.html` in your browser with the server running. Sign in with the sample account shown on the page. QuickBite will use the API at [localhost:3001](http://localhost:3001/api/health).

## Use a coding agent

<details>
<summary><strong>Show the setup prompt</strong></summary>

```text
Open https://github.com/rhussar/Cheeky and show me QuickBite in Demo Mode first.
Then start the local Express API, check /api/health, and show me how to switch the page to the API-backed restaurant list.
Use sample data throughout.
```

</details>
