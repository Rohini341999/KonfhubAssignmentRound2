# Konfhub Events Explorer

![React](https://img.shields.io/badge/React-18-61DAFB)
![API](https://img.shields.io/badge/API-Konfhub-blue)
![CSS](https://img.shields.io/badge/Styling-custom%20CSS-1572B6)

A responsive event-discovery page built for the **Konfhub frontend assignment**. It
lists hosted events from the public Konfhub API, supports text search, filters past and
upcoming events, and renders event cards with organiser details and pricing.

---

## Features

- Live event data from `https://manage-api.konfhub.com/hosted-events`.
- Search by event name or keyword.
- Toggle between **past** and **upcoming** events.
- Event cards with banner, date, venue, organiser, and price.
- Custom SVG artwork, fonts, and a responsive multi-section layout.
- Loading/empty states and a "load more" control.

## Tech stack

- React 18 (Create React App)
- Fetch API
- Bootstrap 5 (base styles)
- Custom CSS per component
- Inline SVG components for icons and illustrations

## Project structure

```
src/
├── App.js
├── ContainerPage.jsx          # data fetching + page composition
├── components/
│   ├── Navbar/
│   ├── FrontCard/             # hero + search
│   ├── SearchBar/
│   ├── Events/                # list container
│   ├── EventCard/
│   └── LoadMore/
├── svg/                       # icon components
├── fonts/                     # Caveat Brush
└── img/
```

## Run it

```bash
npm install
npm start          # http://localhost:3000
npm run build      # production build
```

No API key is required for the public hosted-events endpoint. If Konfhub changes the
response shape, update the fetch mapping in `src/ContainerPage.jsx`.

## Notes

- This is an assignment submission; the API belongs to Konfhub and may change without
  notice.
- The UI copy in the hero is placeholder text from the assignment.

## Author

**Rohini Koli**

- GitHub: [@Rohini341999](https://github.com/Rohini341999)
