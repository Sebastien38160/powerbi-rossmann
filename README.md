# Analyse des ventes retail — Rossmann (Power BI)

Rapport Power BI de 5 pages sur l'activité de 1 115 magasins Rossmann,
de janvier 2013 à juillet 2015.

Objectif : qu'un dirigeant qui n'utilise pas Power BI comprenne ses chiffres
en quelques secondes. Chaque page s'ouvre sur un message clé en une phrase.
Chaque titre de graphique dit ce que montre le graphique. Des infobulles
expliquent les chiffres en langage simple.

![Page d'accueil](images/page1-accueil.png)

---

## Ce que montre le rapport

- Les ventes par magasin et par jour progressent de **3,1 % par an**,
  avec un pic chaque décembre (**+24 %**).
- Un jour de promotion fait vendre **39 % de plus**, dans les 1 115 magasins.
  L'effet s'essouffle du lundi (+57 %) au vendredi (+22 %).
- Le meilleur magasin vend **8 fois plus** que le moins bon.
  La proximité d'un concurrent (+12 %) et un assortiment étendu (+10 %)
  vont avec de meilleures ventes.

---

## Les pages du rapport

### 1. Accueil — La vue d'ensemble en 10 secondes

![Accueil](images/page1-accueil.png)

Les 4 chiffres du réseau : 6 956 € de ventes par magasin et par jour,
644 millions de passages en caisse, un panier de 9,12 €, 1 115 magasins.
La courbe des ventes sur 31 mois montre le pic de décembre.
Les 5 points clés sont calculés par les mêmes mesures que les pages
d'analyse. Des boutons mènent aux 4 analyses.

### 2. Chiffre d'affaires — Les ventes progressent-elles vraiment ?

![Chiffre d'affaires](images/page2-chiffre-affaires.png)

Chaque période est comparée à la même période de l'année précédente.
De janvier à juillet 2015, le chiffre d'affaires progresse de 5,8 %.

Piège des données : 180 magasins sont absents de juillet à décembre 2014.
Le chiffre d'affaires 2014 semble baisser sans vraie perte d'activité.
La page mesure donc aussi les ventes par magasin et par jour d'ouverture.

Sans année choisie, la page compare d'elle-même la dernière année disponible.
Un bouton explique pourquoi le type B vend près de 50 % de plus.

### 3. Temporelle — Quand les magasins vendent-ils le plus ?

![Temporelle](images/page3-temporelle.png)

Le rythme des ventes par mois, par jour de la semaine et par jour du mois.
Décembre est le mois le plus fort (+24 %), le lundi le meilleur jour (+18 %).
Le début de mois vend plus que la moyenne.

Le samedi paraît faible (−16 %). Dans les données, aucun samedi n'est marqué
en promotion. À conditions égales, il vend autant qu'un jour de semaine
(5 875 € contre 5 928 €).

### 4. Promotions — Les promotions font-elles vendre plus ?

![Promotions](images/page4-promotions.png)

Un jour de promotion fait vendre 39 % de plus (8 228 € contre 5 928 €).
Le gain vient de plus de clients (+20 %) et d'un panier plus élevé (+16 %).
La comparaison se fait du lundi au vendredi, pour comparer des jours comparables.

L'effet culmine le lundi et faiblit jusqu'au vendredi.
Il ne s'use pas dans le temps.
Le programme Promo2 n'a pas d'effet visible : analyse avant/après sur les
95 magasins entrés en 2014, face aux 544 jamais inscrits.

### 5. Magasins — Quels magasins vendent le plus, et pourquoi ?

![Magasins](images/page5-magasins.png)

Le meilleur magasin vend 21 757 € par jour, 8 fois plus que le moins bon.
Les magasins proches d'un concurrent vendent 12 % de plus, avec davantage
de clients. L'assortiment étendu vend 10 % de plus, avec un panier plus élevé.
Le classement complet des 1 115 magasins se trie d'un clic.

---

## Le jeu de données

[Rossmann Store Sales](https://www.kaggle.com/competitions/rossmann-store-sales),
jeu public distribué sur Kaggle.

| Fichier | Contenu | Volume |
|---|---|---|
| `train.csv` | Ventes quotidiennes par magasin | 1 017 209 lignes |
| `store.csv` | Caractéristiques des magasins | 1 115 lignes |
| `test.csv` | Période de prévision | ~41 000 lignes |

Projet personnel, non affilié à Rossmann.

---

## Le modèle sémantique

Schéma en étoile.

```
                    Dim_Calendrier
                          │
                          ▼
Dim_Magasin ──────▶ Fait_Historique des ventes ◀────── Dim_Prévisions
```

| Table | Rôle |
|---|---|
| `Fait_Historique des ventes` | Faits, grain magasin × jour : CA, clients, ouverture, promotion, jours fériés |
| `Dim_Magasin` | Type, assortiment, distance au concurrent, Promo2 |
| `Dim_Calendrier` | Table de dates marquée comme telle |
| `Dim_Prévisions` | Périmètre de prévision |
| `_Mesures` | Table déconnectée qui regroupe les mesures |

---

## Choix techniques

**317 mesures DAX**, rangées par dossier : mesures de base, comparaisons N-1,
couleurs dynamiques, titres et messages, infobulles, une page par dossier.

**Titres et messages dynamiques.** Les titres des graphiques, les messages clés
et les infobulles sont des mesures. Ils se réécrivent selon les filtres.

**Comparaisons à conditions égales.**
- Les ventes sont rapportées aux jours de magasin réellement ouverts.
- La comparaison N-1 se limite aux dates qui ont des ventes l'année en cours.
- L'effet des promotions est mesuré du lundi au vendredi.

**Code couleur constant.** Vert doux au-dessus de la moyenne, gris dans la
moyenne (±3 %), rouge doux en dessous.

**Segments synchronisés.** L'année, le type de magasin et le trimestre
restent les mêmes d'une page à l'autre.

**Performance.** Le rapport a été mesuré avec l'Analyseur de performances.
Le décor fixe de chaque page (fonds de cartes, ombres, bandeau, icônes) est
regroupé dans une image de fond. Résultat : 15 à 21 visuels en moins par page
et un affichage 28 à 41 % plus rapide.

**Format projet (.pbip / PBIR / TMDL).** Le rapport et le modèle sont stockés en
fichiers texte, versionnables avec Git.

---

## Ouvrir le rapport

1. Télécharger les fichiers CSV depuis
   [Kaggle](https://www.kaggle.com/competitions/rossmann-store-sales).
2. Cloner ce dépôt.
3. Ouvrir `Projet_Analyse_Retail_Rossmann.pbip` avec Power BI Desktop.
4. Dans Power Query, remplacer le chemin `C:\Users\sebas\Downloads\archive\`
   par le dossier qui contient les CSV, puis actualiser.

## Structure du dépôt

```
├── README.md
├── LICENSE
├── Projet_Analyse_Retail_Rossmann.pbip           Point d'entrée Power BI
├── Projet_Analyse_Retail_Rossmann.Report/        Pages et visuels (PBIR)
├── Projet_Analyse_Retail_Rossmann.SemanticModel/ Tables, relations, mesures (TMDL)
├── images/                                       Captures des 5 pages
└── dax/                                          Table de dates et script de mesures
```

---

## Limites connues

- Les données s'arrêtent en juillet 2015 : 2015 est comparée à la même
  période de 2014.
- Ni marge, ni coût promotionnel : le rapport mesure les ventes,
  pas la rentabilité.
- Les liens observés (concurrence, assortiment) sont des corrélations.
  Le jeu de données ne donne pas l'emplacement des magasins.

---

## Licence

MIT — voir [LICENSE](LICENSE).
