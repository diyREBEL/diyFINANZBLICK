# Finanzblick

Bankbuchungen (Excel-Export, z. B. Alternative Bank Schweiz) für zwei Personen auswerten: Kategorien, Monatsübersicht, Haushaltsvergleich, Budgets, Fixkosten, Steuerübersicht, Grafiken.

App: https://diyrebel.github.io/diyFINANZBLICK/

- Läuft vollständig im Browser, auch offline (Service Worker).
- Alle Daten werden lokal auf dem Gerät gespeichert und mit AES-256-GCM verschlüsselt.
  Schlüssel aus Passwort (PBKDF2-SHA-256, 600'000 Runden) oder Face ID (Passkey mit PRF, iOS 18+).
- Eine Content Security Policy verbietet der Seite jede Datenverbindung.
- Dieses Repository enthält nur den Programmcode, keine Finanzdaten.

Budget-Richtwerte: Budgetbeispiele für Familien mit 2 Kindern, Dachverband Budgetberatung Schweiz (Version 2025/2026), www.budgetberatung.ch
