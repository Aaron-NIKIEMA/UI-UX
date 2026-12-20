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
| 4 | Rapport de test (5 testeurs, SUS) et plan d'amélioration | À venir |
| Dossier | Page de titre, sommaire, assemblage final | À venir |

## Contenu du dépôt

```
livrables/
├── Partie1_Cadrage_besoins_exigences.pdf   # Partie 1 (13 pages)
├── Partie2_Architecture_wireframes.pdf     # Partie 2 (21 pages)
├── AnnexeA_Guide_entretien_reponses.pdf    # Annexe A (13 pages)
├── 01_besoins_exigences.html               # source de la Partie 1
├── 02_architecture_wireframes.html         # source de la Partie 2
└── A_guide_entretien_reponses.html         # source de l'annexe A
```

Les PDF sont les documents à lire et à rendre. Les fichiers HTML sont leurs sources : on corrige le HTML, puis on régénère le PDF.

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
