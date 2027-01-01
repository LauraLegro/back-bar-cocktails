# The Back Bar

Search and browse cocktail recipes, or ask for a random one. Recipes come live from [TheCocktailDB](https://www.thecocktaildb.com/api.php).

**[Try it live](https://back-bar-drink.netlify.app)**

![The Back Bar showing six results for a margarita search](docs/screenshot.png)

I built this for a course project on using public APIs with Express, Axios and EJS.

## What it does

- Searches cocktails by name
- Lets you browse by category
- Picks a random drink
- Shows each recipe's ingredients, measurements, glass and instructions
- Shows a friendly "86'd" page (bar slang for "we're out of that") when a page or recipe can't be found

## Built with

Node.js, Express, EJS, Axios, CSS and Netlify Functions

## How it works

- `routes/cocktails.js` handles each page.
- `services/cocktailApi.js` makes every request to TheCocktailDB. It also turns the API's 15 separate ingredient fields into one clean list.
- `app.js` sets up Express and sends any error to one error page, so visitors never see raw error details.

Netlify doesn't keep a Node.js server running, so the live site wraps the same app in a serverless function with `serverless-http` (`netlify/functions/server.js`). Locally, `server.js` runs it as a normal server.

## Run it locally

You need Node.js. There's no API key to set up.

```bash
git clone https://github.com/LauraLegro/back-bar-cocktails.git
cd back-bar-cocktails
npm install
npm run dev
```

Then open http://localhost:3000.
