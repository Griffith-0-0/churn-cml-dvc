# Résumé du TP MLOps – Churn Detection

**Projet :** churn-cml-dvc  
**Objectif :** Mettre en place un pipeline MLOps complet avec DVC, S3, GitHub Actions et CML.

---

## 1. Vue d'ensemble

### Objectif du TP
Construire une chaîne MLOps qui :
- **Versionne** le code (Git), les données et modèles (DVC + S3)
- **Ré-entraîne** automatiquement le modèle à chaque push
- **Publie** un rapport (métriques + matrice de confusion) via CML

### Outils utilisés

| Outil | Rôle |
|-------|------|
| **Git** | Versionner le code source |
| **DVC** | Versionner les gros fichiers (data, modèles) sans les stocker dans Git |
| **AWS S3** | Stockage distant des artefacts ML |
| **GitHub Actions** | Pipeline CI/CD automatique |
| **CML** | Publication de rapports en commentaires GitHub |

---

## 2. Architecture du flux

```
[Dev local]                    [Cloud]
    |                              |
    |  git push                    |
    +------------------------------> GitHub
                                        |
                                        v
                              [GitHub Actions]
                                        |
    1. Checkout code                    |
    2. dvc pull <----------------------+---- S3 (données, modèles)
    3. python script.py (entraînement)
    4. dvc add + dvc push ------------>+---- S3 (nouveaux artefacts)
    5. CML report (commentaire)
```

---

## 3. Étapes réalisées

### Étape 1 : AWS

1. **Bucket S3** : `atelier4-bucket` (région `eu-north-1`)
   - Chemin DVC : `s3://atelier4-bucket/dvc-storage`

2. **Utilisateur IAM** : `dvc-ci-user`
   - Accès programmatique uniquement (Access Key)

3. **Policy IAM** :
   - `s3:ListBucket` sur le bucket
   - `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject` sur `dvc-storage/*`

4. **Credentials** : Access Key ID + Secret Access Key (40 caractères)

---

### Étape 2 : DVC en local

1. **Initialisation** :
   ```bash
   git init
   dvc init
   ```

2. **Remote S3** :
   ```bash
   dvc remote add -d myremote s3://atelier4-bucket/dvc-storage
   dvc remote modify myremote region eu-north-1
   ```

3. **Credentials** :
   - Option A : variables d'environnement (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_DEFAULT_REGION`)
   - Option B : `.dvc/config.local` (non versionné, dans `.gitignore`)

4. **Tracking** :
   ```bash
   python script.py          # Génère data/, models/, metrics.txt, conf_matrix.png
   dvc add data models      # Crée data.dvc, models.dvc
   git add data.dvc models.dvc
   dvc push                 # Envoie les blobs vers S3
   ```

**Important :** Git versionne `data.dvc` et `models.dvc` (métadonnées), pas `data/` et `models/` (fichiers lourds).

---

### Étape 3 : GitHub

1. **Dépôt** : création du repo et `git push`

2. **Secrets** (Settings → Secrets and variables → Actions) :
   - `AWS_ACCESS_KEY_ID`
   - `AWS_SECRET_ACCESS_KEY`
   - `AWS_DEFAULT_REGION` = `eu-north-1`

3. **Sécurité** : les credentials ne doivent jamais être dans le code ou dans `.dvc/config` versionné.

---

### Étape 4 : Pipeline GitHub Actions

Fichier : `.github/workflows/ci.yml`

**Déclenchement :** à chaque `push`

**Étapes :**
1. **Checkout** : récupération du code
2. **Setup Python 3.11** : environnement Python
3. **Setup CML** : outil de rapports
4. **Install deps** : `requirements.txt` + `dvc[s3]==3.63.0`
5. **DVC pull** : récupération de `data/` et `models/` depuis S3
6. **Train** : `python script.py` → entraînement, `metrics.txt`, `conf_matrix.png`
7. **DVC add + push** : mise à jour des artefacts et envoi vers S3
8. **CML report** : publication du rapport en commentaire

---

## 4. Projet ML (script.py)

### Données
- **Dataset** : prédiction du churn client (`data/dataset.csv`)
- **Target** : `Exited` (0/1)

### Préprocessing
- Suppression de colonnes inutiles (RowNumber, CustomerId, Surname)
- Filtrage des âges > 80
- Pipelines : imputation, scaling, OneHotEncoder
- Gestion du déséquilibre : class weights, SMOTE

### Modèles
- **LogisticRegression** avec 3 variantes :
  1. Sans gestion du déséquilibre
  2. Avec class weights
  3. Avec SMOTE (oversampling)

### Outputs
- `models/*.pkl` : modèles sauvegardés
- `metrics.txt` : F1-score train/validation
- `conf_matrix.png` : matrice de confusion combinée

---

## 5. Structure du projet

```
churn-cml-dvc/
├── .dvc/
│   ├── config          # Remote S3 (sans credentials)
│   └── config.local    # Credentials (gitignore)
├── .github/workflows/
│   └── ci.yml          # Pipeline CI/CD
├── data/
│   └── dataset.csv     # Données (DVC, pas dans Git)
├── models/             # Modèles (DVC, pas dans Git)
├── data.dvc            # Pointeur DVC vers data/
├── models.dvc          # Pointeur DVC vers models/
├── script.py           # Entraînement
├── requirements.txt    # Dépendances ML
├── metrics.txt        # Métriques générées
└── conf_matrix.png    # Matrice de confusion
```

---

## 6. Points importants à retenir

### DVC
- **`dvc add`** : crée des fichiers `.dvc` (métadonnées) et ignore les gros fichiers dans Git
- **`dvc push`** : envoie les blobs vers le remote (S3)
- **`dvc pull`** : récupère les blobs depuis le remote
- Les credentials AWS ne doivent pas être dans `.dvc/config` versionné

### CI/CD
- Les secrets sont injectés via variables d'environnement
- `dvc pull` doit réussir avant `script.py` (sinon `data/dataset.csv` manque)
- CML utilise `GITHUB_TOKEN` pour publier les commentaires

### Problèmes courants
- **403 Forbidden** : credentials AWS incorrects ou policy IAM trop restrictive
- **`'dict' object has no attribute 'upper'`** : utiliser DVC 3.63.0 et éviter les conflits avec `awscli`/`botocore`
- **FileNotFoundError data/dataset.csv** : `dvc pull` a échoué (vérifier les secrets GitHub)

---

## 7. Commandes utiles

```bash
# Local
dvc status
dvc push
dvc pull

# Vérifier la config DVC
dvc config -l
dvc remote list
```

---

## 8. Flux complet (résumé)

1. **Local** : modification du code → `git add` → `git commit` → `git push`
2. **GitHub Actions** : déclenchement du workflow
3. **DVC pull** : récupération des données et modèles depuis S3
4. **Entraînement** : exécution de `script.py`
5. **DVC push** : envoi des nouveaux artefacts vers S3
6. **CML** : publication du rapport en commentaire

**Résultat :** boucle MLOps reproductible et traçable.
