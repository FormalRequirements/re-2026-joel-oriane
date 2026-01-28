# Projet Smart Home (MIB) – Méthodologie PEGS

Ce projet consiste en l'application de la méthodologie **PEGS** (*Problem, Environment, Goals, System / Requirements*) pour la spécification d'un système de maison intelligente (**Smart Home System – SHS**).

## Projet choisi : Maison Intelligente de Blagnac (MIB)

Le système étudié est basé sur la **Maison Intelligente de Blagnac**, un appartement expérimental destiné à l'assistance de personnes dépendantes à leur domicile.

L'objectif est de transformer un habitat passif en un environnement **intelligent**, capable de :

- Assurer la **sécurité des occupants** (détection de chute, incendie, intrusion).
- Améliorer le **confort et l’autonomie** (guidage nocturne, mobilier adaptatif).
- Gérer l’**énergie de manière responsable** (priorité aux énergies renouvelables).

## Membres du groupe (*re-2026-joel-oriane*)

| Nom          | Rôle                                   |
|--------------|----------------------------------------|
| **Joël Tchinda** | Requirements Engineer & Structuration PEGS |
| **Oriane Durel** | Domain Analysis & Validation Qualité        |

## Sources utilisées

Pour ce travail, nous nous appuyons sur les ressources suivantes :

- **Spécification initiale de la MIB** : disponible sur le site officiel `mi.iut-blagnac.fr`
- **Document d’étude de cas** : Chapitre 3 du support de cours *SysML (Papyrus-SysML)*
- **Référentiel PEGS** : principes de séparation Problème / Solution et hiérarchie des exigences

---
## Lien vers le github du projet 

https://github.com/riridrlmdj/projetQitab.git

## Structure attendu du Dépôt

Le projet suivra une organisation stricte afin de garantir la traçabilité des exigences :

```text
goals/         # Pourquoi le système existe (Objectifs)
environment/   # Contexte externe (Contraintes, Acteurs)
system/        # Réponse du système (Architecture logique)
requirements/  # Exigences détaillées (SR, FR, NFR, SAF, OR)
project/       # Gestion de projet (Planning, choix techniques)
