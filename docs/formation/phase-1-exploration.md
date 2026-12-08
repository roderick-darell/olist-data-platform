# Formation, phase 1 : comprendre les données et le besoin métier

**Durée estimée :** 6 à 8 heures, en 3 ou 4 séances
**Prérequis :** phase 0 terminée (`.venv` actif, dépôt cloné)
**À la fin de cette phase, tu sauras :** explorer un jeu de données inconnu avec pandas, trouver la clé et la granularité d'une table, vérifier les relations entre tables, repérer les anomalies, et traduire un besoin business en indicateurs.

---

## Pourquoi cette phase est la plus importante

Un débutant ouvre les données et fait tout de suite un graphique. Un professionnel commence par répondre à trois questions :

1. **Qu'est-ce que représente une ligne de chaque table ?** (la granularité)
2. **Comment les tables sont-elles reliées, et ces liens sont-ils fiables ?**
3. **Quelles questions business ces données doivent-elles permettre de trancher ?**

Si tu te trompes ici, tout le reste sera faux : des montants comptés deux fois, des clients mal comptés, des dashboards qui mentent. Toutes les phases suivantes s'appuient sur ce que tu découvres maintenant.

---

## Étape 1.1 : comprendre le contexte d'Olist

### À savoir
Olist est une entreprise brésilienne qui permet à de petits vendeurs de vendre sur les grandes places de marché en ligne du Brésil. Le jeu de données couvre environ 100 000 commandes passées entre 2016 et 2018. Il a été anonymisé : les noms ont disparu, il reste des identifiants.

Le parcours d'une commande :
1. Un **client** passe une **commande** (orders).
2. La commande contient un ou plusieurs **articles** (order_items), chacun lié à un **produit** (products) et à un **vendeur** (sellers).
3. Le client **paie**, parfois en plusieurs fois ou par plusieurs moyens (payments).
4. La commande est validée, remise au transporteur, puis livrée.
5. Le client laisse un **avis** (reviews).
6. Les codes postaux permettent de situer clients et vendeurs (geolocation).

### À faire
Lis la page du dataset sur Kaggle (onglet *Data*) : 10 minutes, juste pour voir les descriptions de colonnes.

---

## Étape 1.2 : télécharger les données

### À faire
1. Crée un compte gratuit sur kaggle.com si tu n'en as pas.
2. Va sur la page *Brazilian E-Commerce Public Dataset by Olist* (kaggle.com/datasets/olistbr/brazilian-ecommerce).
3. Clique sur **Download**. Tu obtiens un fichier `archive.zip` dans ton dossier Téléchargements.
4. Dans le terminal, depuis le dossier `olist-data-platform` :
```powershell
mkdir data\source
Expand-Archive -Path "$env:USERPROFILE\Downloads\archive.zip" -DestinationPath data\source
dir data\source
```
`Expand-Archive` dézippe un fichier en ligne de commande. Si ton fichier ne s'appelle pas `archive.zip`, adapte le nom.

### Point de contrôle
`dir data\source` affiche **9 fichiers CSV** :
```
olist_customers_dataset.csv
olist_geolocation_dataset.csv
olist_order_items_dataset.csv
olist_order_payments_dataset.csv
olist_order_reviews_dataset.csv
olist_orders_dataset.csv
olist_products_dataset.csv
olist_sellers_dataset.csv
product_category_name_translation.csv
```
Puis `git status` : **aucun CSV ne doit apparaître** (le `.gitignore` exclut `data/`).

---

## Étape 1.3 : préparer le notebook

### Pourquoi un notebook
Un notebook Jupyter mélange du code, ses résultats et du texte, cellule par cellule. C'est l'outil idéal pour **explorer** : on teste, on regarde, on ajuste. Pour la production (phase 2), on écrira des scripts `.py` classiques.

### À faire
1. Ajoute matplotlib (pour les graphiques) à la fin de `requirements.txt` :
```
matplotlib
```
puis installe :
```powershell
python -m pip install -r requirements.txt
```
2. Crée le dossier et ouvre VS Code :
```powershell
mkdir notebooks
code .
```
3. Dans VS Code, clic droit sur le dossier `notebooks`, **Nouveau fichier**, nomme-le `01_exploration.ipynb`.
4. En haut à droite du notebook, clique sur **Sélectionner un noyau** (*Select Kernel*), puis **Environnements Python**, puis celui qui contient `.venv`.

### Utiliser un notebook
- Une **cellule de code** s'exécute avec **Maj + Entrée**. Le résultat s'affiche dessous.
- Le bouton **+ Markdown** ajoute une cellule de texte : utilise-la pour écrire ce que tu observes. Un notebook sans texte est illisible pour un recruteur.
- Les variables restent en mémoire d'une cellule à l'autre. Si tout semble cassé : **Redémarrer** (*Restart*), puis **Exécuter tout** (*Run All*).

**Règle de la formation :** tape le code toi-même, ne le copie-colle pas en bloc. C'est en tapant qu'on retient et qu'on comprend les erreurs.

---

## Étape 1.4 : charger les 9 fichiers

### Cellule 1 : imports et chemin des données
```python
from pathlib import Path
import pandas as pd

pd.set_option("display.max_columns", 50)
pd.set_option("display.width", 200)

DATA_DIR = Path("../data/source")
print(DATA_DIR.resolve())
print(sorted(p.name for p in DATA_DIR.glob("*.csv")))
```
**Explication ligne par ligne :**
- `Path` sert à manipuler des chemins de fichiers proprement, quel que soit le système.
- `import pandas as pd` : pandas est LA librairie des tableaux de données en Python ; `pd` est l'abréviation universelle.
- `set_option` : afficher jusqu'à 50 colonnes au lieu de les tronquer.
- `"../data/source"` : `..` veut dire « remonte d'un dossier ». Le notebook est dans `notebooks/`, les données dans `data/source/`.
- `glob("*.csv")` : tous les fichiers qui finissent par `.csv`.

**Contrôle :** la liste des 9 fichiers s'affiche. Si elle est vide, le chemin est faux.

### Cellule 2 : tout charger dans un dictionnaire
```python
FICHIERS = {
    "orders": "olist_orders_dataset.csv",
    "order_items": "olist_order_items_dataset.csv",
    "customers": "olist_customers_dataset.csv",
    "products": "olist_products_dataset.csv",
    "sellers": "olist_sellers_dataset.csv",
    "payments": "olist_order_payments_dataset.csv",
    "reviews": "olist_order_reviews_dataset.csv",
    "geolocation": "olist_geolocation_dataset.csv",
    "translation": "product_category_name_translation.csv",
}

# Les codes postaux doivent rester du texte : lus comme nombres, "01001" deviendrait 1001.
TYPES_FORCES = {
    "customer_zip_code_prefix": str,
    "seller_zip_code_prefix": str,
    "geolocation_zip_code_prefix": str,
}

dfs = {}
for nom, fichier in FICHIERS.items():
    dfs[nom] = pd.read_csv(DATA_DIR / fichier, dtype=TYPES_FORCES, encoding="utf-8-sig")
    lignes, colonnes = dfs[nom].shape
    print(f"{nom:<12} {lignes:>10,} lignes  {colonnes:>3} colonnes")
```
**Explication :**
- Un **dictionnaire** (`{clé: valeur}`) range les 9 tableaux sous un nom court : `dfs["orders"]`.
- `dtype=TYPES_FORCES` : on impose le type texte aux codes postaux. Premier réflexe de data engineer : **ne jamais laisser l'outil deviner les types d'identifiants**.
- `encoding="utf-8-sig"` : lit correctement les accents et ignore un éventuel caractère invisible en début de fichier (BOM).
- `.shape` donne (nombre de lignes, nombre de colonnes).
- `f"{nom:<12}"` aligne le texte sur 12 caractères, `{lignes:>10,}` aligne à droite avec séparateur de milliers.

**Contrôle :** 9 lignes affichées. Ordres de grandeur attendus : environ 99 000 commandes, 112 000 articles, 1 million de lignes de géolocalisation, 71 traductions de catégories.

**Note dans une cellule Markdown** le nombre de lignes de chaque table. Tu le reporteras dans `docs/data_dictionary.md`.

---

## Étape 1.5 : un outil d'aperçu réutilisable

### Pourquoi
Tu vas regarder 9 tables de la même façon. Plutôt que de répéter le code, on écrit une **fonction**. Écrire des fonctions réutilisables, c'est la base du code de production.

### Cellule 3
```python
def apercu(df):
    """Résumé de chaque colonne : type, valeurs manquantes, valeurs distinctes."""
    return pd.DataFrame({
        "type": df.dtypes.astype(str),
        "nb_manquants": df.isna().sum(),
        "pct_manquants": (df.isna().mean() * 100).round(2),
        "nb_distincts": df.nunique(),
    })
```
- `df.isna()` remplace chaque valeur par `True` si elle est manquante.
- `.sum()` compte les `True` ; `.mean()` donne leur proportion.
- `.nunique()` compte les valeurs différentes. **Astuce clé :** si une colonne a autant de valeurs distinctes que la table a de lignes, c'est peut-être un identifiant unique.

---

## Étape 1.6 : explorer la table orders en détail

### Cellule 4 : premier regard
```python
orders = dfs["orders"]
orders.head()
```
`head()` montre les 5 premières lignes. **Lis chaque colonne** et devine ce qu'elle contient.

### Cellule 5 : aperçu
```python
apercu(orders)
```
**Questions à te poser (réponds dans une cellule Markdown) :**
- Quelle colonne a autant de valeurs distinctes que de lignes ?
- Quelles colonnes ont des valeurs manquantes ? Est-ce logique ?
- Les dates ont-elles le type `str` (ou `object` selon la version de pandas) ? Les deux veulent dire « texte » : pandas ne les a pas reconnues comme dates.

### Cellule 6 : convertir les dates
```python
colonnes_dates = [
    "order_purchase_timestamp",
    "order_approved_at",
    "order_delivered_carrier_date",
    "order_delivered_customer_date",
    "order_estimated_delivery_date",
]
for col in colonnes_dates:
    orders[col] = pd.to_datetime(orders[col])

orders[colonnes_dates].agg(["min", "max"])
```
Sans conversion, `"2018-02-10"` n'est qu'un texte : impossible de calculer un délai ou de trier correctement. `pd.to_datetime` le transforme en vraie date.

**Contrôle :** relance `apercu(orders)`, les dates sont devenues `datetime64`. Note la période couverte (première et dernière date d'achat).

### Cellule 7 : les statuts de commande
```python
orders["order_status"].value_counts()
```
`value_counts()` compte chaque valeur. Note les statuts possibles.

### Cellule 8 : les dates manquantes ont-elles une logique ?
```python
pd.crosstab(
    orders["order_status"],
    orders["order_delivered_customer_date"].isna(),
    margins=True,
)
```
`crosstab` croise deux colonnes. La colonne `True` = pas de date de livraison.
**À analyser :** une commande `canceled` sans date de livraison, c'est normal. Une commande `delivered` sans date de livraison, c'est une **anomalie**. Combien y en a-t-il ? Note-le.

---

## Étape 1.7 : trouver la clé de chaque table

### Les concepts
- **Granularité** : ce que représente UNE ligne. Exemple : dans `orders`, une ligne = une commande.
- **Clé primaire** : la ou les colonnes qui identifient chaque ligne de façon unique. Elle ne doit jamais avoir de doublon.

Pourquoi c'est vital : si tu crois qu'une table a une ligne par commande alors qu'elle en a plusieurs, une jointure va **dupliquer les montants** et ton chiffre d'affaires sera faux.

### Cellule 9 : fonction de vérification
```python
def verifier_cle(nom_table, colonnes):
    df = dfs[nom_table]
    nb_doublons = df.duplicated(subset=colonnes).sum()
    resultat = "OK, clé unique" if nb_doublons == 0 else f"ATTENTION : {nb_doublons:,} doublons"
    print(f"{nom_table:<12} {str(colonnes):<45} {resultat}")
```
`duplicated(subset=...)` marque `True` chaque ligne dont la combinaison de colonnes est déjà apparue plus haut.

### Cellule 10 : tester toutes les tables
```python
verifier_cle("orders", ["order_id"])
verifier_cle("order_items", ["order_id", "order_item_id"])
verifier_cle("customers", ["customer_id"])
verifier_cle("products", ["product_id"])
verifier_cle("sellers", ["seller_id"])
verifier_cle("payments", ["order_id", "payment_sequential"])
verifier_cle("reviews", ["review_id"])
verifier_cle("geolocation", ["geolocation_zip_code_prefix"])
verifier_cle("translation", ["product_category_name"])
```
**Deux tables vont te surprendre.** Pour chacune, note dans le notebook ce que tu observes avant de lire la suite.

### Cellule 11 : enquêter sur les avis
```python
reviews = dfs["reviews"]
doublons = reviews[reviews.duplicated(subset=["review_id"], keep=False)]
doublons.sort_values("review_id").head(10)
```
`keep=False` garde **toutes** les lignes concernées par un doublon, pas seulement les répétitions.
**Question :** un même avis (`review_id`) est-il lié à plusieurs commandes ? Et combien d'avis peut avoir une commande ?
```python
reviews.groupby("order_id").size().value_counts()
```
`groupby("order_id").size()` compte les avis par commande ; `value_counts()` montre combien de commandes ont 1 avis, 2 avis, etc.

**Conséquence à noter :** dans l'entrepôt (phase 3), il faudra décider quelle clé utiliser pour les avis, et comment éviter de compter deux fois une commande.

### Cellule 12 : enquêter sur la géolocalisation
```python
geo = dfs["geolocation"]
geo.groupby("geolocation_zip_code_prefix").size().describe()
```
`describe()` donne le minimum, la moyenne, le maximum...
**Question :** combien de coordonnées GPS en moyenne par code postal ? **Conséquence :** pour relier un client à une position, il faudra d'abord réduire cette table à une ligne par code postal (par exemple la moyenne des coordonnées). On le fera en phase 4.

---

## Étape 1.8 : vérifier les relations entre tables

### Les concepts
Une **clé étrangère** est une colonne qui pointe vers la clé d'une autre table : `order_items.order_id` pointe vers `orders.order_id`. Une ligne dont la clé étrangère ne trouve pas de correspondance est un **orphelin**. Les orphelins font disparaître des lignes lors des jointures, sans aucun message d'erreur.

### Cellule 13
```python
def verifier_relation(table_enfant, col_enfant, table_parent, col_parent):
    enfant = dfs[table_enfant][col_enfant].dropna()
    parent = dfs[table_parent][col_parent]
    nb_orphelins = (~enfant.isin(parent)).sum()
    lien = f"{table_enfant}.{col_enfant} -> {table_parent}.{col_parent}"
    print(f"{lien:<75} {nb_orphelins:>7,} orphelins")

verifier_relation("orders", "customer_id", "customers", "customer_id")
verifier_relation("order_items", "order_id", "orders", "order_id")
verifier_relation("order_items", "product_id", "products", "product_id")
verifier_relation("order_items", "seller_id", "sellers", "seller_id")
verifier_relation("payments", "order_id", "orders", "order_id")
verifier_relation("reviews", "order_id", "orders", "order_id")
verifier_relation("products", "product_category_name", "translation", "product_category_name")
verifier_relation("customers", "customer_zip_code_prefix", "geolocation", "geolocation_zip_code_prefix")
```
- `isin(parent)` : `True` si la valeur existe dans la table parent.
- `~` inverse : `True` devient `False`. On compte donc les valeurs **absentes**.
- `dropna()` : on ignore les valeurs manquantes (un produit sans catégorie n'est pas un orphelin, c'est une catégorie manquante).

**À noter :** quelles relations sont parfaites, lesquelles ont des orphelins ? Pour la traduction, affiche les catégories sans traduction :
```python
produits = dfs["products"]
traductions = dfs["translation"]["product_category_name"]
produits.loc[~produits["product_category_name"].isin(traductions), "product_category_name"].dropna().unique()
```

---

## Étape 1.9 : le piège des identifiants clients

### Cellule 14
```python
customers = dfs["customers"]
print("customer_id distincts       :", customers["customer_id"].nunique())
print("customer_unique_id distincts:", customers["customer_unique_id"].nunique())
```
**Ce que ça révèle :** Olist crée un nouveau `customer_id` **à chaque commande**. La vraie personne est identifiée par `customer_unique_id`. Si tu comptes les clients avec `customer_id`, tu crois que personne ne revient jamais.

### Cellule 15 : combien de clients reviennent ?
```python
commandes_par_client = (
    orders.merge(customers, on="customer_id")
    .groupby("customer_unique_id")["order_id"]
    .nunique()
)
print(commandes_par_client.value_counts().sort_index())
print(f"\n{(commandes_par_client > 1).mean():.1%} des clients ont commandé plus d'une fois")
```
- `merge` est la **jointure** de pandas (l'équivalent du `JOIN` en SQL) : on relie chaque commande à son client.
- On compte ensuite les commandes distinctes par vraie personne.

**C'est ton premier insight business.** Note le pourcentage : il dira beaucoup de la fidélité des clients d'Olist, et il reviendra dans ton analyse finale.

---

## Étape 1.10 : la répartition dans le temps (et la date de coupure)

### Pourquoi
Pour la suite du projet, on charge l'historique d'un bloc, puis on rejoue le reste jour par jour (phase 6). Il faut choisir la date de coupure en regardant les volumes.

### Cellule 16
```python
commandes_par_mois = (
    orders.set_index("order_purchase_timestamp")
    .resample("MS")["order_id"]
    .count()
)
commandes_par_mois.index = commandes_par_mois.index.strftime("%Y-%m")
commandes_par_mois.plot(kind="bar", figsize=(14, 4), title="Nombre de commandes par mois")
```
- `set_index` met la date d'achat comme index du tableau.
- `resample("MS")` regroupe par mois (`MS` = début de mois).
- `strftime("%Y-%m")` transforme chaque date en texte court (`2017-11`) pour les étiquettes du graphique. Sans cette ligne, pandas 3 refuse de dessiner les barres.

**Regarde attentivement le début et la fin du graphique.** Que remarques-tu sur les premiers et les derniers mois ? Note-le : il faudra en tenir compte dans l'analyse (un mois presque vide n'est pas une chute des ventes, c'est la fin de l'extraction des données).

### Cellule 17 : la coupure au 1er janvier 2018
```python
DATE_COUPURE = pd.Timestamp("2018-01-01")
historique = orders["order_purchase_timestamp"] < DATE_COUPURE

print(f"Historique (avant 2018) : {historique.sum():>7,} commandes ({historique.mean():.0%})")
print(f"À simuler (2018)        : {(~historique).sum():>7,} commandes ({(~historique).mean():.0%})")
```
**Note les deux chiffres** et ajoute une ligne dans `docs/decisions.md` si tu valides cette coupure.

### Cellule 18 : un dernier piège
```python
list(dfs["products"].columns)
```
Lis bien les noms de colonnes : deux sont mal orthographiées dans la source. Dans un vrai projet, on ne modifie jamais la source, mais on renomme proprement dans la couche de nettoyage (phase 4). Note-les.

---

## Étape 1.11 : documenter ce que tu as trouvé

### Le dictionnaire de données
Ouvre `docs/data_dictionary.md` et remplis, pour chaque table : ce que représente une ligne, la clé, le nombre de lignes, les colonnes importantes, les anomalies. Pour les colonnes, sers-toi de `apercu(dfs["nom_table"])`.

Ce n'est pas de la paperasse : en entreprise, c'est ce document qu'on donne à un nouvel arrivant, et c'est ce qui prouve à un recruteur que tu as compris les données.

### Le schéma des relations
D'abord, **dessine-le toi-même sur papier** : 9 rectangles, et des flèches pour chaque relation de l'étape 1.8. Ensuite seulement, compare avec la solution. Crée le fichier `docs/relations.md` :

````markdown
# Relations entre les tables Olist

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : "passe"
    ORDERS ||--|{ ORDER_ITEMS : "contient"
    ORDERS ||--o{ PAYMENTS : "est payée par"
    ORDERS ||--o{ REVIEWS : "reçoit"
    PRODUCTS ||--o{ ORDER_ITEMS : "est vendu dans"
    SELLERS ||--o{ ORDER_ITEMS : "vend"
    TRANSLATION ||--o{ PRODUCTS : "traduit la catégorie"
    GEOLOCATION }o--o{ CUSTOMERS : "code postal"
    GEOLOCATION }o--o{ SELLERS : "code postal"
```
````
GitHub affiche automatiquement ce code sous forme de schéma. Lecture des symboles : `||` = exactement un, `o{` = zéro ou plusieurs, `|{` = un ou plusieurs.

---

## Étape 1.12 : définir les questions métier

### Pourquoi
Le projet doit servir des gens qui prennent des décisions. Chaque question doit mener à une **action possible**. « Combien de commandes ? » est une question faible. « Quelles régions ont le plus de retards de livraison, et est-ce que ça fait baisser les notes ? » est une question forte : elle mène à une décision (changer de transporteur dans ces régions).

### La méthode
Pour chaque question, remplis une ligne dans `docs/business_questions.md` :
1. **La question**, en français simple.
2. **Pour qui** : direction, commercial, logistique, marketing.
3. **Le KPI** : le chiffre qui y répond, avec sa formule. Exemple : panier moyen = CA total / nombre de commandes.
4. **Les tables utiles.**
5. **La décision possible.**

### Trois exemples pour démarrer
| Question | Pour qui | KPI | Tables | Décision possible |
| --- | --- | --- | --- | --- |
| Les retards de livraison font-ils baisser les notes ? | Logistique | Note moyenne selon le retard (jours réels moins jours promis) | orders, reviews | Revoir les délais promis ou les transporteurs |
| Quelles catégories rapportent le plus ? | Commercial | CA par catégorie, part du CA total | order_items, products, translation | Concentrer le marketing sur les catégories clés |
| Les clients reviennent-ils ? | Marketing | % de clients avec plus d'une commande | orders, customers | Lancer un programme de fidélité |

Écris **10 à 15 questions** en tout. Pense à : l'évolution du CA, la saisonnalité, le panier moyen, les moyens de paiement, le paiement en plusieurs fois, les frais de port selon la région, les meilleurs vendeurs, les produits jamais revendus.

---

## Étape 1.13 : commiter et faire le bilan

### Avant de commiter
Dans le notebook, vérifie que chaque section a une cellule Markdown qui explique ce que tu as observé. Puis **Redémarrer**, puis **Exécuter tout** : le notebook doit tourner du début à la fin sans erreur.

### Commit
```powershell
git status
git add notebooks requirements.txt docs
git commit -m "feat: exploration des données Olist et questions métier"
git push
```
Ouvre ton notebook sur GitHub : il s'affiche avec ses résultats. C'est déjà une pièce de portfolio.

### Mettre à jour le suivi
- Coche les cases de la phase 1 dans `docs/ROADMAP.md` et passe son statut à `Terminée`.
- Écris ton entrée dans `docs/journal.md`.

---

## Fin de la phase 1 : l'oral

Réponds à voix haute, sans notes. Si tu bloques, relis l'étape indiquée.

1. **Quelle est la granularité de chaque table ?** (étape 1.7) Tu dois pouvoir dire « une ligne de order_items = un article d'une commande » pour chacune.
2. **Quelle différence entre `customer_id` et `customer_unique_id` ?** (étape 1.9) Et quelle erreur ferait-on en utilisant le mauvais ?
3. **Quelles anomalies as-tu trouvées, et que comptes-tu en faire ?** (étapes 1.6 à 1.10) Cite-en au moins trois, avec leur conséquence pour la suite.

Bonus (souvent posée) : **pourquoi as-tu forcé les codes postaux en texte ?**

## Post LinkedIn n°1
Quand la phase est terminée, on rédige ensemble ton premier post : le lancement du projet, l'architecture, et un premier constat chiffré tiré de ton exploration. Rien ne sera publié sans ta relecture.

Suite : `phase-2-ingestion.md` (livré quand cette phase est terminée).
