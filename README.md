# Stade Trotter

Stade Trotter is a travel agency website for football fans: each of the 15 trips is built around a stadium (Stade de France, Anfield, Maracanã, La Bombonera...). It is a two-person school project for the Informatique 4 course at CY Tech, built in phases that follow the course: HTML/CSS, PHP, JavaScript and the DOM, then asynchronous requests.

## Features

- Destination catalogue with a search bar and filters (country, capacity, type, roof, year, price).
- Trips split into stages; for each stage the user picks accommodation, food, transport and activities, and the total price updates with the options and the number of participants.
- Cart saved per user and restored at the next login.
- Payment through CY Bank, the payment simulator provided by the school, and modification of a purchased trip with payment of the price difference.
- Accounts: sign-up, login, profile editing, password reset through a security question.
- Admin page listing users, with buttons to set or remove the VIP and banned flags; a banned user is logged out on the next page load.
- Light/dark theme toggle.
- Chatbot on the home page that calls the Google Gemini API from the browser.

## Technical highlights

- No database: users, carts, payments and purchased trips are stored in JSON files under `data/`, read and written by PHP; `data/.htaccess` blocks direct HTTP access to them.
- Passwords and security answers are hashed with `password_hash` and checked with `password_verify`.
- The price shown in the browser (`js/prix_dynamique.js`) is recomputed on the server in `php/recap.php` from the option prices in `data/voyages.json` before payment.
- Each CY Bank payment request carries an MD5 control value built from the vendor key, transaction ID, amount, vendor and return URL (`php/panier.php`, `php/modifier-voyage.php`).
- Admin actions, profile edits and login are sent to PHP endpoints with asynchronous `fetch` requests (`js/admin.js`, `js/modification_utilisateurs.js`, `js/form-validation.js`).

## Stack

PHP (sessions, no framework), HTML, CSS, vanilla JavaScript, Apache.

## Project structure

```
php/        pages and server logic (session/, mot_de_passe_oublie/)
js/         client-side scripts (filters, dynamic price, admin, profile)
css/        one stylesheet per page, shared colours in colors.css
data/       JSON storage (trips, users, carts, payments)
chatbot/    Gemini chatbot widget
photo/      images
```

## Getting started

Requirements: Apache with PHP 7 or later (for example XAMPP). The profile page sends its requests to `http://localhost/StadeTrotter/`, so the project must be cloned into a folder named `StadeTrotter` at the root of the web server:

```bash
cd /path/to/htdocs
git clone https://github.com/cy-tech-projects/Stade-trotter.git StadeTrotter
```

Make sure the web server can write to `data/`, then open `http://localhost/StadeTrotter/php/accueil.php`.

The admin page is open to accounts whose `VIP` field is `true` in `data/utilisateurs.json`. The chatbot needs a valid Gemini API key in `chatbot/chatbot.js`.

## Authors

- [simonhamelin](https://github.com/simonhamelin)
- [Clab-ewan](https://github.com/Clab-ewan)
