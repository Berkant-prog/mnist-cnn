# 🧠 Reconnaissance de chiffres manuscrits avec un CNN (MNIST)

## 📌 Description
Ce projet consiste à développer un **réseau de neurones convolutionnel (CNN)** capable de reconnaître automatiquement des **chiffres manuscrits (0 à 9)** à partir d’images en niveaux de gris.

Le projet s’appuie sur le jeu de données **MNIST**, un benchmark classique en vision par ordinateur et en deep learning.

---

## 🎯 Objectifs
- Comprendre le fonctionnement d’un **CNN appliqué à la classification d’images**
- Mettre en place un pipeline complet :
  - chargement des données
  - prétraitement
  - entraînement
  - évaluation
- Analyser les performances et les erreurs du modèle

---

## 📊 Jeu de données
- **Dataset** : MNIST (via TensorFlow)
- **Nombre d’images** :
  - 60 000 images d’entraînement
  - 10 000 images de test
- **Format** :
  - images 28×28 pixels
  - niveaux de gris (1 canal)
- **Classes** : chiffres de 0 à 9

---

## 🧠 Modèle utilisé
Réseau de neurones convolutionnel (CNN) composé de :
- 2 couches convolutionnelles (Conv2D + ReLU)
- 2 couches de MaxPooling
- 1 couche Dense intermédiaire
- 1 couche de sortie avec Softmax

---

## ⚙️ Prétraitement
- Normalisation des pixels (`0–255 → 0–1`)
- Reshape des images en `(28, 28, 1)`
- Labels conservés sous forme d’entiers (loss : `sparse_categorical_crossentropy`)

---

## 🏋️ Entraînement
- Optimiseur : Adam
- Fonction de perte : Sparse Categorical Crossentropy
- Métrique : Accuracy
- Epochs : 5
- Batch size : 128
- Validation split : 10 %

---

## 📈 Résultats
- **Accuracy sur le jeu de test** : ~99 %
- Le modèle généralise bien, avec peu de surapprentissage.
- Les erreurs observées concernent principalement des chiffres manuscrits ambigus (ex : 2/5/7).

---

## 🧪 Évaluation
- Accuracy sur le jeu de test
- Matrice de confusion
- Visualisation des erreurs de prédiction

---

## 🚀 Améliorations possibles
- Ajout de Dropout pour réduire le surapprentissage
- Data augmentation
- Architecture plus profonde
- Test sur des chiffres manuscrits réels (photos, dessins)

---

## 🛠️ Technologies utilisées
- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- Scikit-learn

---

## 👤 Auteur
Projet réalisé par **Berkant**  
GitHub : https://github.com/Berkant-prog
