# Détection de maladies cardiaques par apprentissage supervisé

Ce projet universitaire compare plusieurs modèles de classification pour prédire la présence d’une maladie cardiaque à partir de 18 variables. Dans l’exécution enregistrée, la forêt aléatoire classe correctement **130 des 150 observations du jeu de test**, soit **86,7 % d’exactitude**.

[Parcourir le notebook avec ses graphiques et ses résultats](./Script.ipynb)

## Données et évaluation

Le [jeu de données](./data.csv) contient 918 observations. Après exclusion des lignes où `Cholesterol` ou `FréquenceRepos` vaut zéro, il reste **746 observations**. La colonne `Patient` sert d’identifiant et `Maladie` est la cible. Le découpage conserve la proportion des deux classes dans chaque échantillon.

| Échantillon | Observations | Utilisation |
| --- | ---: | --- |
| Entraînement | 447 | Ajuster les modèles |
| Validation | 149 | Comparer les configurations |
| Test | 150 | Mesurer la performance finale |

## Ce que montre l’analyse

L’arbre de décision complet classe correctement **100 %** des observations d’entraînement et **80 %** de celles de validation. Le notebook illustre ce surapprentissage en faisant varier la profondeur maximale de l’arbre et le nombre minimal d’observations par feuille.

La forêt aléatoire retenue regroupe **5 arbres**, avec une profondeur maximale de **8** et au moins **6 observations par feuille**. Le notebook examine aussi l’importance des variables pour ce modèle et explore deux autres méthodes, la régression logistique et les k plus proches voisins.

## Relancer le notebook

Depuis la racine du dépôt, dans un environnement Python dédié, installer les dépendances et ouvrir JupyterLab.

```bash
python -m pip install jupyterlab pandas numpy matplotlib scikit-learn
python -m jupyterlab Script.ipynb
```

Dans la cellule de chargement, remplacer le chemin Google Colab par le chemin du CSV fourni, puis exécuter les cellules dans l’ordre.

```python
df = pd.read_csv("data.csv", index_col="Patient")
```

Le découpage des données utilise une graine fixe. La forêt finale utilise une graine aléatoire non fixée, son score peut donc varier d’une exécution à l’autre.
