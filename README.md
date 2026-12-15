# Ontologie de Pâtisserie – Gestion des recettes, ingrédients et produits

## 1. Présentation du projet

Ce projet consiste à concevoir et développer une ontologie dédiée au domaine de la pâtisserie à l'aide de la technologie OWL (Web Ontology Language).

L'objectif est de représenter les connaissances liées aux produits de pâtisserie, aux recettes, aux ingrédients, aux allergènes et aux techniques de préparation, tout en établissant des relations sémantiques entre ces différentes notions.

## 2. Objectifs du projet

- Modéliser les connaissances du domaine de la pâtisserie.
- Organiser les recettes et les ingrédients.
- Représenter les relations entre les produits et leurs ingrédients.
- Identifier les allergènes présents dans les produits.
- Décrire les techniques de préparation.
- Permettre le raisonnement automatique à partir de l'ontologie.

## 3. Technologies et outils utilisés

- **Protégé** : création et gestion de l'ontologie.
- **OWL** : représentation des connaissances.
- **RDF / RDFS** : structuration des données sémantiques.
- **SPARQL** : interrogation des connaissances.
- **SWRL** : définition de règles logiques.
- **SHACL** : validation des données.

## 4. Structure de l'ontologie

L'ontologie comprend plusieurs classes principales :

- Personne
- Client
- Pâtissier
- ProduitPatisserie
- Recette
- Ingredient
- Allergene
- Occasion
- RegionTunisienne
- TechniquePreparation

Elle contient également des propriétés permettant de représenter les relations entre les différentes classes.

## 5. Propriétés principales

Quelques propriétés définies dans l'ontologie :

- `contientIngredient` : relie un produit à ses ingrédients.
- `aAllergene` : associe un ingrédient à un allergène.
- `aPourRecette` : associe un produit à sa recette.
- `utiliseTechnique` : indique les techniques utilisées dans une recette.
- `specialiteDe` : représente la spécialité d'un pâtissier.

## 6. Raisonnement et règles

Le projet utilise les mécanismes de raisonnement et les règles logiques afin de déduire de nouvelles connaissances.

Des expressions OWL permettent notamment de définir des catégories de produits selon leurs ingrédients et leurs caractéristiques.

Des règles SWRL et des contraintes SHACL peuvent également être utilisées pour enrichir et valider l'ontologie.

## 7. Exemples de produits

L'ontologie peut représenter plusieurs produits de pâtisserie, notamment :

- Baklawa
- Makroudh
- Yoyo tunisien

Chaque produit peut être associé à ses ingrédients, sa recette et ses techniques de préparation.

## 8. Auteur

Projet académique réalisé dans le cadre des études en Data Science.
