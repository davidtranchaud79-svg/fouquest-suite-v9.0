# Fouques’t Suite v9.0 (Starter Pack)

PWA (GitHub Pages) pilotée par Google Sheets (Apps Script).

## 🚀 Démarrage rapide

1) **Créer le classeur Google Sheets** et ses onglets (ou importer les CSV de `data-templates/`).
2) Ouvrir **Extensions → Apps Script** et coller `backend/Code.gs`. Mettre à jour `SPREADSHEET_ID`.
3) **Déployer** en tant qu’Application Web (exécuter en tant que vous, accessible à tous possédant le lien).
4) Copier l’URL du webapp et la coller dans `src/api.js` (`BASE_URL`).
5) Pousser ce dossier sur un repo GitHub, activer **Pages** (branche `gh-pages` via workflow).

## 🔑 Sécurité
- Option **clé API** (`REQUIRE_API_KEY=true` dans Code.gs) + entête `X-API-Key` côté frontend.
- Logs d’erreurs dans l’onglet `Logs_Erreurs`.

## 📦 Modules inclus
- Pertes journalières
- Inventaire journalier (templates depuis `Templates_Journalier`)
- Inventaire mensuel (workflow)
- Recettes (index + scaling + production → mouvements)
- Rapports (génération PDF via Drive)

## 🧱 Tech
- Front: HTML + TailwindCSS + Alpine.js + Chart.js
- Backend: Google Apps Script
- Hosting: GitHub Pages + GitHub Actions
