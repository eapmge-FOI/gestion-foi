# Gestion FOI

Outil de suivi des tâches de la formation initiale (écoles, modules, blocs, tâches), en une page HTML
avec Firebase (connexion Google + Firestore).

## Accès et rôles

À la première connexion, une personne demande l'accès avec ses initiales et reçoit un **code** à 6 caractères.
Un administrateur l'approuve depuis ⚙️ → *Utilisateurs et accès* en vérifiant le code de vive voix, puis fixe son rôle :

| Rôle | Peut |
|---|---|
| Admin | tout, y compris gérer les accès, importer, supprimer dans les sessions actives |
| Responsable | créer/modifier modules, blocs, tâches, sessions, modèles |
| Contributeur | changer le statut et les remarques de **toutes** les tâches (pour reprendre ou aider), sans toucher à leur structure |
| Lecteur | consulter uniquement |

Aucun nom ni e-mail n'est stocké dans l'application, uniquement des initiales.

## Mise en place (une seule fois par projet Firebase)

1. Console Firebase → Firestore → **Règles** : coller le contenu de `firestore.rules` puis *Publier*.
2. Se connecter une première fois à l'application : l'écran « en attente » affiche un code.
3. Console Firebase → Firestore → collection `users` → le document créé pour toi : ajouter les champs
   `status` = `active`, `role` = `admin`, `initials` = `TES_INITIALES`. (Seule étape manuelle : le premier admin.)
4. Authentication → Settings → **Authorized domains** : vérifier que le domaine d'hébergement y figure.

## Environnement de test

Renseigner `FIREBASE_CONFIGS.test` dans `index.html` avec la config d'un second projet Firebase, refaire la mise en place
ci-dessus sur ce projet, puis ouvrir la page avec `?env=test` (bandeau orange « ENVIRONNEMENT DE TEST »).
