
# Intro
`FD_ZERO` et `FD_SET` sont des **macros** utilisées dans le contexte de la fonction `select()` permettant de traiter plusieurs connexions de manière non bloquante pour gérer les ensembles de descripteurs de fichiers dans des programmes C/C++ qui utilisent la programmation réseau.

`FD_ISSET` est une macro utilisée pour tester si un descripteur de fichier particulier est prêt à être lu, écrit, ou s'il a une erreur dans le cadre de l'utilisation de la fonction `select()`.
# FD_ZERO

- **Définition** : `FD_ZERO(fd_set *set)` initialise l'ensemble de descripteurs de fichiers passé en argument, le vidant de tous les descripteurs.
- **Utilisation** : Avant d'ajouter des descripteurs de fichiers à l'ensemble, il est nécessaire de l'initialiser avec `FD_ZERO`. Cela garantit que l'ensemble est propre et ne contient aucun descripteur de fichier précédent.
# FD_SET

- **Définition** : `FD_SET(int fd, fd_set *set)` ajoute le descripteur de fichier spécifié (ici, `fd`) à l'ensemble de descripteurs de fichiers passé en argument (`set`).
- **Utilisation** : Une fois que l'ensemble est initialisé avec `FD_ZERO`, tu peux ajouter les descripteurs de fichiers que tu souhaites surveiller (comme le socket du serveur) en utilisant `FD_SET`. Cela permet à `select()` de savoir quels descripteurs il doit surveiller pour voir s'ils sont prêts à être lus, écrits, ou s'ils ont une erreur.

## Exemple


```cpp
FD_ZERO(&readfds); // Réinitialise l'ensemble de descripteurs de fichiers
FD_SET(server_fd, &readfds); // Ajoute le socket du serveur à l'ensemble
```

- `FD_ZERO(&readfds)` efface tous les descripteurs de l'ensemble `readfds`.
- `FD_SET(server_fd, &readfds)` ajoute le descripteur de fichier du socket du serveur à l'ensemble `readfds`, ce qui indique à `select()` de surveiller ce socket pour les connexions entrantes.

# FD_ISSET

- **Définition** : `FD_ISSET(int fd, fd_set *set)` vérifie si le descripteur de fichier spécifié (`fd`) est présent dans l'ensemble de descripteurs de fichiers (`set`).
- **Utilisation** : Après l'appel à `select()`, tu peux utiliser `FD_ISSET` pour déterminer quels descripteurs de fichiers dans l'ensemble surveillé sont prêts. Cela te permet de savoir si tu peux lire ou écrire sur ce descripteur sans bloquer.

## Exemple

Dans ton code, après avoir appelé `select()`, tu peux voir un exemple d'utilisation de `FD_ISSET` :

```cpp
// Utilisation de select pour surveiller les descripteurs
select(max_fd + 1, &readfds, NULL, NULL, NULL);

// Traitement des descripteurs prêts
if (FD_ISSET(server_fd, &readfds)) {
    client_fd = accept(server_fd, (struct sockaddr *)&address, (socklen_t*)&addrlen);
    // Gérer la nouvelle connexion
}
```

- **Explication** :
  - Après l'appel à `select()`, tu vérifies si `server_fd` (le socket du serveur) est dans `readfds` en utilisant `FD_ISSET(server_fd, &readfds)`.
  - Si `FD_ISSET` retourne vrai, cela signifie que le socket du serveur a une connexion entrante prête à être acceptée, et tu peux appeler `accept()` pour gérer cette connexion.


