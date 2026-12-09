# Cheeky

QuickBite is a food delivery demo for CIS 453. Browse sample restaurants, add items to a cart, and try the order flow with fictional data.

## Get started

### Try it

Download the repository with **Code → Download ZIP**, extract it, and open `index.html` in your browser. The page fetches its UI libraries over the internet and shows **Demo Mode** with sample menus when the local API is off.

### Run locally

You’ll need **Node.js with npm**. To run the Express API:

```bash
git clone https://github.com/rhussar/Cheeky.git
cd Cheeky
npm ci
node backend-server.js
```

Open `index.html` in your browser with the server running. The page will use the API at [localhost:3001](http://localhost:3001/api/health).

### Use a coding agent

```text
Open https://github.com/rhussar/Cheeky and show me QuickBite in Demo Mode first.
Then start the local Express API, check /api/health, and show me how to switch the page to the API-backed restaurant list.
Use sample data throughout.
```
