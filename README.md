# Bibliotek

Gestion d'une petite bibliothèque en ligne de commande : inscriptions, emprunts, retours et rappels de retard. Le tout est écrit en Bash, avec de simples fichiers texte comme base de données.

Projet réalisé par **Samuel Dartevelle** et **Geoffrey Rigal** dans le cadre de la SAÉ 1.03 « Installation d'un poste pour le développement » (BUT 1ère année, IUT du Limousin, 2025/2026).

La SAÉ comprenait aussi l'installation d'une machine virtuelle Debian et la création des comptes utilisateurs. Ces étapes sont décrites dans le [rapport](SAES103_G2B_DAR_RIG.pdf) ; ce dépôt contient la partie bibliothèque.

## Structure

```
.
├── Bdd/                      Données (champs séparés par « ; »)
│   ├── membres
│   ├── livres
│   ├── exemplaires
│   └── emprunts
├── Scripts/
│   ├── inscrire.bash         Ajouter un adhérent ou un livre
│   ├── demande.bash          Emprunter un livre
│   ├── rend.bash             Rendre un livre
│   ├── rappel.bash           Lister les emprunts en retard
│   ├── comptemps.bash        Comparer une date à la date courante
│   └── retirer.bash          Vide (non implémenté)
├── Sujet/                    Sujet de la SAÉ (4 pages)
└── SAES103_G2B_DAR_RIG.pdf   Rapport
```

## Utilisation

Prérequis : Linux avec Bash et les outils GNU usuels (`sed`, `cut`, `date`).

Les chemins vers `Bdd/` sont relatifs : **lancez les scripts depuis le dossier `Scripts/`**.

```bash
cd Scripts
```

| Action | Commande |
| --- | --- |
| Inscrire un adhérent | `./inscrire.bash -a nom prenom adresse` |
| Ajouter un livre | `./inscrire.bash -l titre auteur` |
| Emprunter un livre | `./demande.bash nom titre` |
| Rendre un livre | `./rend.bash nom titre` |
| Afficher les retards (un mois ou plus) | `./rappel.bash` |
| Comparer une date à aujourd'hui | `./comptemps.bash jour mois année heure:minute:secondes` |

Les noms et les titres ne doivent pas contenir d'espace : utilisez `_` (par exemple `le_petit_prince`).

Si le livre existe déjà (même titre et même auteur), `inscrire.bash -l` lui ajoute un exemplaire.

### Exemple

```console
$ ./inscrire.bash -a durand alice limoges
L'adhérant durand alice à été ajouté.
$ ./inscrire.bash -l dune herbert
Le livre dune à été ajouté.
$ ./demande.bash durand dune
l'exemplaire 1 du livre dune à bien été emprunté par durand
$ ./rend.bash durand dune
L'adhérant 'durand' à bien rendu 'dune'.
```

### Valeurs affichées par `comptemps.bash`

| Valeur | Date fournie |
| --- | --- |
| `0` | Aujourd'hui ou dans le futur |
| `1` | Il y a un an ou plus |
| `2` | Entre un mois et un an |
| `3` | Il y a moins d'un mois |

L'heure est demandée mais n'est pas prise en compte dans la comparaison.

## Format des données

| Fichier | Format d'une ligne | Exemple |
| --- | --- | --- |
| `membres` | `num_membre;nom;prenom;adresse` | `3;nom3;prenom3;ville3` |
| `livres` | `num_livre;titre;auteur` | `5;le_petit_prince;st_exupery` |
| `exemplaires` | `num_livre;num_exemplaire;disponibilité` (`oui`/`non`) | `5;2;oui` |
| `emprunts` | `num_membre;num_livre;num_exemplaire;date` | `3;5;1;19 11 2025 20:55:08` |

Les numéros sont attribués automatiquement.

## Limites connues

- **Homonymes** : les adhérents sont identifiés par leur seul nom de famille, et les livres par leur seul titre.
- **Codes de retour** : `demande.bash` et `rend.bash` renvoient `0` même si l'adhérent, le livre ou l'emprunt est introuvable.
- **Performances** : les fichiers sont parcourus ligne par ligne, ce qui devient lent sur de gros volumes.
- **Suppression** : `retirer.bash` n'est pas implémenté.
