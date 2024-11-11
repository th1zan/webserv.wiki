# NAME
`bind` - Associe une adresse locale à un socket

# SYNOPSIS
```c
#include <sys/types.h>
#include <sys/socket.h>

int bind(int sockfd, const struct sockaddr *addr, socklen_t addrlen);
```

# DESCRIPTION
La fonction `bind()` associe une adresse locale à un socket, identifié par le descripteur de fichier `sockfd`. 

Lorsqu'un socket est créé avec `socket()`, il existe uniquement dans l'espace de nom d'adressage de la machine hôte. 

`bind()` est utilisé pour associer ce socket à une adresse spécifique afin qu'il puisse recevoir des paquets envoyés à cette adresse.

## Arguments
- **sockfd** : Le descripteur de fichier du socket à associer à une adresse.
- **addr** : Un pointeur vers une structure `sockaddr` qui contient l'adresse à associer au socket.
- **addrlen** : La longueur de la structure d'adresse pointée par `addr`.

> [!info]
La structure `sockaddr` est une structure générique pour toutes les adresses de socket. voir aussi : [[z_struct sockaddr]] .
## Retour
En cas de succès, `bind()` renvoie 0. En cas d'échec, -1 est renvoyé et `errno` est défini pour indiquer l'erreur.

## Erreurs Courantes
- **EACCES** : L'utilisateur n'a pas les permissions nécessaires pour l'adresse spécifiée.
- **EADDRINUSE** : L'adresse spécifiée est déjà utilisée.
- **EBADF** : Le descripteur de fichier `sockfd` n'est pas valide.
- **EINVAL** : Le socket est déjà lié à une adresse.
- **ENOTSOCK** : `sockfd` ne désigne pas un socket.

# EXAMPLE
Voici un exemple de code qui crée un socket, puis utilise `bind()` pour associer une adresse locale.

```c
#include <sys/types.h>
#include <sys/socket.h>
#include <netinet/in.h>
#include <arpa/inet.h>
#include <unistd.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main() {
    int sockfd;
    struct sockaddr_in addr;

    // Créer le socket
    sockfd = socket(AF_INET, SOCK_STREAM, 0);
    if (sockfd == -1) {
        perror("socket");
        exit(EXIT_FAILURE);
    }

    // Initialiser l'adresse
    memset(&addr, 0, sizeof(addr));
    addr.sin_family = AF_INET;
    addr.sin_port = htons(8080);
    addr.sin_addr.s_addr = inet_addr("127.0.0.1");

    // Associer le socket à l'adresse
    if (bind(sockfd, (struct sockaddr *)&addr, sizeof(addr)) == -1) {
        perror("bind");
        close(sockfd);
        exit(EXIT_FAILURE);
    }

    // Le socket est maintenant associé à l'adresse 127.0.0.1:8080
    printf("Socket associé à l'adresse 127.0.0.1:8080\n");

    // Fermer le socket
    close(sockfd);
    return 0;
}
```

## SEE ALSO
- `socket(2)`
- `connect(2)`
- `listen(2)`
- `accept(2)`
