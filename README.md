<picture><source media="(prefers-color-scheme: dark) and (max-width: 640px), (prefers-color-scheme: dark) and (min-width: 768px) and (max-width: 940px)" srcset="docs/banner-narrow-dark.svg"><source media="(max-width: 640px), (min-width: 768px) and (max-width: 940px)" srcset="docs/banner-narrow-light.svg"><source media="(prefers-color-scheme: dark)" srcset="docs/banner-dark.svg"><img src="docs/banner-light.svg" alt="GeoTunes. Explore a city through its music, events and reviews. A team project for RPI ITWS 4500, spring 2025." width="100%"></picture>

**What does a city sound like?**
Five of us built GeoTunes for RPI ITWS 4500 in spring 2025. Pick a city on a map or search for it, and the site shows a Spotify playlist, local events and a short description of that city.

**[Proposal (PDF)](miscWork/WebSciProposal.pdf)** · [Scrum log (PDF)](miscWork/GeoTunes%20Scrum%20Backlog.pdf) · [Back to my profile](https://github.com/hargrh)

## What it does

- **Find a city.** Click the map, use your location, or type a city name.
- **Hear it.** Each city has a Spotify playlist that plays on the page. Signed-in users can add songs and create a playlist in their own Spotify account.
- **See what is on.** Events for the city are listed. You can save events to your profile or create a new one.
- **Share.** Leave a review of a city or post to the social feed.
- **Accounts.** Sign up, log in, edit your profile or delete your account.

## How it is built

| Part | Tools |
|---|---|
| Server | Node.js and Express, in one file (`server.js`) |
| Data | MongoDB: users, events, city descriptions, songs and feed posts |
| Sign-in | JSON Web Tokens, passwords hashed with bcrypt, a rate limit on login |
| Music | Spotify Web API, using the authorization-code flow with token refresh |
| Maps | Leaflet, with OpenStreetMap Nominatim for city search and for turning a map click into a city name |
| Pages | HTML, CSS and JavaScript, with React loaded on some pages |

The server's routes are listed in the team README below.

## Limits

- **The live site is offline.** It ran on an Azure virtual machine. The address in the team README below did not respond when checked on December 30, 2026.
- **Playlist creation worked for approved accounts only.** The Spotify app was registered in development mode, so only Spotify accounts the team added could use it.
- **Events and city descriptions come from the project's own database.** They are not pulled from a live events service.
- **No automated tests.** `npm test` is a placeholder.
- **No screenshots in the repo.**

## What is in this repo

| Path | What it is |
|---|---|
| `server.js` | The Express server: page routes, the API, sign-in and the Spotify calls |
| `homepage/`, `cityExploration/` | The landing page and the city page with the map, playlist and events |
| `playlist/`, `addSong/` | Create a playlist and add songs |
| `createEvent/`, `Reviews/`, `socialFeed/` | Create an event, review a city, post to the feed |
| `user-auth/`, `profile/` | Sign-up, login and the profile page |
| `about/` | The about page |
| `styles/`, `scripts/` | Shared CSS, the shared header and footer, and the logo |
| `miscWork/` | The proposal and the scrum log |
| `package.json` | Dependencies and the start command |

## Run it

You need Node.js, a MongoDB database and a Spotify developer app.

```
npm install
npm start
```

`npm start` reads a `.env` file in the repo root. Create it with these names and your own values:

- `MONGODB` (the database connection string)
- `JWT_SECRET`
- `CLIENT_ID` and `CLIENT_SECRET` (from the Spotify app)
- `PORT` (optional, 3000 by default)

The Spotify callback address in `server.js` is set to `http://localhost:3000/callback`.

## Team

Harry Hargreaves (team lead), Izik Bakhshiyev, Isaac Lee, Dure Mehmood and Cooper Kelly. A team project for RPI ITWS 4500 Web Science Systems Development, January to April 2025. This repo is a clean copy of the class repo, [RPI-ITWS/ITWS-4500-S25-GeoTunes](https://github.com/RPI-ITWS/ITWS-4500-S25-GeoTunes): the same code, without the commit history.

---

## Original team README

# ITWS-4500-S25-GeoTunes
# GeoTunes


**GeoTunes** is a dynamic web application that lets users explore global cities through the lens of music, events, and culture. Using geolocation and city search, GeoTunes delivers a curated Spotify playlist, localized event listings, and fun facts for any city. Users can create accounts, save their favorite events, and maintain personalized profiles.

The live site is no longer online.

---

## Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Configuration](#configuration)
- [API Documentation](#api-documentation)
  - [Authentication Endpoints](#authentication-endpoints)
  - [User Endpoints](#user-endpoints)
  - [City & Event Endpoints](#city--event-endpoints)

---

## Features

- Spotify integration for city-based music playlists
- Interactive map with reverse geolocation and manual city search
- City-specific event listings with “Save” functionality
- User authentication (signup/login/logout)
- Personalized profiles with saved events and account management
- City info facts pulled from a custom database
- Add new songs and leave city-based reviews

---

## Tech Stack

- **Frontend**: HTML, CSS, JavaScript (Vanilla + React for dynamic rendering)
- **Backend**: Node.js, Express.js
- **Database**: MongoDB
- **External APIs**: Spotify API, Leaflet.js

---


## Configuration

GeoTunes uses environment variables for sensitive data like MongoDB URI and JWT secret.

To run the server simply start the Azure VM and go to the base URL. This will automatically start the server.

Base URL: (server address removed)

---

## Spotify Integration

New accounts are redirected to spotify to connect their account to our website. This is necessary for creating playlists with integration for our project. Because the app is registered as in development with the spotify api, only accounts that we authorize are able to make api requests with our project. To test the creation feature, you can message us to add the email of your spotify account to our project's authorized users.

---

## API Documentation

### Authentication Endpoints

- `POST /api/auth/signup` – Create a new user
- `POST /api/auth/login` – Log in a user

### User Endpoints

- `GET /api/user/profile` – Retrieve user profile
- `PUT /api/user/profile` – Update user profile
- `DELETE /api/user/profile` – Delete user account
- `GET /api/user/events` – Get saved events
- `POST /api/user/events` – Save an event
- `DELETE /api/user/events/:id` – Remove a saved event

### City & Event Endpoints

- `GET /playlist?city=CityName` – Get city playlist
- `GET /info?city=CityName` – Get city information
- `GET /events?city=CityName` – Get city events

### Team
Created by Harry Hargreaves, Izik Bakhshiyev, Isaac Lee, Dure Mehmood, and Cooper Kelly in ITWS-4500 Web Science Systems Development

[Scrum Log](/miscWork/GeoTunes%20Scrum%20Backlog.pdf)

