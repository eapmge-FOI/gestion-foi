# Gestion FOI

Outil de suivi des tâches de la formation initiale (écoles, modules, blocs, tâches), en une page HTML
avec Firebase (connexion Google + Firestore).

## Connexion

L'équipe utilise un ou deux **comptes Google partagés**. Les règles Firestore (`firestore.rules`, un modèle à adapter)
n'autorisent que ces adresses. Aucun nom ni e-mail personnel n'est stocké dans l'application, uniquement des initiales.

## Qui es-tu ?

L'ouverture de l'application ne demande rien. Quand quelqu'un **modifie** quelque chose, l'application demande « Qui es-tu ? »
et enregistre les initiales avec la modification (« Dernière modification : NMA · date » sur la tâche).
Le choix est retenu 15 minutes d'inactivité sur l'appareil, puis redemandé. Le bouton 👤 en haut permet de changer de personne.

| Rôle | Peut modifier |
|---|---|
| Membre | le statut et les remarques des tâches (toutes les tâches, pour reprendre ou aider) |
| Responsable | + sessions, modèles, modules, blocs, tâches, duplications |
| Admin | + suppressions en session active, imports, liste des personnes (⚙️ → Personnes) |

Il n'y a pas de code : n'importe qui peut choisir les initiales d'un autre. C'est de la traçabilité et un garde-fou contre
les erreurs, pas une sécurité. La vraie protection est la liste de comptes Google autorisés dans les règles Firestore.

## Premier démarrage

Tant qu'aucun admin n'est défini, tout est ouvert. Ouvrir ⚙️ → **Personnes**, saisir les initiales de l'équipe,
donner le rôle Admin à au moins une personne, enregistrer.

## Données (schéma v2)

Les données ne sont plus dans un seul document : chaque formation, module et bloc est un document Firestore
(les tâches restent dans leur bloc), les réglages sont dans `meta/config` et le journal dans `history`.

- **Pas de limite de taille globale** (Firestore limite un document à 1 Mo ; ici c'était l'ensemble des données).
- **Plusieurs personnes en même temps** : chaque modification n'écrit que les éléments touchés. Deux personnes qui modifient
  deux tâches différentes d'un même bloc ne s'écrasent plus (fusion par tâche). Si elles modifient la *même* tâche
  en même temps, la dernière enregistrée gagne. Un élément supprimé par quelqu'un d'autre n'est pas recréé.
- **Historique** (⚙️ → Historique) : qui a modifié quoi et quand, avec les anciennes et nouvelles valeurs
  (statut, responsable, titre, dates…). Les imports et suppressions en masse sont résumés en une ligne.
  L'auteur est la personne identifiée par « Qui es-tu ? » (vide tant qu'aucun admin n'est défini).
  Le journal n'est jamais purgé automatiquement.
- **Migration** : à la première ouverture après la mise à jour, l'application éclate l'ancien document `data/appState`
  vers les nouvelles collections. Cet ancien document **n'est pas modifié ni supprimé** : il reste comme sauvegarde
  d'avant migration. Après la migration, tout le monde doit recharger la page : une ancienne version encore ouverte
  continuerait d'écrire dans l'ancien document, et ces modifications ne seraient pas reprises.
- **Règles Firestore** : la règle `match /{document=**}` du modèle ci-dessus couvre déjà les nouvelles collections.
  Rien à changer.

## Calendrier

Bouton 📅 de l'écran principal. Vue année (12 mois) ou vue mois. Deux types de repères : la date d'un bloc (carré bleu)
et l'échéance d'une tâche (pastille, couleur = état, comme dans le reste de l'outil). Clic sur un jour : détail en dessous ;
clic sur une tâche : navigation vers son bloc. Filtres : responsable, corps, session, masquer les terminées, inclure les archivées.
Les modèles et les blocs sans date n'apparaissent pas.

## Commentaires

Chaque tâche a un fil de commentaires (dans le détail de la tâche) : auteur (initiales de « Qui es-tu ? »), date, texte.
Les commentaires s'ajoutent, ils ne se modifient pas. Seul l'auteur ou un admin peut en supprimer un (les comptes étant
partagés, « l'auteur » repose sur les initiales choisies : c'est une aide, pas une sécurité). Ajouts et suppressions sont dans
l'historique. Deux personnes qui commentent la même tâche en même temps ne s'écrasent pas.
Le champ « Remarques / Suivi » reste en place : c'est l'état actuel de la tâche, le fil sert à la discussion datée.
Dupliquer un bloc ou un module, ou déployer un modèle, ne recopie pas les commentaires.
