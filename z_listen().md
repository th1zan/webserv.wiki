# NAME
`listen` - Met un socket en mode écoute

# SYNOPSIS
```c
#include <sys/types.h>
#include <sys/socket.h>

int listen(int sockfd, int backlog);
```

# DESCRIPTION
La fonction `listen()` marque le socket spécifié par `sockfd` comme un socket passif, c'est-à-dire un socket qui sera utilisé pour accepter les connexions entrantes avec `accept()`. Le socket doit être un socket de type `SOCK_STREAM` ou `SOCK_SEQPACKET`.

## Arguments
- **sockfd** : Le descripteur de fichier du socket à mettre en mode écoute.
- **backlog** : La taille de la file d'attente des connexions en attente. Ce paramètre indique le nombre maximum de connexions en attente qui peuvent être maintenues par le système pour ce socket. Si une nouvelle connexion arrive alors que la file d'attente est pleine, le client recevra une erreur.

## Retour
En cas de succès, `listen()` renvoie 0. En cas d'échec, -1 est renvoyé et `errno` est défini pour indiquer l'erreur.

## Erreurs Courantes
- **EADDRINUSE** : L'adresse est déjà utilisée.
- **EBADF** : `sockfd` n'est pas un descripteur de fichier valide.
- **ENOTSOCK** : `sockfd` ne désigne pas un socket.
- **EOPNOTSUPP** : Le socket n'est pas de type `SOCK_STREAM` ou `SOCK_SEQPACKET`.

# EXAMPLE
Voici un exemple de code qui crée un socket, le lie à une adresse locale, et le met en mode écoute.

```c
#include <sys/types.h>
#include <sys/socket.h>
#include <netinet/in.h>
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
    addr.sin_addr.s_addr = INADDR_ANY;

    // Associer le socket à l'adresse
    if (bind(sockfd, (struct sockaddr *)&addr, sizeof(addr)) == -1) {
        perror("bind");
        close(sockfd);
        exit(EXIT_FAILURE);
    }

    // Mettre le socket en mode écoute
    if (listen(sockfd, 10) == -1) {
        perror("listen");
        close(sockfd);
        exit(EXIT_FAILURE);
    }

    // Le socket est maintenant en mode écoute sur le port 8080
    printf("Socket en mode écoute sur le port 8080\n");

    // Fermer le socket
    close(sockfd);
    return 0;
}
```

# SEE ALSO
- `socket(2)`
- `bind(2)`
- `accept(2)`
- `connect(2)`
