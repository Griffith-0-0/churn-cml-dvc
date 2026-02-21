# Étapes suivantes pour terminer le TP MLOps

## ✅ Déjà fait
- DVC initialisé avec remote S3 (`atelier4-bucket`, eu-north-1)
- `dvc push` réussi → données et modèles dans S3
- Workflow GitHub Actions créé (`.github/workflows/ci.yml`)
- Credentials sécurisées (`.dvc/config.local` non versionné)

---

## À faire : pousser sur GitHub

### 1. Créer le dépôt sur GitHub
- Va sur [github.com/new](https://github.com/new)
- Nom du repo : `churn-cml-dvc` (ou autre)
- Ne coche pas "Add a README" (tu en as déjà un)

### 2. Ajouter le remote et pousser
```bash
git remote add origin git@github.com:<ton-username>/churn-cml-dvc.git
git push -u origin master
```

Si ta branche par défaut est `main` :
```bash
git branch -M main
git push -u origin main
```

### 3. Configurer les secrets GitHub
Dans ton repo GitHub : **Settings → Secrets and variables → Actions**

Clique sur **New repository secret** et ajoute :
| Nom | Valeur |
|-----|--------|
| `AWS_ACCESS_KEY_ID` | Ta clé IAM |
| `AWS_SECRET_ACCESS_KEY` | Ta secret key IAM |
| `AWS_DEFAULT_REGION` | `eu-north-1` |

### 4. Vérifier le pipeline
Chaque `git push` déclenchera automatiquement :
1. Récupération des données depuis S3 (`dvc pull`)
2. Entraînement du modèle (`python script.py`)
3. Push des nouveaux artefacts vers S3 (`dvc push`)
4. Publication du rapport (métriques + matrice de confusion) en commentaire

---

## En cas de problème avec `dvc push` en local

Si tu as l'erreur `'dict' object has no attribute 'upper'` :
- Utilise DVC 3.63.0 : `pip install "dvc[s3]==3.63.0"`
- Utilise les variables d'environnement au lieu de `config.local` :
  ```bash
  export AWS_ACCESS_KEY_ID="..."
  export AWS_SECRET_ACCESS_KEY="..."
  export AWS_DEFAULT_REGION="eu-north-1"
  dvc push
  ```
