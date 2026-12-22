# Covoiturage à moto entre étudiants — dossier UI/UX

Projet du cours **Interfaces utilisateurs et expérience (UI/UX)**, S7 IA.
Cas filé : un service de covoiturage à moto entre particuliers à **Ouagadougou**.

Notre groupe (groupe de 3) conçoit le parcours du **passager étudiant** qui fait le trajet entre son domicile et le campus. Le groupe de 4 travaille sur le parcours du conducteur.

## Objectif

Permettre à un étudiant sans moto de trouver un trajet vers le campus, de savoir ce qu'il paie et avec qui il part, et de réagir si quelque chose ne se passe pas comme prévu. Le tout sur un Android d'entrée de gamme, en plein soleil, d'une seule main.

Le prototype tient en 4 écrans :

1. Chercher un trajet
2. Résultats : les frais et ce qui rassure
3. Confirmation et rappel
4. Problème : corriger ou signaler

## Avancement

| Partie | Contenu | État |
|---|---|---|
| 1 | Cadrage, méthode, besoins, contraintes, personas, parcours, exigences priorisées | Fait |
| 2 | Arborescence, navigation, wireframes annotés des 4 écrans et de leurs états | Fait |
| 3 | Prototype Figma documenté : parcours, choix justifiés, composants, contrastes, navigation, écrans annotés | Fait (2 corrections Figma restent, voir plus bas) |
| 4 | Protocole, rapport d'une série de 5 séances simulées, plan d'amélioration priorisé, limites | Fait ; à refaire avec de vrais testeurs |
| Annexe A | Guide d'entretien, recrutement anonymisé, réponses, verbatims, synthèse | Fait |
| Annexe B | Fiches d'observation : les 5 fiches de la série simulée, plus une fiche vierge | Fait |
| Annexe C | Journal de projet : qui a fait quoi, décisions, retours en arrière | Fait |
| Dossier | Page de titre, sommaire, Parties 1 à 4 et annexes en un seul PDF | Fait |

## Contenu du dépôt

```
livrables/
├── Dossier_Groupe3_Passager_etudiant.pdf   # Le dossier complet à rendre (102 pages)
├── Rapport_Covoiturage_passager_etudiant.pdf  # Rapport de projet en LaTeX (38 pages)
├── Partie1_Cadrage_besoins_exigences.pdf   # Partie 1 (13 pages)
├── Partie2_Architecture_wireframes.pdf     # Partie 2 (21 pages)
├── Partie3_Prototype_documente.pdf         # Partie 3 (21 pages)
├── Partie4_Tests_amelioration.pdf          # Partie 4 (16 pages)
├── AnnexeA_Guide_entretien_reponses.pdf    # Annexe A (13 pages)
├── AnnexeB_Fiches_observation.pdf          # Annexe B (13 pages)
└── AnnexeC_Journal_projet.pdf              # Annexe C (3 pages)
```

Le dossier complet reprend les sept PDF, avec une page de titre, un sommaire, une numérotation continue et des signets. Les PDF séparés restent pour relire une partie seule.

## Ce que disent les tests (série simulée)

- 24 tâches réussies sur 25 sans aide ; SUS moyen de 73,5 (seuil : 70).
- T1 (trouver et réserver) prend 78 s en médiane, pour un seuil de 60 s : la liste et la fiche sont longues à lire.
- Deux raccourcis du prototype trompent les testeurs : toutes les cartes ouvrent la fiche d'Inès (PB01), et Orange Money mène à « Paiement en cours » avant le trajet (PB02).
- Les cinq profils sont fictifs et les temps sont estimés (modèle KLM) : la série doit être refaite avec cinq vrais étudiants (Partie 4, 4.12).

## Répartition

| Personne | Responsable de |
|---|---|
| Personne 1 · OUEDRAOGO Yassine | Prototype Figma, relecture de 3.3 et 3.4, corrections |
| Personne 2 · YAMBOGO Brice | 3.1, 3.2 et 3.5 |
| Personne 3 · NIKIEMA Aaron | Parties 1, 2 et 4, annexes A, B et C, assemblage du dossier |

### Ce qu'il reste à faire avant le rendu

**Personne 1 : dans Figma** (l'accès automatique à Figma est bloqué par la limite du plan gratuit)

- PB01 : chaque carte de la liste (2a) doit ouvrir sa propre fiche. Dupliquer 2b pour Ousmane (300 FCFA, 6 h 20) et Moussa (200 FCFA, rond-point de la cité, sans casque), et relier leur « Voir et réserver ».
- PB02 : sur 2b-OM, « Réserver » doit mener à 3b (puis 3a) au lieu de 3d, avec « Vous payez 250 FCFA par Orange Money, à l'arrivée » sur « Mon trajet ».
- « Prévenir un proche » (écran 3a, calque BTN_PREVENIR_PROCHE) : passer de 50 à 52 px de haut.
- Partager le prototype : bouton Partager, accès « Toute personne disposant du lien », en lecture. Le lien est déjà sur la page de titre du dossier ; vérifier qu'il s'ouvre sans compte.

**Personne 3 : tests réels**

- Test à blanc, puis 5 séances avec 5 étudiants recrutés selon 4.2, une fiche vierge de l'annexe B par testeur.
- Remplacer les chiffres de 4.10 et mettre à jour le dossier.

**Ensemble** : relire tout le dossier (chacun doit pouvoir l'expliquer en entier), valider les points communs avec le groupe de 4, préparer l'oral.

## Partie 1 en chiffres

- 8 besoins (B1 à B8) et 11 contraintes (K1 à K11)
- 28 exigences priorisées en MoSCoW : 15 Must, 10 Should, 3 Could, 6 Won't
- 31 verbatims (V01 à V31), issus de 5 entretiens (P1 à P5)
- 5 tâches de test (T1 à T5), chacune avec un critère de réussite

Chaque exigence est reliée à un besoin et à sa source (verbatim, fiche du cas ou cours), et porte un critère de test mesurable : V → B → E → T.

## Partie 2 en chiffres

- 2 branches dans l'arborescence : « Trouver un trajet » et « Mon trajet »
- Navigation : accueil par tâches, parcours linéaire en 3 étapes pour réserver, liste puis détail
- 4 écrans et la fiche de réservation, 40 annotations, 12 états dessinés
- 3 touchers pour trouver un trajet, 6 pour le réserver
- 28 exigences sur 28 placées dans les écrans

## Règles du projet

- Anonymat : aucun nom, numéro de téléphone ni plaque réels dans les documents.
- Personne ne monte à moto : tout se teste sur le prototype.
- Aucune promesse faite aux personnes rencontrées.
- Hors périmètre : développement, paiement réel, gestion de compte, notation détaillée.
- Une seule appli, un seul design system : celui du côté conducteur (Figma « IIAAS7 »), avec le même vocabulaire (« FCFA », « Étudiant vérifié », « Étape 1/3 »).
