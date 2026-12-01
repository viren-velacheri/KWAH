# Koko Wants A Home

A mobile-friendly dog adoption site that makes it faster to find a dog at the Austin Animal Center. It lets adopters search with many filters, save favorites, hide dogs that are not a fit, and get an email when new dogs match a saved search.

Built in 2015 and originally hosted at kokowantsahome.org. **[Watch the how-to video](https://youtu.be/fKiBYc-4oR8)**

> The code here has been stripped of the credentials used in production.

## Why

We built this while adopting our dog, Koko. The shelter's website had only basic search, made it hard to tell which dogs were new, and did not work well on a phone.

<img src="/app-screenshots/austin-shelter-site-1.png" alt="The original Austin Animal Center website rendered on a phone" width="320">

## Features

- **Search with many criteria,** with tips for building queries
- **Favorites and an unsuitable list,** so you only see dogs you have not ruled out
- **Saved searches with email alerts** when new dogs match
- **Single sign-on** with Google and Facebook through OAuth 2.0
- **Automatic data updates** from a Scrapy web crawler that pulls current listings for more than 500 dogs

## Tech stack

| Layer | Choice |
|---|---|
| Frontend | Responsive [Bootstrap](https://getbootstrap.com) and [jQuery](https://jquery.com) |
| Backend | [Node.js](https://nodejs.org) with [Express](https://expressjs.com) |
| Database | [MongoDB](https://www.mongodb.com) |
| Email | [Mailgun](https://www.mailgun.com) |
| Data updates | [Scrapy](https://scrapy.org) web crawler |
| Hosting | [Heroku](https://www.heroku.com) |

## Screenshots

| | |
|---|---|
| **Home page**<br><img src="/app-screenshots/homepage.png" alt="Home page" width="380"> | **Login with Google or Facebook**<br><img src="/app-screenshots/login-page.png" alt="Login page" width="380"> |
| **Scrollable list of dogs**<br><img src="/app-screenshots/scroll-panel.png" alt="Dog list" width="380"> | **Dog details**<br><img src="/app-screenshots/dog-details.png" alt="Dog details" width="380"> |
| **Favorites list**<br><img src="/app-screenshots/favorites.png" alt="Favorites" width="380"> | **Unsuitable list**<br><img src="/app-screenshots/deselect.png" alt="Unsuitable list" width="380"> |
| **Search with many criteria**<br><img src="/app-screenshots/search-tips.png" alt="Search tips" width="380"> | **Save a search**<br><img src="/app-screenshots/save-search.png" alt="Save search" width="380"> |
| **Email alerts for new matches**<br><img src="/app-screenshots/email-notify.png" alt="Email notification" width="380"> | **Delete a saved search**<br><img src="/app-screenshots/delete-search.png" alt="Delete search" width="380"> |
| **Quick help**<br><img src="/app-screenshots/help-modal.png" alt="Help" width="380"> | |
