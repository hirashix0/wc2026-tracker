# 🏆 WC 2026 — Panini tracker sličica

Jednostavan tracker sličica za **Panini FIFA World Cup 2026** album (48 timova) —
označi šta **imaš**, vidi šta ti **fali** i šta **nudiš za menjanje**.
Radi **offline**, instalira se na telefon kao aplikacija. Neslužbeni fan-alat.

🔗 **Aplikacija (uživo):** https://TVOJ-NALOG.github.io/wc2026/
*(zameni „TVOJ-NALOG" i ime repo-a svojim vrednostima)*

---

## ✅ Kako se koristi

- **Imaš sličicu?** Klikni na kvadratić (ili na broj).
- **Imaš duplikate (viškove)?** U polje sa strelicama (spin box, pored kvadratića)
  upiši koliko ih daješ za menjanje — npr. 3.
- Dole se **sam pravi spisak**: šta ti fali i šta nudiš za menjanje.
- Sve se **automatski pamti** u browseru — zatvori i nastavi kad hoćeš.
- **Štampaj tabelu** = cela lista na 1 papir (A4). Sivo polje = imaš.

---

## 📱 Instalacija na telefon (ikonica na ekranu)

Otvori link aplikacije u browseru, pa:

- **Android (Chrome):** meni ⋮ → **„Instaliraj aplikaciju"** / „Dodaj na početni ekran".
- **iPhone (Safari):** dugme **Podeli** (Share) → **„Add to Home Screen"** / „Na početni ekran".

Posle toga se otvara kao prava aplikacija i **radi bez interneta**.

---

## 💾 Čuvanje i prenos podataka

- Napredak se čuva **na tom uređaju** (u browseru), zasebno za svaki telefon/računar.
- Za sigurnosnu kopiju ili prenos na drugi uređaj:
  **💾 Backup** (snimi `.json`) → na drugom uređaju **📂 Uvezi**.
- Ne radi u privatnom/incognito prozoru; nemoj „obrisati podatke sajtova".

---

## 📚 Struktura albuma

- **980 sličica** ukupno.
- **48 reprezentacija × 20** (18 igrača + foto tima + grb) = **960**, poređane po grupama A–L.
- Ostatak = **specijali** (stadioni, lopta, trofej, logo, amblem…).
- ⚠️ Broj specijala se u izvorima navodi različito (20 vs 68) i postoji zasebnih
  12 Coca-Cola promo sličica — uskladi s tvojim albumom preko „+ dodaj specijal".

---

## 🛠️ Fajlovi / održavanje

| Fajl | Uloga |
|------|------|
| `index.html` | cela aplikacija (HTML + CSS + JS u jednom fajlu) |
| `sw.js` | service worker — offline rad |
| `manifest.webmanifest` | podaci za instalaciju (ime, ikonice, boja) |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | ikonice |
| `.nojekyll` | isključuje Jekyll obradu na GitHub Pages |

**Pokretanje lokalno (za probu):**
```bash
python3 -m http.server 8000
# pa otvori http://localhost:8000/
```

**Ažuriranje aplikacije:** kad izmeniš `index.html`, u `sw.js` promeni verziju keša
(`wc2026-v1` → `wc2026-v2`) da bi telefoni povukli novu verziju.

---

## ℹ️ Napomena

Neslužbeni fan-alat. „Panini" i „FIFA World Cup" su zaštitni znakovi svojih vlasnika,
navedeni samo radi prepoznavanja. Aplikacija ne skuplja podatke — sve ostaje na tvom uređaju.

## 📄 Licenca

Kod je pod **MIT** licencom — vidi [`LICENSE`](LICENSE). Licenca pokriva samo kod,
ne i pomenute zaštitne znakove.
