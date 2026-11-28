# FinOps Platform – AWS Cost Optimization & Automation

## Présentation

FinOps Platform est une application web permettant de surveiller, analyser et optimiser les coûts liés aux ressources Cloud AWS.

La plateforme centralise les données de consommation AWS, détecte les anomalies, identifie les ressources sous-utilisées et génère des recommandations d'optimisation.

Elle intègre également un système d'automatisation contrôlée avec validation humaine pour les actions autorisées sur les ressources de test.

## Objectifs

- Collecter les données de coûts et d'utilisation AWS.
- Centraliser les informations dans une base de données.
- Détecter les anomalies et les dépenses inhabituelles.
- Identifier les ressources sous-utilisées.
- Générer des recommandations d'optimisation.
- Calculer les économies potentielles.
- Automatiser certaines actions avec validation humaine.

## Périmètre V1

La première version prend en charge :

- AWS comme fournisseur Cloud.
- AWS Cost Explorer.
- Amazon CloudWatch.
- Amazon EC2.
- Les fichiers CSV et JSON pour les tests.
- PostgreSQL pour le stockage.
- Une API REST avec FastAPI.
- Un mécanisme d'automatisation limité aux ressources de test autorisées.

## Technologies

- Python
- FastAPI
- PostgreSQL
- SQLAlchemy
- Alembic
- Boto3
- Docker / Docker Compose
- Terraform
- Pytest

## Architecture du projet

```text
finops-platform/
├── src/finops/
│   ├── collecte/
│   ├── etl/
│   ├── analyse/
│   ├── automation/
│   ├── api/
│   ├── database/
│   └── core/
├── frontend/
├── migrations/
├── tests/
├── infra/
├── data/
├── docs/
├── .env.example
├── docker-compose.yml
├── requirements.txt
├── pyproject.toml
└── README.md
```

## Installation

### 1. Cloner le projet

```bash
git clone <URL_DU_DEPOT>
cd finops-platform
```

### 2. Créer un environnement virtuel

```bash
python -m venv .venv
```

Activer sous Windows :

```powershell
.venv\Scripts\Activate.ps1
```

Activer sous Linux :

```bash
source .venv/bin/activate
```

### 3. Installer les dépendances

```bash
pip install -r requirements.txt
```

### 4. Configurer les variables d'environnement

```bash
cp .env.example .env
```

Sous PowerShell :

```powershell
Copy-Item .env.example .env
```

Compléter les paramètres nécessaires avant le démarrage.

### 5. Lancer l'application

Après configuration de la base PostgreSQL :

```bash
uvicorn finops.api.main:app --reload --app-dir src
```

Documentation interactive de l'API :

```text
http://127.0.0.1:8000/docs
```

## Tests

Exécuter les tests :

```bash
pytest
```

Exécuter les tests avec couverture :

```bash
pytest --cov=finops
```

## Sécurité

- Ne jamais versionner les fichiers `.env`.
- Ne jamais intégrer de clés AWS directement dans le code.
- Utiliser des permissions IAM minimales.
- Limiter les actions automatisées aux ressources de test autorisées.
- Exiger une approbation humaine avant toute action.

## Documentation

La documentation technique est disponible dans `docs/` :

- `ARCHITECTURE.md` : architecture logicielle.
- `DATABASE.md` : conception de la base de données.
- `API.md` : documentation des endpoints.
- `DESIGN_PATTERNS.md` : Design Patterns utilisés.
- `CONTRIBUTING.md` : règles de contribution.

## Statut du projet

**Version :** 0.1.0 – Initialisation

Le projet est actuellement en phase de conception et de mise en place de son architecture technique.

## Licence

À définir.