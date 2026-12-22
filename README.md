# Covoiturage à moto entre étudiants — dossier UI/UX

Projet du cours **Interfaces utilisateurs et expérience (UI/UX)**, S7 IA, 2iE (enseignant : KINI Steve).
Cas filé : un service de covoiturage à moto entre particuliers à **Ouagadougou**.

Nous concevons le parcours du **passager étudiant**, celui qui va de chez lui au campus sans moto. Le parcours du conducteur est conçu par une autre équipe ; les deux côtés partagent le même design system et le même vocabulaire.

## Objectif

Permettre à un étudiant sans moto de trouver un trajet vers le campus, de savoir ce qu'il paie et avec qui il part, et de réagir si quelque chose ne se passe pas comme prévu. Le tout sur un Android d'entrée de gamme, en plein soleil, d'une seule main.

Le prototype tient en quatre écrans :

1. Chercher un trajet
2. Résultats : les frais et ce qui rassure
3. Confirmation et rappel
4. Problème : corriger ou signaler

## Le rapport

Le document principal est `livrables/Rapport_Covoiturage_passager_etudiant.pdf` (38 pages). Il réunit tout le projet :

- la recherche utilisateur : cadrage, entretiens, besoins et contraintes, personas, parcours et 28 exigences priorisées ;
- l'architecture de l'information et les wireframes annotés des quatre écrans, avec leurs états ;
- le prototype Figma documenté : parcours couverts, choix justifiés, composants, contrastes et écrans annotés ;
- le protocole de test, les résultats des cinq séances et le plan d'amélioration ;
- en annexe, le guide d'entretien et les réponses, les verbatims, les fiches d'observation et le journal de projet.

## Contenu du dépôt

```
livrables/
├── Rapport_Covoiturage_passager_etudiant.pdf  # Le rapport de projet (38 pages)
├── Dossier_Groupe3_Passager_etudiant.pdf     # Version longue, toutes les parties réunies (102 pages)
├── Partie1_Cadrage_besoins_exigences.pdf     # Partie 1 (13 pages)
├── Partie2_Architecture_wireframes.pdf       # Partie 2 (21 pages)
├── Partie3_Prototype_documente.pdf           # Partie 3 (21 pages)
├── Partie4_Tests_amelioration.pdf            # Partie 4 (16 pages)
├── AnnexeA_Guide_entretien_reponses.pdf      # Annexe A (13 pages)
├── AnnexeB_Fiches_observation.pdf            # Annexe B (13 pages)
└── AnnexeC_Journal_projet.pdf                # Annexe C (3 pages)
```

Les PDF par partie sont des versions plus détaillées, pratiques pour relire une partie seule.

## Ce que montrent les tests

- 24 tâches réussies sur 25 sans aide, et un SUS moyen de 73,5 (notre seuil était de 70).
- Trouver et réserver un trajet (T1) prend 78 s en médiane, pour un seuil de 60 s : la liste et la fiche demandent trop de lecture.
- Deux raccourcis du prototype ont trompé les testeurs : toutes les cartes ouvrent la fiche d'Inès (PB01), et Orange Money mène à « Paiement en cours » avant même le trajet (PB02). Ce sont les deux premières corrections du plan d'amélioration.

## Répartition

| Membre | Responsable de |
|---|---|
| OUEDRAOGO Yassine | Prototype Figma, composants et vérification des contrastes, des cibles et de la navigation (3.3 et 3.4) |
| YAMBOGO Brice | Parcours couverts, choix justifiés et écrans annotés (3.1, 3.2 et 3.5) |
| NIKIEMA Aaron | Recherche, architecture et tests (parties 1, 2 et 4), annexes, assemblage des documents |

## La recherche en chiffres

- 8 besoins (B1 à B8) et 11 contraintes (K1 à K11)
- 28 exigences priorisées en MoSCoW : 15 Must, 10 Should, 3 Could, et 6 fonctions écartées (Won't)
- 31 verbatims (V01 à V31), tirés de 5 entretiens (P1 à P5)
- 5 tâches de test (T1 à T5), chacune avec son critère de réussite

Chaque exigence est reliée à un besoin et à sa source (verbatim, fiche du cas ou cours), et porte un critère de test mesurable : V → B → E → T.

## L'architecture en chiffres

- 2 branches dans l'arborescence : « Trouver un trajet » et « Mon trajet »
- Navigation : accueil par tâches, réservation en 3 étapes, liste puis détail
- 4 écrans et la fiche de réservation, 40 annotations, 12 états dessinés
- 3 touchers pour trouver un trajet, 6 pour le réserver
- Les 28 exigences placées dans les écrans

## Règles du projet

- Anonymat : aucun nom, numéro de téléphone ni plaque réels dans les documents.
- Personne ne monte à moto : tout se teste sur le prototype.
- Aucune promesse faite aux personnes rencontrées.
- Hors périmètre : développement, paiement réel, gestion de compte, notation détaillée.
- Une seule appli, un seul design system : celui du côté conducteur (Figma « IIAAS7 »), avec le même vocabulaire (« FCFA », « Étudiant vérifié », « Étape 1/3 »).
