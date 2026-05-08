# OTDK – Egyetemi Rendezvényszervező Rendszer

Monorepo a backend (Laravel), admin frontend és user frontend számára.

## Technológiai stack

| Réteg | Technológia |
|---|---|
| Adatbázis | MariaDB 11 |
| Backend | PHP 8.3 + Laravel |
| Admin frontend | React + Bootstrap |
| User frontend | React + Bootstrap |

## Gyors indítás

```bash
cp backend/.env.example backend/.env
cp frontend-admin/.env.example frontend-admin/.env
cp frontend-user/.env.example frontend-user/.env

docker-compose up -d
```

| Szolgáltatás | URL |
|---|---|
| Backend API | http://localhost:8000 |
| Admin frontend | http://localhost:3001 |
| User frontend | http://localhost:3002 |

## Mappastruktúra

```
otdk/
├── backend/          # Laravel API
├── frontend-admin/   # React admin felület
├── frontend-user/    # React felhasználói felület
├── doc/              # Projektdokumentáció
├── .github/workflows # CI pipeline-ok
└── docker-compose.yml
```

## Branch stratégia (Git Flow)

- `main` – stabil, tagelt kiadások
- `develop` – aktív fejlesztés
- `feature/<ticket>-<leírás>` – új funkciók
- `release/<verzió>` – kiadás előkészítése
- `hotfix/<leírás>` – éles hibajavítás
