# Se Poartă Cartea: site de prezentare

Site static (HTML, imagini și fonturi locale), gata pentru GitHub Pages. Nu are nevoie de server, build sau baze de date.

## Cum îl urci pe GitHub (din browser)

1. Intră pe github.com și apasă **New repository**. Dă-i un nume, de exemplu `se-poarta-cartea`, alege **Public** și apasă **Create repository**.
2. Pe pagina repo-ului apasă **uploading an existing file**.
3. **Prima încărcare (74 de fișiere):** trage în fereastră `index.html`, `README.md` și folderele `fonts`, `media` și `produse-carti`. Apasă **Commit changes**.
4. **A doua încărcare (92 de fișiere):** apasă **Add file → Upload files** și trage folderele `produse-genti` și `produse-accesorii`. Apasă **Commit changes**.

GitHub acceptă cel mult 100 de fișiere la o încărcare. De aceea folderele sunt împărțite în două tranșe.

## Cum îl publici ca site

1. În repo, mergi la **Settings → Pages**.
2. La **Source** alege **Deploy from a branch**, branch `main`, folder `/ (root)`, apoi **Save**.
3. După 1–2 minute site-ul apare la `https://NUMELE-TĂU.github.io/se-poarta-cartea/`.

## Bine de știut

- Prețurile sunt orientative, iar coșul, plata și newsletter-ul sunt demonstrative: nu trimit și nu salvează nimic.
- Dacă deschizi `index.html` direct de pe calculator, cu dublu-clic, unele browsere nu încarcă fonturile. Pe GitHub Pages totul funcționează normal.
- Structura folderelor:
  - `media/`: fotografiile de campanie și logo-ul;
  - `produse-*/`: fotografiile de produs;
  - `fonts/`: Instrument Serif și Inter Tight (licență SIL Open Font).
