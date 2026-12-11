# Jet Car Rental

Jet Car Rental is a multi-page front-end prototype for a car rental website. It includes a landing page, a booking form, a popular-locations gallery, a contact form, and login and sign-up screens.

**[Open the live demo](https://akhilesh970.github.io/Car-Rental-System/)**

## Run locally

Clone the repository and open `index.html` in a browser. No build step is required. Alternatively, serve the site locally with Python 3:

```sh
git clone https://github.com/Akhilesh970/Car-Rental-System.git
cd Car-Rental-System
python -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000).

## Demo walkthrough

1. Open **Popular Locations** to browse the city gallery.
2. Open **Manage Booking** to explore the location, pickup and drop-off, and contact fields.
3. Open **Login** to switch between the login and sign-up screens.

Use fictional inputs. This static prototype demonstrates the screens and navigation. It does not authenticate users, save bookings, or send contact messages.

## Project structure

| File | Purpose |
| --- | --- |
| `index.html` | Landing page and main navigation |
| `home.html` | Jet Car Rental home page |
| `mb.html` | Booking form |
| `pop.html` | Popular locations gallery |
| `login.html` | Login and sign-up screens with inline JavaScript |
| `contact.html` | Contact form layout |
| `css/` | Page styles |

The site uses HTML, CSS, and vanilla JavaScript. Some pages load Bootstrap 4.5 and Font Awesome 4.7 from CDNs. The login stylesheet loads Poppins from Google Fonts.
