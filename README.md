# Maroc Vente -- Tableau de bord Power BI

## Présentation

**Maroc Vente** est un projet de Business Intelligence réalisé avec
**Microsoft Power BI**. Il propose une vue interactive de plusieurs
domaines de gestion : les ressources humaines, les services et les
ventes.

Le rapport Power BI est organisé en trois pages principales : **RH**,
**SERVICE** et **VENTES**.

## Objectifs du projet

-   Centraliser les indicateurs de gestion dans un rapport interactif.
-   Faciliter l'analyse des ressources humaines.
-   Comparer les services et leurs prix.
-   Suivre les indicateurs commerciaux et les performances de vente.
-   Permettre l'exploration des données à l'aide de filtres et de
    visuels.

## Structure du tableau de bord

### 1. Ressources humaines (RH)

Cette page présente notamment :

-   Le nombre de commerciaux par ville.
-   La répartition des commerciaux selon la ville et le sexe.
-   La localisation géographique des villes sur une carte.
-   L'âge moyen et l'ancienneté moyenne par ville.
-   Le salaire de base moyen par ville.

**Visuels présents :** graphique en barres, arbre de décomposition,
carte, graphique en courbes, graphique en anneau et navigation entre les
pages.

### 2. Services (SERVICE)

Cette page permet d'examiner le portefeuille de services et les
informations tarifaires.

-   Répartition des références par service ou type de service.
-   Tableau comparatif des prix de vente et des prix d'achat des
    abonnements.
-   Nuage de mots pour mettre en évidence les libellés des services.
-   Comparaison graphique des prix de vente et d'achat.

**Visuels présents :** treemap, tableau, nuage de mots, graphique en
aires empilées, graphique combiné et bouton de retour.

### 3. Ventes (VENTES)

Cette page est consacrée au suivi de l'activité commerciale. Elle
regroupe des visualisations de l'activité et des indicateurs de vente,
notamment :

-   Des indicateurs commerciaux.
-   Des analyses par ville, service ou type de service.
-   Des comparaisons de performances.
-   Des graphiques de synthèse et des tableaux.

Les indicateurs exacts et leurs définitions doivent être interprétés à
partir des mesures et des champs du modèle Power BI.

## Fonctionnalités

-   Navigation entre les pages RH, SERVICE et VENTES.
-   Exploration visuelle des données.
-   Filtres et segments lorsqu'ils sont configurés dans le rapport.
-   Comparaison des indicateurs à travers plusieurs types de graphiques.

## Technologies et composants

-   **Microsoft Power BI Desktop** -- création et consultation du
    rapport.
-   **Power Query** -- préparation et transformation des données, si
    utilisée dans le modèle.
-   **DAX** -- création de mesures et de calculs, selon les mesures
    présentes dans le fichier.
-   **Visuels Power BI** -- graphiques en barres, courbes, anneau,
    carte, treemap, tableau et arbre de décomposition.
-   **Word Cloud** -- visuel personnalisé utilisé dans la page SERVICE.

## Fichier du projet

Le fichier principal est :

`Maroc_vente.pbix`

Pour consulter ou modifier le rapport, ouvrez ce fichier avec Power BI
Desktop.

## Installation et utilisation

1.  Installer ou ouvrir **Microsoft Power BI Desktop**.
2.  Télécharger ou cloner le dépôt contenant `Maroc_vente.pbix`.
3.  Ouvrir le fichier `Maroc_vente.pbix`.
4.  Si Power BI demande l'accès à une source de données, vérifier les
    chemins et les identifiants de connexion associés au fichier.
5.  Actualiser les données si les sources sont disponibles et que leur
    actualisation est nécessaire.
6.  Utiliser les onglets de pages pour naviguer entre RH, SERVICE et
    VENTES.

## Aperçu du rapport

Ajouter ici des captures d'écran des pages du rapport :

-   `screenshots/rh.png`
-   `screenshots/service.png`
-   `screenshots/ventes.png`

## Sources de données

Les sources de données et leurs modalités d'accès ne sont pas précisées
dans ce README. Il est recommandé de les documenter ici avant la
publication du projet : nom des fichiers ou bases de données,
provenance, période couverte, fréquence de mise à jour et éventuelles
restrictions d'utilisation.

## Auteur

**Projet :** Maroc Vente\
**Outil de réalisation :** Microsoft Power BI

------------------------------------------------------------------------

*Ce README décrit la structure et les visuels repérés dans le fichier
Power BI. Les définitions métier des indicateurs, les formules DAX et
les sources de données doivent être complétées à partir du modèle et de
la documentation du projet.*
