# ActoGraph V3 — Définitions métier

Cette page rassemble les principaux concepts métiers utilisés dans le cadre d'ActoGraph V3, afin de faciliter la compréhension commune entre ergonomes, chercheurs, développeurs et contributeurs.

---

## Activité humaine finalisée

Ensemble d'actions et de comportements réalisés par un individu ou un collectif dans un contexte donné, en vue d'atteindre un objectif ou de répondre à une demande de travail.

---

## Observation in situ

Observation de l'activité réalisée en direct, sur le terrain, pendant que l'opérateur accomplit sa tâche. L'observateur saisit les données en temps réel via ActoGraph.

---

## Observation vidéo

Observation différée à partir d'un enregistrement vidéo d'une séance de travail. Permet un visionnage multiple, des pauses et des annotations plus précises.

---

## Protocole d'observation

Structure définie en amont de l'observation permettant de définir les données à relever. Le protocole comprend deux niveaux :
- **Catégories** : regroupements de phénomènes homogènes
- **Observables** : événements ou états concrets que l'on observe et enregistre

---

## Catégorie

Groupe de comportements ou d'événements ayant une logique commune. Deux types :
- **État continu** : un seul observable actif à la fois (ex : "Posture")
- **Événement** : plusieurs occurrences possibles, instantanées (ex : "Interruption")

---

## Observable

Unité d'observation saisie lors de l'enregistrement. Représente un événement ou un état décrit dans le protocole.

- Type **Continu** : activé/désactivé manuellement (ON/OFF)
- Type **Événement** : action ponctuelle (push ON uniquement)

---

## Relevé horodaté

Enregistrement d'un observable avec un marquage temporel précis (date, heure, milliseconde). Permet la reconstitution de la chronologie des activités.

---

## Chronique d'activité (ou Graphe)

Visualisation graphique de l'ensemble des observations sur une timeline. Permet de visualiser les états et événements simultanés ou successifs sous forme de bandeaux colorés, de lignes ou de symboles.

---

## Statistiques

Fonctions d'analyse quantitative calculées sur la base des relevés enregistrés :
- Durées cumulées par observable ou catégorie
- Nombre d'occurrences
- Diagrammes secteurs, histogrammes
- Analyses croisées (catégorie x observable)

---

## Annotation

Ajout de commentaires textuels ou audio, horodatés, permettant de compléter les relevés d'observation par des éléments qualitatifs.

---

## Itérations d'analyse

Principe fondamental du travail avec ActoGraph : possibilité de revenir sur le protocole ou les relevés à tout moment pour ajuster, corriger ou enrichir les données avant l'analyse graphique ou statistique.

---

## Données combinées

Capacité à croiser différentes sources de données issues de l'observation :
- Comportementales
- Situationnelles
- Physiologiques
- Verbales
- Contextuelles (environnement, interactions collectives)
