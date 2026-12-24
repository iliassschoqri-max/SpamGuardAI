# DELIVERY ? Haytham Chaara

- R?le : Machine Learning & AI
- Branche cible : `ml`
- Package : `TEAM_DELIVERY/HAYTHAM_CHAARA/`
- Fichiers copi?s (impl?ment?s) : **26**

## 1) Ce que le membre doit pousser
Pousser uniquement les fichiers de son p?rim?tre, en conservant les chemins relatifs d'origine. Ce package contient des copies ; le membre doit appliquer/valider sur le d?p?t r?el dans sa branche.

## 2) Fichiers ? mettre ? jour dans le projet (chemin original => package)
| Chemin original (projet) | Chemin dans le package | T?che Gantt | Statut | Note |
|---|---|---|---|---|
| `ml/__init__.py` | `TEAM_DELIVERY/HAYTHAM_CHAARA/ml/__init__.py` | T1 Structure ML | implemented | Package ML |
| `ml/run_all.py` | `TEAM_DELIVERY/HAYTHAM_CHAARA/ml/run_all.py` | T2-T7 Orchestration pipeline | implemented | Lance pr?paration/entra?nement |
| `ml/common/__init__.py` | `TEAM_DELIVERY/HAYTHAM_CHAARA/ml/common/__init__.py` | T2 Utilitaires communs | implemented | Package common |
| `ml/common/data.py` | `TEAM_DELIVERY/HAYTHAM_CHAARA/ml/common/data.py` | T2 Nettoyage/pr?paration/split | implemented | Chargement/split donn?es |
| `ml/common/tracking.py` | `TEAM_DELIVERY/HAYTHAM_CHAARA/ml/common/tracking.py` | T5 Suivi exp?rimentation (MLflow) | implemented | Tracking runs |
| `ml/data/generate_datasets.py` | `TEAM_DELIVERY/HAYTHAM_CHAARA/ml/data/generate_datasets.py` | T1/T2 Audit/s?lection/g?n?ration datasets | implemented | G?n?re datasets bruts |
| `ml/data/raw/.gitignore` | `TEAM_DELIVERY/HAYTHAM_CHAARA/ml/data/raw/.gitignore` | T1 Gestion donn?es brutes | implemented | Ignore CSV bruts locaux |
| `ml/data/processed/nlp/.gitignore` | `TEAM_DELIVERY/HAYTHAM_CHAARA/ml/data/processed/nlp/.gitignore` | T2 Donn?es trait?es NLP | implemented | Ignore sorties g?n?r?es |
| `ml/data/processed/url/.gitignore` | `TEAM_DELIVERY/HAYTHAM_CHAARA/ml/data/processed/url/.gitignore` | T2 Donn?es trait?es URL | implemented | Ignore sorties g?n?r?es |
| `ml/nlp/__init__.py` | `TEAM_DELIVERY/HAYTHAM_CHAARA/ml/nlp/__init__.py` | T3/T4 Package NLP | implemented | Package NLP |
| `ml/nlp/prepare.py` | `TEAM_DELIVERY/HAYTHAM_CHAARA/ml/nlp/prepare.py` | T2/T3 Preprocessing + TF-IDF/pr?paration NLP | implemented | Pr?pare donn?es NLP |
| `ml/nlp/train.py` | `TEAM_DELIVERY/HAYTHAM_CHAARA/ml/nlp/train.py` | T4/T5 Entra?nement/?valuation NB & LR | implemented | Train/compare/export NLP |
| `ml/url/__init__.py` | `TEAM_DELIVERY/HAYTHAM_CHAARA/ml/url/__init__.py` | T6 Package URL | implemented | Package URL |
| `ml/url/prepare.py` | `TEAM_DELIVERY/HAYTHAM_CHAARA/ml/url/prepare.py` | T2/T6 Pr?paration donn?es URL | implemented | Pr?pare dataset URL |
| `ml/url/train.py` | `TEAM_DELIVERY/HAYTHAM_CHAARA/ml/url/train.py` | T5/T6 Entra?nement/?valuation URL | implemented | Train/compare/export URL |
| `backend/app/ml/url_features.py` | `TEAM_DELIVERY/HAYTHAM_CHAARA/backend/app/ml/url_features.py` | T3/T6 Extraction caract?ristiques URL (CRITIQUE partag?) | implemented | Features URL partag?es train/inf?rence |
| `backend/app/ml/artifacts/nlp/metadata.json` | `TEAM_DELIVERY/HAYTHAM_CHAARA/backend/app/ml/artifacts/nlp/metadata.json` | T7 Export mod?le NLP | implemented | M?tadonn?es export |
| `backend/app/ml/artifacts/nlp/metrics.json` | `TEAM_DELIVERY/HAYTHAM_CHAARA/backend/app/ml/artifacts/nlp/metrics.json` | T5/T7 M?triques NLP | implemented | M?triques export |
| `backend/app/ml/artifacts/nlp/model.joblib` | `TEAM_DELIVERY/HAYTHAM_CHAARA/backend/app/ml/artifacts/nlp/model.joblib` | T7 Export mod?le NLP | implemented | Mod?le export? |
| `backend/app/ml/artifacts/url/metadata.json` | `TEAM_DELIVERY/HAYTHAM_CHAARA/backend/app/ml/artifacts/url/metadata.json` | T7 Export mod?le URL | implemented | M?tadonn?es export |
| `backend/app/ml/artifacts/url/metrics.json` | `TEAM_DELIVERY/HAYTHAM_CHAARA/backend/app/ml/artifacts/url/metrics.json` | T5/T6/T7 M?triques URL | implemented | M?triques export |
| `backend/app/ml/artifacts/url/model.joblib` | `TEAM_DELIVERY/HAYTHAM_CHAARA/backend/app/ml/artifacts/url/model.joblib` | T7 Export mod?le URL | implemented | Mod?le export? |
| `params.yaml` | `TEAM_DELIVERY/HAYTHAM_CHAARA/params.yaml` | T2-T6 Param?tres pipeline (partag? DevOps) | implemented | Hyperparam?tres/repro |
| `dvc.yaml` | `TEAM_DELIVERY/HAYTHAM_CHAARA/dvc.yaml` | T2-T7 Pipeline DVC (partag? DevOps) | implemented | Stages DVC |
| `dvc.lock` | `TEAM_DELIVERY/HAYTHAM_CHAARA/dvc.lock` | T5/T7 Verrou pipeline DVC | implemented | Lock DVC |
| `docs/MLOPS.md` | `TEAM_DELIVERY/HAYTHAM_CHAARA/docs/MLOPS.md` | T5/T7 Documentation MLOps (partag?) | implemented | Doc MLOps |

## 4) Fichiers partag?s / coordination
- `ml/data/raw/.gitignore` : partag? avec SOUFIANE_TAZI_CHERTI. Coordonner avant modification.
- `backend/app/ml/url_features.py` : partag? avec ILIASSE_CHOQRI. CRITIQUE: partag? ML (train) + Backend (inf?rence). Toute modif = coordination Iliasse/Haytham + revalidation mod?les.
- `backend/app/ml/artifacts/nlp/metadata.json` : partag? avec ILIASSE_CHOQRI. Coordonner avant modification.
- `backend/app/ml/artifacts/nlp/metrics.json` : partag? avec ILIASSE_CHOQRI. Coordonner avant modification.
- `backend/app/ml/artifacts/nlp/model.joblib` : partag? avec ILIASSE_CHOQRI. Coordonner avant modification.
- `backend/app/ml/artifacts/url/metadata.json` : partag? avec ILIASSE_CHOQRI. Coordonner avant modification.
- `backend/app/ml/artifacts/url/metrics.json` : partag? avec ILIASSE_CHOQRI. Coordonner avant modification.
- `backend/app/ml/artifacts/url/model.joblib` : partag? avec ILIASSE_CHOQRI. Coordonner avant modification.
- `params.yaml` : partag? avec SOUFIANE_TAZI_CHERTI. Haytham + DevOps (reproductibilit?).
- `dvc.yaml` : partag? avec SOUFIANE_TAZI_CHERTI. DevOps + Haytham (pipeline).
- `dvc.lock` : partag? avec SOUFIANE_TAZI_CHERTI. G?n?r? par DVC; partag? ML/DevOps.
- `docs/MLOPS.md` : partag? avec SOUFIANE_TAZI_CHERTI. Coordonner avant modification.

## 5) Commandes Git exactes (? ex?cuter par le membre, sans push automatique)
```powershell
git fetch origin --prune
git switch ml  # si la branche n'existe pas localement: git switch -c ml origin/ml (ou depuis main)
git pull --ff-only origin ml  # si la branche distante existe
```
Copier/valider ensuite uniquement les fichiers de ce package vers les m?mes chemins dans le d?p?t, puis :
```powershell
git status --short
git add "ml/__init__.py"
git add "ml/run_all.py"
git add "ml/common/__init__.py"
git add "ml/common/data.py"
git add "ml/common/tracking.py"
git add "ml/data/generate_datasets.py"
git add "ml/data/raw/.gitignore"
git add "ml/data/processed/nlp/.gitignore"
git add "ml/data/processed/url/.gitignore"
git add "ml/nlp/__init__.py"
git add "ml/nlp/prepare.py"
git add "ml/nlp/train.py"
git add "ml/url/__init__.py"
git add "ml/url/prepare.py"
git add "ml/url/train.py"
git add "backend/app/ml/url_features.py"
git add "backend/app/ml/artifacts/nlp/metadata.json"
git add "backend/app/ml/artifacts/nlp/metrics.json"
git add "backend/app/ml/artifacts/nlp/model.joblib"
git add "backend/app/ml/artifacts/url/metadata.json"
git add "backend/app/ml/artifacts/url/metrics.json"
git add "backend/app/ml/artifacts/url/model.joblib"
git add "params.yaml"
git add "dvc.yaml"
git add "dvc.lock"
git add "docs/MLOPS.md"
git diff --staged --name-only
# Commit(s) recommand?(s) (adapter au travail r?el effectu?) :
git commit -m "chore(ml): add dataset generation and preparation pipeline"
git commit -m "feat(ml): train and evaluate NLP spam classifiers"
git commit -m "feat(ml): train and evaluate URL phishing classifier"
git commit -m "feat(ml): export model artifacts and tracking metadata"
git push -u origin ml
```

## 6) V?rifications avant push
- `dvc repro` (si donn?es disponibles) ou ex?cuter `python -m ml.run_all` selon environnement.
- V?rifier coh?rence `url_features.py` et artefacts.
- Aucun `.env`, DB locale, `node_modules`, `.venv`, `mlruns` ou cache ne doit ?tre commit?.
