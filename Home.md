# 📱 Mobil Bank – Fejlesztői dokumentáció

## 📌 Tartalomjegyzék
- [Projekt áttekintés](#projekt-áttekintés)
- [Használt technológiák](#használt-technológiák)
- [Projekt struktúrája](#projekt-struktúrája)
- [SCSS design és stíluskezelés](#scss-design-és-stíluskezelés)
- [Komponensek](#komponensek)
- [Oldalak és routing](#oldalak-és-routing)
- [Futtatás és build](#futtatás-és-build)
- [Kapcsolat](#kapcsolat)

---

## 📖 Projekt áttekintés

A **Mobil Bank** egy React + TypeScript frontend projekt, amely pénzügyi adatokat jelenít meg modern, moduláris designnal. A cél egy felhasználóbarát, kártyaalapú vizuális felület biztosítása, ahol a felhasználó figyelemmel kísérheti egyenlegét, tranzakcióit, és számláit.

---

## ⚙️ Használt technológiák

| Technológia | Funkció |
|-------------|---------|
| **React + Vite** | Komponens-alapú frontend keretrendszer és fejlesztési környezet |
| **TypeScript** | Típusbiztonságos JavaScript fejlesztés |
| **SCSS** | Moduláris stíluslapok komponensenként |
| **React Router DOM** | Navigációs útvonalak kezelése SPA-ként |

---

## 🗂️ Projekt struktúrája

A projekt forráskódja a `src/` mappában található. A mappastruktúra a Clean Architecture alapelveit követi:

```plaintext
src/
├── App.css                          # Globális stílusok az alkalmazáshoz
├── main.tsx                         # Az alkalmazás belépési pontja
├── vite-env.d.ts                    # Vite környezeti típusdefiníciók
├── assets/                          # Statikus eszközök, például képek és ikonok
│   └── react.svg                    # React logó SVG formátumban
├── components/                      # Újrafelhasználható komponensek
│   ├── common/                      # Általános, több helyen használt komponensek
│   │   ├── CardElement.tsx          # Kártya megjelenítéséhez használt komponens
│   │   ├── ContextMenu.tsx          # Kontextus menü komponens
│   │   ├── Footer.tsx               # Alkalmazás lábléc komponense
│   │   ├── hamburgerNav.tsx         # Hamburger menü navigációhoz
│   │   ├── logic.tsx                # Logikai funkciók és segédfüggvények
│   │   ├── navbar.tsx               # Navigációs sáv komponens
│   │   ├── Table.tsx                # Táblázat megjelenítéséhez használt komponens
│   │   ├── charts/                  # Diagramokhoz tartozó komponensek
│   │   │   ├── barChart.tsx         # Oszlopdiagram komponens
│   │   │   ├── combinedLineChart.tsx # Kombinált vonaldiagram komponens
│   │   │   └── pieChart.tsx         # Kördiagram komponens
│   │   ├── popups/                  # Felugró ablakok
│   │   │   ├── DeleteAccountPopu.tsx # Számla törlése felugró ablak
│   │   │   ├── DeleteRepeatableTransactionPopupProps.tsx # Ismétlődő tranzakció törlése
│   │   │   ├── NewCardPopup.tsx     # Új kártya létrehozása felugró ablak
│   │   │   ├── NewPaymentPopup.tsx  # Új fizetés felugró ablak
│   │   │   ├── NewUserPopup.tsx     # Új felhasználó hozzáadása felugró ablak
│   │   │   ├── StopRepeatableTransactionPopupProps.tsx # Ismétlődő tranzakció leállítása
│   │   │   ├── TransactionDetailsPopup.tsx # Tranzakció részletei felugró ablak
│   │   │   └── TransferPopup.tsx    # Átutalás felugró ablak
│   ├── features/                    # Funkcióspecifikus komponensek
│   │   ├── home/                    # A kezdőlaphoz tartozó komponensek
│   │   │   ├── Home_main.tsx        # A kezdőlap fő komponense
│   │   │   └── ...                  # További kezdőlap elemek
│   │   ├── profil/                  # A profil oldalhoz tartozó komponensek
│   │   │   ├── Card.tsx             # Profil kártya komponens
│   │   │   ├── Changes.tsx          # Árfolyam változások komponens
│   │   │   ├── Dashboars.tsx        # Profil dashboard fő komponense
│   │   │   ├── Profil.tsx           # Profil oldal fő komponense
│   │   │   ├── Sidebar.tsx          # Oldalsáv komponens
│   │   │   └── ...                  # További profil elemek
│   │   └── ...                      # További funkcióspecifikus komponensek
├── design/                          # Stílusfájlok (SCSS, CSS)
│   ├── common/                      # Általános stílusok
│   │   ├── CardContextMenu.scss     # Kontextus menü stílusai
│   │   ├── footer.scss              # Lábléc stílusai
│   │   ├── hamburgerNav.scss        # Hamburger menü stílusai
│   │   └── table.scss               # Táblázat stílusai
│   ├── home_page_elements/          # A kezdőlap stílusai
│   │   ├── advantages.scss          # Előnyök szekció stílusai
│   │   ├── contact.scss             # Kapcsolat szekció stílusai
│   │   ├── functions.scss           # Funkciók szekció stílusai
│   │   ├── hero.scss                # Hero szekció stílusai
│   │   ├── howItWork.scss           # Hogyan működik szekció stílusai
│   │   ├── newsLetter.scss          # Hírlevél szekció stílusai
│   │   └── tryItOut.scss            # Próbáld ki szekció stílusai
│   ├── pages/                       # Oldalspecifikus stílusok
│   │   ├── Changes.scss             # Árfolyam változások oldal stílusai
│   │   ├── commingSoon.scss         # Hamarosan oldal stílusai
│   │   ├── profil_page.scss         # Profil oldal stílusai
│   │   └── regist.scss              # Regisztráció oldal stílusai
│   └── profil_page_element/         # Profil oldal elemeinek stílusai
│       ├── card.scss                # Kártya stílusai
│       ├── dashboard.scss           # Dashboard stílusai
│       ├── profile.scss             # Profil részletek stílusai
│       └── sidebar.scss             # Oldalsáv stílusai
├── pages/                           # Oldalszintű komponensek
│   ├── Changes.tsx                  # Árfolyam változások oldal
│   ├── CommingSoon.tsx              # Hamarosan oldal
│   ├── home.tsx                     # Kezdőlap
│   ├── Profile.tsx                  # Profil oldal
│   └── regist.tsx                   # Regisztráció oldal
└── Props/                           # Típusdefiníciók és prop interfészek
    ├── AccountProp.ts               # Számla típusok
    ├── ApiProp.ts                   # API típusok
    ├── IncomeProp.ts                # Bevétel típusok
    ├── TransactionProp.ts           # Tranzakció típusok
    ├── TransferProp.ts              # Átutalási propok
    └── UserProp.ts                  # Felhasználói típusok
```

## 🎨 SCSS design és stíluskezelés

- A stílusokat modulárisan, komponensenként szervezzük a `design/` mappában.
- SCSS változók és mixinek használhatók ismétlődő stílusmintákhoz.
- Példa SCSS fájlnevek: `navbar.scss`, `card.scss`, `profile.scss`.

---

## 🧩 Komponensek

A `components/` mappában találhatók az újrafelhasználható elemek, mint például:

- `Navbar.tsx` – Navigációs sáv
- `Footer.tsx` – Lábléc
- `Card.tsx` – Stílusos információs kártya (pl. számlákhoz)
- `Chart.tsx` – Diagram komponens a pénzügyi adatokhoz

---

## 📄 Oldalak és routing

A `pages/` mappa tartalmazza az alkalmazás főbb oldalait:

- **Home.tsx** – Általános bemutatkozó oldal
- **Profile.tsx** – Profiloldal, számlák, tranzakciók és statisztikák kezelése
- **Account.tsx** – Egyes számlák részletes adatlapja

Az útvonalakat a `routes/AppRouter.tsx` kezeli, `react-router-dom` segítségével.

---

## ▶️ Futtatás és build

### Fejlesztői környezet indítása:

```bash
cd frontend
npm install
npm run dev




