# Prompt – BL-002 Környezeti konfiguráció kialakítása

A következő projekt környezeti konfigurációját kell megtervezni.

## Projekt kontextus
A rendszer stackje:
- MariaDB
- Laravel backend
- React + Bootstrap admin frontend
- React + Bootstrap user frontend

A fejlesztéshez legalább az alábbi környezetekkel számolunk:
- local / development
- test
- production

## Feladat
Készíts részletes javaslatot a projekt környezeti konfigurációjára.

## Elvárások
A válaszod tartalmazza:
- milyen `.env` változók szükségesek a Laravel backendhez,
- milyen `.env` változók szükségesek az admin React alkalmazáshoz,
- milyen `.env` változók szükségesek a user React alkalmazáshoz,
- hogyan érdemes elkülöníteni a local, test és production környezeteket,
- milyen titkos adatokat kell külön kezelni,
- milyen konfigurációkat érdemes verziókezelésben tartani és mit nem,
- egy javasolt minta `.env.example` struktúrát.

## Kimenet formátuma
A válasz legyen tagolt, és tartalmazzon:
- backend env lista,
- admin env lista,
- user frontend env lista,
- környezetenkénti ajánlások,
- biztonsági javaslatok.
