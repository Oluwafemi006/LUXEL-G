# LUXEL-G — Système de gestion de garage automobile

Application web de gestion pour un garage automobile : prise de rendez-vous en ligne, suivi des clients et des véhicules, interventions, stock, devis, factures et paiement en ligne.

Conçue pour **Luxury Élégance Garage** (Parakou, Bénin), de l'analyse des besoins à l'application fonctionnelle.

<p align="center"><img src="logo.png" alt="Logo LUXEL-G" width="140"></p>

---

## Fonctionnalités

**Côté client**
- Prise de rendez-vous en ligne
- Espace client avec historique des interventions sur ses véhicules
- Paiement en ligne (Mobile Money et carte via Kkiapay)

**Côté garage**
- Tableau de bord administrateur avec accès par rôles
- Gestion des clients et des véhicules
- Suivi des réparations et des visites
- Gestion du stock de pièces (import depuis Excel)
- Devis, factures en PDF et mouvements de caisse
- Facturation normalisée e-MECeF (API de la DGI Bénin, environnement de test)
- Notifications par e-mail et SMS

<!-- Captures d'écran : ajouter les images dans docs/screenshots/ puis retirer ce commentaire.

## Captures d'écran

| Prise de rendez-vous | Tableau de bord |
| --- | --- |
| ![Rendez-vous](docs/screenshots/rendez-vous.png) | ![Tableau de bord](docs/screenshots/tableau-de-bord.png) |

| Fiche client | Paiement |
| --- | --- |
| ![Fiche client](docs/screenshots/fiche-client.png) | ![Paiement](docs/screenshots/paiement.png) |
-->

## Stack technique

| Partie | Technologies |
| --- | --- |
| Backend | Python, Django 6, Django REST Framework |
| Authentification | JWT (SimpleJWT) avec rotation et révocation des jetons |
| Frontend | React, TypeScript, Vite, Tailwind CSS |
| Base de données | SQLite en développement, PostgreSQL en production |
| Paiement | Kkiapay |
| Facturation | e-MECeF (DGI Bénin) |
| E-mail et SMS | Brevo |
| Documents | PDF (ReportLab), QR codes, import Excel |
| Administration | Django Admin (Jazzmin) |

## Sécurité et qualité

- Toutes les routes de l'API exigent une authentification par défaut
- Jetons d'accès courts (30 min), rotation et liste noire des jetons de rafraîchissement
- Limitation du nombre de requêtes (throttling) et pagination globale
- Réglages de production : cookies sécurisés, HSTS, CORS restreint, `DEBUG` désactivé
- Secrets et clés d'API chargés depuis des variables d'environnement

## Lancer le projet en local

### Prérequis
- Python 3.12+
- Node.js 20+

### Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows : venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env            # puis renseigner les variables
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

- API : `http://localhost:8000/api/`
- Administration : `http://localhost:8000/admin/`

### Frontend

```bash
cd frontend
npm install
npm run dev
```

- Interface : `http://localhost:5173`

### Base de données PostgreSQL (optionnel)

Par défaut, le projet utilise SQLite. Pour PostgreSQL, renseigner dans `.env` :

```env
DB_ENGINE=django.db.backends.postgresql
DB_NAME=luxelg
DB_USER=luxelg_user
DB_PASSWORD=...
DB_HOST=localhost
DB_PORT=5432
```

## Structure du projet

```
LUXEL-G/
├── backend/
│   ├── core/          # Configuration Django
│   └── api/           # Modèles, vues, sérialiseurs, intégrations
└── frontend/          # Application React + TypeScript
```

## Conception

Analyse des besoins et modélisation UML complète : diagrammes de cas d'utilisation, de séquence, de classes, de paquetages, de déploiement et d'états-transitions.

## Auteurs

- **Eddy Boni** — développeur full-stack · [Portfolio](https://bonieddy.netlify.app) · [LinkedIn](https://www.linkedin.com/in/adj%C3%A9-oladjid%C3%A9-kenneth-eddy-boni-6794512b3/)
- **Stéphane Dohou**
