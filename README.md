# Food Explorer

Food Explorer is a meal search website. The user types the name of a food, and the site shows matching meals with a photo and full cooking instructions. The meal data comes from [TheMealDB](https://www.themealdb.com/api.php), a free recipe API.

**Live site:** [food-explorer-mocha.vercel.app](https://food-explorer-mocha.vercel.app/)

## Features

- Search for any meal by name, for example chicken, pasta or cake
- Choose how many results to see (3 by default)
- Each meal is shown on a card with its photo, ID, name and cooking instructions
- Shows how many meals were found
- A "SHOW ALL" button appears when more meals are left, and shows the rest when clicked
- Clear messages when the search box is empty, the number is less than 1, or no meal is found
- Responsive layout with Bootstrap: 3 cards in a row on a computer, 2 on a tablet and 1 on a phone

## How it works

1. The user types a meal name and the number of results, then clicks **Search**.
2. JavaScript adds the meal name to the end of the API link:
   `https://www.themealdb.com/api/json/v1/1/search.php?s=chicken`
3. `fetch()` gets the data from TheMealDB, and `.then()` turns it into JSON.
4. A `for` loop creates one card for each meal with `createElement` and `innerHTML`, and adds it to the page.
5. All the meals are saved in a list. If the user clicks **SHOW ALL**, the loop starts after the last card shown and adds the rest.

## Tools used

- HTML
- CSS
- JavaScript
- Bootstrap 5.3 (from CDN)
- TheMealDB API

## Files

```
Food-Explorer/
├── index.html    page structure, search box and result area
├── style.css     colors, fonts and card design
└── script.js     search, fetch, display and SHOW ALL
```

## How to run

1. Download or clone this repository.
2. Open `index.html` in a web browser.

You need an internet connection, because the meals come from the API and Bootstrap is loaded from a CDN. No API key or installation is needed.

## Note

This project was made for learning purposes. All meal data and photos belong to TheMealDB.
