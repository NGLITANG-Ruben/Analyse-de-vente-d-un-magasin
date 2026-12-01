# 🛒 Analyse des ventes d'un magasin e-commerce (2019)

Projet d'**analyse de données** en **Python** (Pandas, Matplotlib) réalisé à partir des ventes 2019 d'une boutique en ligne d'équipements électroniques. L'objectif : transformer des données brutes de commandes en **décisions concrètes** (produits à pousser, moments de publicité, villes prioritaires, offres groupées).

---

## 🎯 1. Le problème

Une boutique e-commerce dispose d'une année de commandes (12 fichiers mensuels) mais **ne sait pas lire simplement ses ventes**. Elle ne sait pas quand faire sa publicité, quels produits et quelles villes la font vraiment vivre, ni comment augmenter la valeur de chaque panier. Sans analyse, ses décisions de stock, de marketing et de ciblage reposent sur l'intuition.

## ❓ 2. La problématique

> **Comment exploiter les données de commandes de 2019 pour identifier les produits, les périodes, les horaires et les villes qui génèrent le plus de ventes, afin d'orienter la stratégie commerciale et publicitaire de la boutique ?**

Cinq questions précises en découlent :

| # | Question métier |
|---|-----------------|
| 1 | Quel est le **mois** qui génère le plus gros chiffre d'affaires ? |
| 2 | Quelle **ville** enregistre le plus de commandes ? |
| 3 | À quelle **heure** lancer une campagne publicitaire pour vendre davantage ? |
| 4 | Quel est le **produit** le plus vendu, et quel est l'impact du prix ? |
| 5 | Quelles **combinaisons de produits** sont achetées ensemble ? |

---

## 📂 3. Les données

- **Source** : 12 fichiers CSV mensuels (`Sales_January_2019.csv` … `Sales_December_2019.csv`) dans le dossier `dataset/`, plus `all_data.csv` (fichier regroupé).
- **Volume** : environ **186 000 lignes de commande** après regroupement, **19 produits**, **9 villes américaines**.

| Colonne | Description |
|---------|-------------|
| Order ID | Identifiant de la commande |
| Product | Produit commandé |
| Quantity Ordered | Quantité commandée |
| Price Each | Prix unitaire (USD) |
| Order Date | Date et heure de la commande |
| Purchase Address | Adresse de livraison (contient la ville) |

---

## 🛠️ 4. Technologies

| Outil | Rôle |
|-------|------|
| Python | Langage d'analyse |
| Pandas / NumPy | Chargement, nettoyage et agrégation des données |
| Matplotlib / Seaborn | Visualisation |
| Jupyter Notebook | Environnement d'analyse et de restitution |

---

## 🔬 5. Démarche d'analyse (étapes)

| Étape | Action | Détail |
|-------|--------|--------|
| **1. Importation** | Chargement des bibliothèques | `os`, `numpy`, `pandas`, `matplotlib`, `seaborn` |
| **2. Lecture** | Parcours du dossier `dataset` | Liste des 12 fichiers mensuels |
| **3. Consolidation** | Fusion des 12 fichiers | Concaténation dans un seul DataFrame, exporté en `all_data.csv` |
| **4. Exploration** | Inspection de la structure | `head()`, `info()`, types de colonnes, valeurs manquantes |
| **5. Nettoyage** | Suppression des lignes vides | 545 lignes entièrement vides supprimées (`dropna`), puis lignes d'en-tête répétées (« Order Date ») retirées |
| **6. Transformation** | Création de variables | `Month`, `City`, `Hour`, `Sales = Quantity Ordered × Price Each` ; conversion des types (`int`, `float`) |
| **7. Analyse et visualisation** | Réponse aux 5 questions | Regroupements (`groupby`) et graphiques |

---

## 📊 6. Résultats

### Question 1 – Quel mois génère le plus de chiffre d'affaires ?

![Ventes par mois](IMAGES/1_ventes_par_mois.png)

Le chiffre d'affaires 2019 s'élève à environ **34,5 millions USD**. **Décembre est le meilleur mois** (≈ 4,61 M USD, soit 13 % de l'année), suivi d'octobre (≈ 3,74 M USD) et d'avril (≈ 3,39 M USD). **Janvier est le plus faible** (≈ 1,82 M USD) : décembre vend environ **2,5 fois plus** que janvier. Le dernier trimestre (octobre à décembre) représente environ **un tiers** des ventes annuelles.

### Question 2 – Quelle ville enregistre le plus de commandes ?

![Commandes par ville](IMAGES/2_commandes_par_ville.png)

**San Francisco arrive largement en tête** (44 732 lignes de commande, ≈ 24 %), devant Los Angeles (29 605) et New York City (24 876). Ces trois villes concentrent à elles seules **environ 53 %** des commandes. Austin (9 905) et Portland (12 465) sont les moins actives.

### Question 3 – À quelle heure faire de la publicité ?

![Commandes par heure](IMAGES/3_commandes_par_heure.png)

Les commandes forment **deux pics** : autour de **12 h – 13 h** (≈ 12 500 commandes) et surtout autour de **19 h** (≈ 12 900, le maximum). Les créneaux **11 h – 13 h** et **18 h – 20 h** concentrent à eux deux environ **40 %** de toutes les commandes. L'activité tombe au plus bas entre **3 h et 4 h** du matin.

### Question 4 – Quel est le produit le plus vendu ?

![Quantités vendues par produit](IMAGES/4_quantites_par_produit.png)

![Prix moyen et quantités vendues](IMAGES/5_prix_vs_quantites.png)

Les produits les plus vendus en **quantité** sont les **accessoires à petit prix** : piles **AAA** (≈ 31 000 unités) et **AA** (≈ 27 600), câbles **USB-C** (≈ 24 000) et **Lightning** (≈ 23 000), casques filaires (≈ 20 500). À l'inverse, les produits chers (MacBook Pro à 1 700 USD, ThinkPad, LG Dryer, LG Washing Machine à 600 USD) se vendent beaucoup moins. **Plus le prix est bas, plus le volume est élevé.**

### Question 5 – Quelles combinaisons de produits se vendent le plus ?

![Combinaisons de produits](IMAGES/6_combinaisons_produits.png)

Parmi les commandes contenant plusieurs produits, le trio de tête est constitué de **smartphones achetés avec leur câble** :

| Combinaison | Commandes |
|-------------|-----------|
| iPhone + Lightning Charging Cable | 882 |
| Google Phone + USB-C Charging Cable | 856 |
| iPhone + Wired Headphones | 361 |
| Vareebadd Phone + USB-C Charging Cable | 312 |
| Google Phone + Wired Headphones | 303 |

---

## ✅ 7. Conclusion

L'analyse montre que les ventes de la boutique sont **fortement structurées** :

- **Dans le temps** : une saisonnalité marquée avec un pic en fin d'année (décembre en tête) et un creux en début d'année.
- **Dans la journée** : deux fenêtres de forte activité, en milieu de journée (12 h – 13 h) et en début de soirée (19 h).
- **Dans l'espace** : une concentration sur la côte ouest et New York, avec San Francisco, Los Angeles et New York City représentant plus de la moitié des commandes.
- **Dans le catalogue** : les accessoires peu chers portent le **volume**, tandis que les appareils chers portent la **valeur** par vente.
- **Dans le panier** : les clients qui achètent un smartphone achètent très souvent **un câble avec**, ce qui ouvre la voie aux ventes liées.

Ces résultats répondent à la problématique : la boutique peut désormais **concentrer ses budgets** (publicité, stock, livraison) sur les bons mois, les bons horaires, les bonnes villes et les bons produits au lieu de les répartir au hasard.

## 💡 8. Recommandations

| Axe | Constat | Recommandation |
|-----|---------|----------------|
| **Publicité (horaires)** | Pics à 12 h – 13 h et à 19 h | Programmer les campagnes et notifications **juste avant et pendant** les créneaux **11 h – 13 h** et **18 h – 20 h**. Éviter de dépenser en publicité la nuit (3 h – 4 h). |
| **Saisonnalité** | Pic en décembre, bon dernier trimestre, creux en janvier | **Anticiper dès octobre** : constituer les stocks, préparer les offres de fin d'année et renforcer le budget marketing. Lancer des promotions de relance en janvier pour amortir le creux. |
| **Ciblage géographique** | San Francisco, Los Angeles et New York = ≈ 53 % des commandes | **Prioriser** ces villes pour les campagnes locales et la logistique. Tester des actions ciblées (offres, livraison rapide) à Austin et Portland pour mesurer leur potentiel de croissance. |
| **Stock et produits** | Piles, câbles et casques filaires dominent en volume | Garantir une **disponibilité permanente** de ces accessoires pour éviter les ruptures. Les utiliser comme **produits d'appel** pour attirer des clients. |
| **Produits chers** | MacBook, ThinkPad, électroménager se vendent peu mais rapportent beaucoup par vente | Les promouvoir **en période de pic** (novembre – décembre) et par des offres de financement ou de remise sur volume. |
| **Ventes liées** | iPhone + câble Lightning (882) et Google Phone + câble USB-C (856) | Créer des **packs** (smartphone + câble compatible) et afficher en **recommandation automatique** le câble adapté lors de l'achat d'un téléphone. |

## 🔭 9. Limites et pistes d'amélioration

- Les « commandes par ville » et par heure comptent des **lignes de commande** (un produit par ligne) et non des commandes uniques. Un comptage sur `Order ID` distincts affinerait ces résultats.
- La question 4 classe les produits par **quantité vendue**. Un classement par **chiffre d'affaires par produit** (`Sales` par `Product`) permettrait d'identifier les produits les plus rentables.
- Les données couvrent **une seule année (2019)** : impossible de confirmer que la saisonnalité se répète.
- Pistes : analyse du panier moyen, du chiffre d'affaires par ville, de la corrélation entre mois et catégories de produits, et prévision des ventes.

---

## 📁 10. Structure du dépôt

```text
Analyse-de-vente-d-un-magasin/
├── dataset/                            # Fichiers CSV mensuels + all_data.csv
├── IMAGES/                             # Graphiques issus du notebook
├── Projet analyse des données.ipynb    # Notebook d'analyse
└── README.md
```

## ⚙️ 11. Exécuter le projet

```bash
git clone https://github.com/NGLITANG-Ruben/Analyse-de-vente-d-un-magasin.git
cd Analyse-de-vente-d-un-magasin
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook
```

Avant d'exécuter le notebook, adaptez deux points :

1. **Le chemin des données** : remplacez la ligne `path = r'C:\Users\...'` par `path = 'dataset'`.
2. **Les fichiers lus** : ne lisez que les fichiers mensuels, pour ne pas compter deux fois les données avec `all_data.csv` :

```python
files = [f for f in os.listdir(path) if f.startswith('Sales_')]
```

---

## 📧 Contact

**NGLITANG Ruben** – [GitHub](https://github.com/NGLITANG-Ruben)

---

⭐ Si ce projet vous est utile, n'hésitez pas à lui donner une étoile !