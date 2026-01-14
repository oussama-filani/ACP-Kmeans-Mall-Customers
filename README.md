# Analyse du dataset *Mall_Customers* via ACP et K-means

Ce projet a pour objectif d’analyser et de segmenter les clients du dataset **Mall_Customers** en utilisant des techniques de réduction de dimension et de clustering.

## Étapes de l’analyse

1. **Chargement et exploration des données**  
   Importation du dataset et première analyse descriptive.

2. **Prétraitement des données**  
   Normalisation des variables à l’aide du **MinMaxScaler**.

3. **Analyse en Composantes Principales (ACP)**  
   - Implémentation de l’ACP *from scratch* (calcul des valeurs propres et vecteurs propres)  
   - Comparaison avec l’implémentation `sklearn.PCA`

4. **Clustering avec K-means**  
   - Implémentation *from scratch*  
   - Comparaison des stratégies d’initialisation : aléatoire vs **k-means++**

5. **Évaluation des performances**  
   Sélection du meilleur modèle à l’aide de l’indice de **Calinski-Harabasz**.

6. **Interprétation des segments**  
   Analyse et interprétation des groupes de clients obtenus.
