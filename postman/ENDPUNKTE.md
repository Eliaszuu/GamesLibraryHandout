# Endpunkte des Backends (GamesLibraryHandout)

Basis-Adresse: `http://localhost:8080`. Dokumentation: `/swagger-ui.html`, OpenAPI-JSON: `/v3/api-docs`.

| Methode | Pfad | Zweck | Wichtige Antworten |
|---|---|---|---|
| GET | `/api/games` | Alle Spiele abrufen | 200 |
| GET | `/api/games/{id}` | Ein Spiel per ID abrufen | 200, 404 |
| GET | `/api/games/search?title=` | Spiele nach Titel suchen (ohne Gross-/Kleinschreibung) | 200 (auch leere Liste) |
| POST | `/api/games` | Neues Spiel anlegen | 201, 400 |
| PUT | `/api/games/{id}` | Bestehendes Spiel ändern | 200, 400, 404 |
| DELETE | `/api/games/{id}` | Spiel löschen | 204, 404 |
| GET | `/api/steam/search?term=` | Steam-Suche (Weiterleitung an Steam) | 200 |
| GET | `/api/steam/game/{appId}` | Steam-Details zu einer App-ID | 200 |

Pflichtfelder beim Anlegen/Ändern: `title` (nicht leer), `releaseDate` (nicht leer, nicht in der Zukunft).
Optional: `description`, `imageUrl`.
