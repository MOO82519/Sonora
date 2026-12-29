SONORA — Audible Creation Suite

 
An elite AI music studio web app redesigned around the official Sonora identity and integrated with Suno v6-mini (Suno's free-tier v6 model).

 

Highlights

1. Elite Brand Redesign — Warm alabaster pearl (#F6F6F4) surfaces, midnight navy (#0F2B52) wordmark inks, slate blue (#4E6684) metadata, and the signature cyan-to-magenta acoustic waveform ribbon extracted directly from the attached Sonora logo.
2. Luxury Typography — Paired Outfit (geometric display headings), Plus Jakarta Sans (refined UI & lyrics), and JetBrains Mono (studio timecodes, BPM, and model telemetry).
3. Suno v6-mini Integration — Built-in zero-dependency Node.js proxy (server.js) supporting MusicAPI (sonic-v6-mini), AI Music API (chirp-v6-mini, 30 free trial credits on signup), and any custom Suno-compatible REST endpoint, plus optional v6, v6-wild, and v6.1 selection.
4. Instant Web Audio Audition Engine — When no API key is configured, Sonora synthesizes genre-aware, tempo-synced polyphonic previews (including Hijaz scale for Arabic Fusion, Dorian for Lo-Fi/Jazz Noir, Major for Orchestral, and Synthwave arpeggios) with live spectrum visualization and offline .wav export.
5. Full Studio Workflow — Simple Prompt & Custom Lyrics modes, section markers ([Verse], [Chorus], [Bridge]), one-click genre chips, Lyrics Drawer, Remix-to-Console, Favorites, Search, and Library JSON export.
 

Note on Suno v6-mini Access

 

Suno released v6-mini on September 9, 2026 as the free-tier v6 model inside suno.com (50 song credits/day, personal/non-commercial use). Suno does not publish an official self-serve public API or open local weights. To run live programmatic v6-mini generations, configure an independent Suno-compatible provider key in .env:

cp .env.example .env

# Add MUSICAPI_KEY= sk_13d5c170e1a84593b7183f1d2644a41a or AIMUSICAPI_KEY= sk_13d5c170e1a84593b7183f1d2644a41a

 

Quick Start

npm start

 

Open http://localhost:4173 in your browser. (No npm install required — zero external dependencies.)

 

Scripts

1. npm start — Run the Sonora studio server & Suno v6-mini proxy
2. npm run dev — Run with live reload (node --watch)
3. npm run check — Syntax-check server and frontend scripts
