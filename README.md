<h1 align="center">🏥 RehabFinder</h1>

<p align="center">
  <b>Find rehabilitation centres across Malaysia and Thailand on a map,<br>
  and follow guided rehab exercise videos at home.</b>
</p>

<p align="center">
  <a href="https://rehab-finder-2025.vercel.app/"><img src="https://img.shields.io/badge/live-demo-2563EB?logo=vercel&logoColor=white" alt="Live demo"></a>
  <img src="https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white" alt="Next.js 16">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React 19">
  <img src="https://img.shields.io/badge/Supabase-Postgres-3FCF8E?logo=supabase&logoColor=white" alt="Supabase">
  <img src="https://img.shields.io/badge/Google%20Maps-API-4285F4?logo=googlemaps&logoColor=white" alt="Google Maps">
</p>

---

## ✨ Features

**For patients and families**
- 🔎 **Search and filter 1,100+ centres** across Malaysia and Thailand
- 🗺️ **Interactive map** of centres (Google Maps), with a detail page for each centre
- 🎥 **Exercise video library** grouped by body area (for example arm and hand)
- ✉️ Contact form and resources pages

**Admin tools for keeping the data clean**
- 📥 **Bulk import** from Excel or CSV (SheetJS)
- 📍 **Geocoding utility** to turn addresses into map coordinates
- ✅ **Google Places verification** to check centres against live listings
- 🧹 **Duplicate cleanup** and a **data-quality dashboard**
- 📬 Contact-submission inbox, behind an admin login

## 🛠️ Tech stack

| Layer | Tools |
|---|---|
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS, lucide-react |
| Data | Supabase (Postgres) |
| Maps | Google Maps JavaScript API, Google Places (via a server route) |
| Import | SheetJS (`xlsx`) |
| Hosting | Vercel |

## 🚀 Run locally

```bash
git clone https://github.com/BryonSavero23/RehabFinder.git
cd RehabFinder
npm install
```

Create `.env.local`:

```bash
NEXT_PUBLIC_SUPABASE_URL=...
NEXT_PUBLIC_SUPABASE_ANON_KEY=...
NEXT_PUBLIC_GOOGLE_MAPS_API_KEY=...
```

```bash
npm run dev     # http://localhost:3000
```

## 📁 Structure

```text
src/
├── app/
│   ├── centres/                 browse + centre detail pages
│   ├── admin/                   import, geocoding, data quality, duplicates, inbox
│   ├── api/google-places/       server-side Places lookup
│   └── about/, contact/
├── components/                  map, importer, geocoder, Places verifier, videos
├── data/exerciseVideos.ts       exercise video catalogue
└── lib/                         Supabase client, Maps loader, types
```

## 🗺️ Roadmap

- **Phase 1:** rehabilitation centres database ✅
- **Phase 2:** exercise videos ✅

---

<p align="center">Built by <a href="https://github.com/BryonSavero23">Bryon Savero</a></p>
