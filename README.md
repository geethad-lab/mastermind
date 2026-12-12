# Chill Check

*Know your pour. Own your recovery.*

A web app that helps young adults in India understand their drinking without judgement: a short survey, a drinks catalogue, a drink impact report, a blood report reader, a recovery plan, a spend tracker, a healthy kitchen list and sample group insights. Available in English and Hindi (beta).

> **Consumption of alcohol is injurious to health.** This app is for education and harm reduction. It does not encourage drinking, does not diagnose any condition and is not a substitute for a doctor. Do not drive after drinking.

## Run it

It is one self-contained page. No build step, no server, no keys.

- Open `index.html` in a browser, or
- run `python3 -m http.server 8000` in this folder and visit http://localhost:8000

## Notes

- Everything you enter stays in your browser (local storage). Nothing is uploaded.
- The Group insights numbers, sample transactions and sample blood report are **made up** for demonstration.
- Blood alcohol figures are rough estimates (Widmark formula) and must never be used to decide whether to drive.
- Hindi text is a beta and needs review by a native reader and a doctor or dietitian before real use.
- Not yet built: automatic blood report reading, PDF statements and account linking, pantry scanning, doctor connection, real survey storage and organiser login.

## Third-party material

- Fonts: Bitter, Inter, Noto Sans Devanagari (SIL Open Font License), loaded from Google Fonts.
- qrcode-generator 2.0.4 by Kazuhiko Arase (MIT licence), embedded in `index.html`.
- The bar photo on the home banner is embedded in `index.html`. Confirm you have the right to use it before making the repository public.
