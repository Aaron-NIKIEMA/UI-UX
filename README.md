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
| Annexe A | Guide d'entretien, recrutement anonymisé, réponses, verbatims, synthèse | Fait |
| 2 | Arborescence, navigation, wireframes annotés des 4 écrans et de leurs états | Fait |
| 3 | Prototype Figma documenté : composants, contrastes, navigation | À venir |
| 4 | Protocole de test, rapport (5 testeurs, SUS) et plan d'amélioration | Protocole prêt, résultats après les séances |
| Annexe B | Fiches d'observation, une par testeur (U1 à U5) | Prêt à imprimer |
| Dossier | Page de titre, sommaire, assemblage final | À venir |

## Contenu du dépôt

```
livrables/
├── Partie1_Cadrage_besoins_exigences.pdf   # Partie 1 (13 pages)
├── Partie2_Architecture_wireframes.pdf     # Partie 2 (21 pages)
├── Partie4_Tests_amelioration.pdf          # Partie 4 (12 pages)
├── AnnexeA_Guide_entretien_reponses.pdf    # Annexe A (13 pages)
└── AnnexeB_Fiches_observation.pdf          # Annexe B (11 pages)
```

Un PDF par partie pour l'instant. À la fin, tout est assemblé en un seul dossier PDF.

## Répartition

Les Parties 1 et 2 et l'annexe A sont faites : elles comptent dans la part de la personne 3. Les deux autres membres choisissent entre eux les rôles 1 et 2.

### Personne 1 : design system et écrans 3 et 4

- Figma : copier la page « 01 - Design System » du groupe de 4 sans toucher aux 10 composants communs.
- Figma : créer les composants passager (C11 et suivants : carte trajet, statut en étapes, feuille, choix de paiement, champ repère, sens aller/retour, rappel), chacun avec ses états (repos, actif, désactivé, chargement, succès, erreur).
- Figma : écrans 3 et 4 en haute fidélité, avec leurs états.
- Dossier : 3.3 (catalogue des composants et règles d'usage) et 3.4 (contrastes et zones tactiles).
- Interlocuteur du groupe de 4 pour les points communs.

### Personne 2 : écrans 1 et 2, puis prototype

- Figma : écrans 1 et 2 en haute fidélité (recherche, liste des conducteurs, fiche, récapitulatif), avec leurs états.
- Figma : prototype relié selon le schéma de navigation de la Partie 2, avec T1 à T5 jouables de bout en bout (T5 hors connexion).
- Dossier : 3.1 (parcours couverts), 3.2 (choix d'interface reliés aux exigences) et 3.5 (écrans annotés).

### Personne 3 : tests et dossier

- Fait : Parties 1 et 2, annexe A, protocole de test (4.1 à 4.9), fiches d'observation (annexe B).
- Recruter 5 étudiants (U1 à U5), faire un test à blanc, puis animer les 5 séances.
- Dossier : 4.10 à 4.12 (résultats, problèmes, plan d'amélioration).
- Tenir le journal de projet : qui fait quoi, décisions, retours en arrière.
- Assembler le dossier final en un seul PDF : couverture, sommaire, parties 1 à 4, annexes.

### Ensemble

- Relire les Parties 1 et 2.
- Faire valider par le groupe de 4 les points communs : choix Orange Money, Moov Money ou Espèces côté passager (« Mobile Money » côté conducteur), flux demande puis acceptation, motifs de signalement en miroir, bouton rouge « Urgence ».
- Séances de test : la personne 3 anime, la personne 1 ou 2 observe.
- Préparer l'oral.

### Qui attend quoi

- La personne 1 livre d'abord les composants : la personne 2 en a besoin pour ses écrans.
- Le test à blanc commence quand le prototype de la personne 2 est prêt.
- Les personnes 1 et 2 remettent leur texte et les exports de leurs écrans à la personne 3, qui les met à la charte du dossier.
- Une branche par personne ; un autre membre relit avant le passage sur `main`.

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
