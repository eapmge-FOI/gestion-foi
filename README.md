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
