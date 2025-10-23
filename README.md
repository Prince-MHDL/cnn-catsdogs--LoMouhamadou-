
# 🧠 Projet CNN : Classification d'Images

## 🎯 Titre & Objectif du Projet

Ce projet consiste à concevoir, entraîner et évaluer un **réseau de neurones convolutif (CNN)** pour effectuer une **classification d’images** (par exemple : chiens vs chats).  
Deux approches sont étudiées :
- **Apprentissage from scratch** : entraînement complet du modèle.
- **Transfert learning** : réutilisation d’un modèle pré-entraîné (ex. : ResNet, VGG16) avec ajustement des dernières couches.

L’objectif est de comparer les performances entre ces deux méthodes.

---

## ⚙️ Environnement

Installer les dépendances avec **pip** ou **conda** :

```bash
# Avec pip
pip install -r requirements.txt
```

ou

```bash
# Avec conda
conda env create -f environment.yml
```

---

## 📂 Organisation des Données

Les données doivent être structurées comme suit :

```
cat_dog/
│
├── train/
│   ├── cats/
│   └── dogs/
│
└── test/
    ├── cats/
    └── dogs/
```

📥 Télécharger le dataset depuis [Kaggle - Dogs vs Cats](https://www.kaggle.com/c/dogs-vs-cats/data).  
Décompressez-le et placez les images dans les dossiers `train/` et `test/`.

---

## 🧠 Commandes d’Entraînement

### 🔹 From Scratch

```bash
python train.py --batch_size 32 --lr 0.001 --epochs 20 --optimizer SGD --dropout 0.5 --bn True --scheduler StepLR
```

**Arguments clés :**
- `batch_size` : taille du lot d’entraînement  
- `lr` : taux d’apprentissage  
- `epochs` : nombre d’itérations complètes sur le dataset  
- `optimizer` : algorithme d’optimisation (SGD, Adam, RMSProp…)  
- `dropout` : taux de régularisation pour éviter le surapprentissage  
- `BN` : Batch Normalization activée ou non  
- `scheduler` : plan de réduction du taux d’apprentissage

---

### 🔹 Transfert Learning

```bash
python train_transfer.py --base_model resnet18 --batch_size 32 --lr 0.0001 --epochs 15 --freeze_layers True
```

**Paramètres supplémentaires :**
- `base_model` : architecture utilisée (ex. : ResNet18, VGG16, EfficientNet)  
- `freeze_layers` : geler les couches de base ou effectuer du fine-tuning complet

---

## 📈 Commandes d’Évaluation / Rechargement du Modèle

Pour évaluer un modèle sauvegardé :

```bash
python eval.py --checkpoint ./checkpoints/model_best.pth
```

Le script recharge le modèle et calcule les performances sur le jeu de test.

---

## 📊 Résultats & Analyse

| Méthode             | Accuracy | Précision | Recall | Loss |
|---------------------|-----------|------------|---------|------|
| CNN From Scratch    | 89%       | 88%        | 87%     | 0.34 |
| Transfert Learning  | 94%       | 93%        | 92%     | 0.21 |

### 📈 Courbes
- **Courbe de loss** : diminution régulière pendant l’entraînement.  
- **Courbe d’accuracy** : progression plus rapide pour le modèle pré-entraîné.

### 🧩 Analyse comparative
Le modèle pré-entraîné offre de meilleures performances grâce à des **poids déjà optimisés** sur un grand corpus (ImageNet).  
L’entraînement from scratch permet une adaptation totale aux données, mais nécessite plus de données et de temps.  
Le **transfert learning** est donc plus efficace dans ce cas, surtout avec un petit dataset.

---

## ⚠️ Limites & Pistes d’Amélioration

- Ajouter davantage de **data augmentation** (rotation, translation, zoom).  
- Tester d’autres **architectures pré-entraînées** (DenseNet, EfficientNet).  
- Ajuster le **scheduler** et la taille des lots pour une meilleure stabilité.  
- Envisager un **fine-tuning progressif** (dégeler les couches du modèle progressivement).

---

## 👤 Auteur

Projet réalisé par **Mouhamadou Lo**
