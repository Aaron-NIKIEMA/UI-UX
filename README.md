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
| 3 | Prototype Figma documenté : composants, contrastes, navigation | Figma fait ; 3.3 et 3.4 écrites ; 3.1, 3.2 et 3.5 à écrire |
| 4 | Protocole de test, rapport (5 testeurs, SUS) et plan d'amélioration | Protocole prêt, résultats après les séances |
| Annexe B | Fiches d'observation, une par testeur (U1 à U5) | Prêt à imprimer |
| Dossier | Page de titre, sommaire, assemblage final | À venir |

## Contenu du dépôt

```
livrables/
├── Partie1_Cadrage_besoins_exigences.pdf   # Partie 1 (13 pages)
├── Partie2_Architecture_wireframes.pdf     # Partie 2 (21 pages)
├── Partie3_Prototype_documente.pdf         # Partie 3, sections 3.3 et 3.4 (11 pages)
├── Partie4_Tests_amelioration.pdf          # Partie 4 (12 pages)
├── AnnexeA_Guide_entretien_reponses.pdf    # Annexe A (13 pages)
└── AnnexeB_Fiches_observation.pdf          # Annexe B (11 pages)
```

Un PDF par partie pour l'instant. À la fin, tout est assemblé en un seul dossier PDF.

## Répartition

### Ce qui est fait

- Partie 1 : recherche utilisateur (besoins, personas, exigences)
- Partie 2 : organisation de l'appli et les 4 écrans dessinés en gris (wireframes)
- Partie 3, Figma : design system, les 4 écrans en couleur et le prototype cliquable (boutons à 48 px minimum, tous les boutons des tâches T1 à T5 reliés, appels et SMS simulés)
- Partie 3, texte : 3.3 (les 15 composants et les 11 règles) et 3.4 (contrastes, cibles, tailles de texte et navigation, mesurés sur tout le prototype)
- Partie 4 : comment on va tester (les résultats viendront après les tests)
- Annexe A : guide d'entretien
- Annexe B : fiches à remplir pendant les tests

### Ce qu'il reste à faire

**Personne 1 : Figma, avant le test à blanc**

- Relire 3.3 et 3.4 et dire ce qui ne va pas.
- Passer « Prévenir un proche » et « Voir mon trajet » de 48-50 px à 52 px, comme les autres boutons bleus (voir 3.4).
- Partager le prototype en lecture (« Toute personne disposant du lien ») et envoyer le lien à la personne 3 : il doit figurer dans le dossier.

**Personne 2 : sections 3.1, 3.2 et 3.5**

- 3.1 : les parcours couverts par le prototype.
- 3.2 : pourquoi ces choix, reliés aux exigences de la Partie 1.
- 3.5 : les écrans annotés.

**Personne 3 : tests et dossier**

- Test à blanc, puis 5 séances avec 5 étudiants (U1 à U5).
- Remplir 4.10 à 4.12 : résultats, problèmes, plan d'amélioration.
- Journal de projet, page de titre, sommaire, assemblage du PDF final.

**Ensemble** : relire tout le dossier (chacun doit pouvoir l'expliquer en entier), valider les points communs avec le groupe de 4, préparer l'oral.

Les personnes 1 et 2 envoient leur texte (Word ou Google Docs) et leurs captures Figma à la personne 3, qui met tout dans le PDF final.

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
