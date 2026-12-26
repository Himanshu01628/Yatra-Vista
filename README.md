# YatraVista — Luxury Travel Website for India

YatraVista is a React travel-planning website concept focused on curated journeys across India. Visitors can explore destinations and trip packages, review itineraries, and use booking and custom-trip inquiry interfaces.

## Features

- Destination and travel-package discovery
- Itinerary and booking inquiry modals
- Custom-trip planner and wishlist
- Theme selection and optional ambient sound
- Express API for destinations, packages, bookings, and custom-trip requests

The project is a travel website prototype. Confirm the deployment, availability, pricing, and booking integrations before treating any itinerary as a live travel offer.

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

The document title, description, and social-sharing metadata are in `index.html`. Update them to reflect verified live content and the deployed site. Configure canonical URLs, sitemap, and robots directives only for the production domain. Search position depends on many factors and cannot be guaranteed by README or metadata changes.

## License

No license file is currently provided. Ask the repository owner before reusing code or assets.
