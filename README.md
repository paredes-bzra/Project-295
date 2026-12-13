# Samuel's Kleiderverleih

Webshop für Kleidung mit eigenem Backend und Frontend.

**Live-Demo:** https://project-295.vercel.app

## Technik

- **Backend:** Next.js (API-Routen) mit TypeScript, im Ordner `backend`
- **Frontend:** TypeScript mit Vite, im Ordner `frontend`
- **Datenbank:** NeDB (dateibasiert)
- **Sicherheit:** Passwörter werden mit bcryptjs gehasht, Eingaben mit zod geprüft
- **Veröffentlichung:** Vercel (Frontend und Backend als zwei Projekte)

## Funktionen

- Registrierung und Login
- Produkte in vier Kategorien: Schuhe, Hosen, Pullover, Mützen (Preise in CHF)
- API für Produkte, Likes und Notizen

## API-Routen (Backend)

| Route | Methode | Zweck |
|---|---|---|
| `/api/products` | GET | Liste aller Produkte |
| `/api/users/register` | POST | Neuen Benutzer registrieren |
| `/api/users/login` | POST | Benutzer einloggen |
| `/api/likes` | – | Likes zu Produkten |
| `/api/notes` | – | Notizen |

## Lokal starten

```bash
# Backend
cd backend
npm install
npm run dev

# Frontend (zweites Terminal)
cd frontend
npm install
npm run dev
```

## Hinweis zur Datenbank

Auf Vercel darf der Server nur in den temporären Speicher (`/tmp`) schreiben. Registrierte Konten der Demo bleiben deshalb nicht dauerhaft erhalten. Lokal speichert NeDB die Daten im Ordner `backend/data`. Für einen echten Betrieb wäre eine gehostete Datenbank nötig.
