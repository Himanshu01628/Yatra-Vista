# YatraVista — Luxury Travel Website for India

YatraVista is a React travel-planning website concept focused on curated journeys across India. Visitors can explore destinations and trip packages, review itineraries, and use booking and custom-trip inquiry interfaces.

**Live demo:** [yatra-vista.vercel.app](https://yatra-vista.vercel.app)

## Project context

YatraVista presents a high-end travel-planning concept centered on journeys across India, including heritage and palace stays, Himalayan routes, spiritual travel, coastal destinations, and nature-focused trips. The interface is intended to help a visitor move from inspiration to planning: discover a destination or package, inspect an itinerary, then open a booking inquiry or use the custom-trip planner. The site includes a wishlist, currency display options, theme controls, and optional ambient sound to support that immersive experience.

## Features

- Destination and travel-package discovery
- Itinerary and booking inquiry modals
- Custom-trip planner and wishlist
- Theme selection and optional ambient sound
- Express API routes for destination/package data and booking/custom-trip requests

The project is a travel website prototype. Confirm deployment data, availability, prices, itinerary details, and booking integrations before treating any page as a live travel offer or confirmed reservation.

## Tech stack

- React and Vite
- Tailwind CSS, GSAP, and Lucide React
- Node.js and Express API
- Web Audio API sound effects

## Run locally

Requirements: Node.js and npm.

Install dependencies:

```bash
npm install
```

Start the API and frontend in separate terminals:

```bash
# Terminal 1 — API
npm run server

# Terminal 2 — Vite development server
npm run dev
```

The app runs at [http://localhost:5173](http://localhost:5173); the API uses port `5000` by default. Create a production frontend build with:

```bash
npm run build
npm run preview
```

## SEO and deployment

The document title, description, keywords, and social-sharing metadata are in `index.html`. The live demo is linked above. Keep page text and metadata aligned with verified destination and package information. Configure canonical URLs, sitemap, and robots directives only for the production domain. Search position depends on many factors and cannot be guaranteed by README or metadata changes.

## License

No license file is currently provided. Ask the repository owner before reusing code or assets.
