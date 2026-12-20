# MileZero: a recommended hospital at every kilometre stone

Static web app plus small serverless API routes. Mile, the voice guide (Tamil / Hindi / English),
uses Gnani Prisma (speech-to-text) and Gnani Timbre (text-to-speech). If the key or the service
is unavailable, it falls back to the browser's own voice, so the demo never goes silent.

## Structure
- public/index.html  - landing story, console, Mile voice guide (single file)
- api/stt.js         - microphone WAV -> Gnani Prisma -> transcript
- api/tts.js         - text -> Gnani Timbre -> audio
- api/status.js      - tells the page whether voice is configured (never returns the key)
- local-server.js    - local dev server (http://localhost:8000)
- vercel.json, package.json, .env.example, .gitignore

## Run locally
1. Install Node.js 20+.
2. Copy .env.example to .env.local and put your real GNANI_API_KEY in it.
3. npm start, then open http://localhost:8000

## Deploy on Vercel (needs the API routes, so not a static drag-and-drop)
1. npx vercel login
2. npx vercel   (Framework: Other, build command: blank, output directory: blank)
3. Vercel dashboard > Project > Settings > Environment Variables: add GNANI_API_KEY
   (Production, Preview, Development).
4. npx vercel --prod
5. Open the https URL on your phone. The mic only works on https or localhost.

## Notes
- Tap the mic to start recording, tap again to stop (auto-stops at 20 s).
- Never put a real key in the zip or in GitHub. .gitignore already excludes .env files.
- The QR is real and scannable. It encodes https://milezero-two.vercel.app/?m=544-0NN.<signature>
  (a plain query link, so it needs no server rewrite). The page opens that stone in the console.
  The older /m/<id> form still works through the rewrite in vercel.json.
  A wrong signature shows a "may be forged" warning; an unknown stone tells the user to call 108/112.
- Call buttons (108, 112, hospital) open a confirm sheet, then the phone dialer (tel:). The user still presses call.
- Directions opens Google Maps driving directions. Hospitals in the HOSP list in public/index.html are SAMPLE
  data: add real "lat" and "lng" fields (and real phone numbers) to each hospital before field use,
  otherwise Maps searches by hospital name.
