# NAME
`socket` - Crée un point de communication (socket)

# SYNOPSIS
```c
#include <sys/types.h>
#include <sys/socket.h>

int socket(int domain, int type, int protocol);
```

# DESCRIPTION
La fonction `socket()` crée un point de communication (socket) et renvoie un descripteur de fichier qui peut être utilisé pour référencer le socket dans les appels de fonctions ultérieurs. Les sockets permettent la communication entre des processus sur la même machine ou sur des machines différentes via un réseau.

## Arguments
- **domain** : Spécifie le domaine de communication dans lequel le socket sera utilisé. Quelques valeurs courantes incluent :
  - `AF_INET` : IPv4
  - `AF_INET6` : IPv6
  - `AF_UNIX` : Communication locale (UNIX domain)

- **type** : Spécifie le type de socket. Quelques valeurs courantes incluent :
  - `SOCK_STREAM` : Pour les connexions TCP (fiables, basées sur le flux)
  - `SOCK_DGRAM` : Pour les connexions UDP (non fiables, basées sur les datagrammes)
  - `SOCK_RAW` : Pour les paquets bruts (utilisé pour accéder aux protocoles de couche inférieure)

- **protocol** : Spécifie le protocole spécifique à utiliser avec le socket. Si ce paramètre est 0, le système choisit un protocole par défaut approprié pour le type de socket spécifié. Quelques valeurs possibles incluent :
  - `IPPROTO_TCP` : Pour TCP
  - `IPPROTO_UDP` : Pour UDP

## Retour
En cas de succès, `socket()` renvoie un descripteur de fichier non négatif. En cas d'échec, -1 est renvoyé et `errno` est défini pour indiquer l'erreur.

## Erreurs Courantes
- **EACCES** : L'utilisateur n'a pas les permissions nécessaires pour créer le socket.
- **EAFNOSUPPORT** : Le domaine spécifié n'est pas supporté.
- **EINVAL** : Le paramètre `type` n'est pas valide.
- **EMFILE** : Le processus a atteint la limite de descripteurs de fichiers ouverts.
- **ENFILE** : Le système a atteint la limite de descripteurs de fichiers ouverts.
- **ENOBUFS** ou **ENOMEM** : Les ressources système nécessaires pour créer le socket ne sont pas disponibles.
- **EPROTONOSUPPORT** : Le protocole ou la combinaison de protocole et de type n'est pas supporté dans ce domaine.

# EXAMPLE
Voici un exemple de code qui crée un socket pour une connexion TCP sur IPv4.

```c
#include <sys/types.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <unistd.h>
#include <stdio.h>
#include <stdlib.h>

int main() {
    int sockfd;

    // Créer le socket
    sockfd = socket(AF_INET, SOCK_STREAM, 0);
    if (sockfd == -1) {
        perror("socket");
        exit(EXIT_FAILURE);
    }

    // Le socket est maintenant créé
    printf("Socket créé avec succès\n");

    // Fermer le socket
    close(sockfd);
    return 0;
}
```

# SEE ALSO
- `bind(2)`
- `connect(2)`
- `listen(2)`
- `accept(2)`
