# Royal Heritage Hotel — Static Prototype

A single-file hotel-site prototype with rooms, amenities, a gallery lightbox, a hero slider, and booking-form UI.

## Code map

- [index.html](<index.html>)

## Run locally

~~~sh
git clone https://github.com/Anant23452/HotleWeb.git
cd HotleWeb
python -m http.server 8000
~~~

Open http://localhost:8000. Any static HTTP server is suitable; no npm build is required. If the page loads fonts, images, or libraries from a CDN, those resources need network access.

## Scope and credits

The booking form runs in the browser and does not send a request, reserve a room, or take payment. Hotel details and offers shown in this prototype should be treated as sample content.

## Next improvement

Replace sample content with verified business information, then connect a real enquiry workflow if the project is used by a hotel.

No automated browser or accessibility test suite is included. Check the actual page before making performance or accessibility claims.
