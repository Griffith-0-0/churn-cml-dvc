## Churn Detection with CML & DVC Tools

- Using different approaches for solving imbalanced dataset
- Using different algorithms (LogisticRegression, class weights, SMOTE)

---

## MLOps Setup (DVC + S3 + GitHub Actions)

### Prérequis
- Bucket S3 `atelier4-bucket` (région eu-north-1)
- Utilisateur IAM `dvc-ci-user` avec policy S3
- Secrets GitHub : `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION`

### DVC local
```bash
# Installer les dépendances
pip install "pathspec<1.0.0"  # Fix compatibilité DVC / pathspec 1.0+
pip install -r requirements.txt
pip install "dvc[s3]==3.63.0"

# Configurer les credentials (option A : variables d'environnement)
export AWS_ACCESS_KEY_ID="..."
export AWS_SECRET_ACCESS_KEY="..."
export AWS_DEFAULT_REGION="eu-north-1"

# Ou option B : copier setup-aws-env.sh.example en setup-aws-env.sh
# Puis : source setup-aws-env.sh

# Push des artefacts vers S3
dvc push
```

---

## DVC Installation (référence)
``` bash
pip install dvc
pip install dvc-gdrive  # for using gdrive
```

### Git
``` bash
git init
git add .
git commit -m "initial commit"
git remote add origin <ssh or http link>
git push
git status
```

### DVC
``` bash
dvc init
dvc add data.csv
dvc remote add --default myremote gdrive://<fodler-id> # if using gdrive
dvc push
dvc status
dvc doctor
```


``` bash
# find the default.json file credentials
C:\Users\YourUsername\AppData\Local
```
