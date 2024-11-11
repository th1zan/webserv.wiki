# Description
La fonction `getaddrinfo` **convertit des noms d'hôtes et des services en adresses IP utilisables par des sockets**. Elle est utilisée pour résoudre les noms d'hôtes et les services en structures `addrinfo` qui peuvent être directement utilisées pour créer et configurer des sockets.

# Prototype
```c
int getaddrinfo(const char *node, const char *service, const struct addrinfo *hints, struct addrinfo **res);
```

# Paramètres
- **`node`** : 
  - Type : `const char *`
  - Description : Le nom d'hôte ou l'adresse IP à résoudre. Peut être `NULL` si seul le service est spécifié.

- **`service`** : 
  - Type : `const char *`
  - Description : Le nom du service ou le numéro de port à résoudre. Peut être `NULL` si seul le nom d'hôte est spécifié.

- **`hints`** : 
  - Type : `const struct addrinfo *`
  - Description : Un pointeur vers une structure `addrinfo` qui indique les critères de sélection. Peut être `NULL` pour utiliser les valeurs par défaut.

- **`res`** : 
  - Type : `struct addrinfo **`
  - Description : Un pointeur vers une variable de type `addrinfo` où les résultats seront stockés. Cette structure doit être libérée après utilisation avec `freeaddrinfo`.

# Retour
- Retourne `0` en cas de succès.
- Retourne une valeur non nulle en cas d'échec. Cette valeur peut être interprétée avec la fonction `gai_strerror` pour obtenir une chaîne de caractères décrivant l'erreur.

# Exemple d'utilisation
Voici un exemple d'utilisation de `getaddrinfo` pour résoudre un nom d'hôte et un service en une liste d'adresses IP :

```cpp
#include <sys/types.h>
#include <sys/socket.h>
#include <netdb.h>
#include <unistd.h>
#include <cstring>
#include <stdexcept>
#include <iostream>

void resolveHostname(const char *hostname, const char *service) {
    struct addrinfo hints, *res;
    std::memset(&hints, 0, sizeof(hints));
    hints.ai_family = AF_UNSPEC;      // IPv4 ou IPv6
    hints.ai_socktype = SOCK_STREAM;  // Socket de type stream (TCP)

    int status = getaddrinfo(hostname, service, &hints, &res);
    if (status != 0) {
        throw std::runtime_error("getaddrinfo error: " + std::string(gai_strerror(status)));
    }

    // Utiliser les informations de res...

    freeaddrinfo(res);  // Libérer la mémoire allouée par getaddrinfo
}

int main() {
    try {
        resolveHostname("www.example.com", "http");
        std::cout << "Hostname resolved successfully!" << std::endl;
    } catch (const std::exception &e) {
        std::cerr << e.what() << std::endl;
        return 1;
    }
    return 0;
}
```

# Explication de l'exemple
- **`hostname`** : Le nom d'hôte à résoudre (par exemple, "www.example.com").
- **`service`** : Le nom du service à résoudre (par exemple, "http").
- **`hints`** : Structure contenant des critères de sélection (ici, pour IPv4 ou IPv6 et une socket de type stream).
- **`res`** : Pointeur vers la structure où les résultats seront stockés.
- **`getaddrinfo`** : Résout le nom d'hôte et le service en une liste d'adresses.
- **`gai_strerror`** : Fournit une description textuelle de l'erreur si `getaddrinfo` échoue.
- **`freeaddrinfo`** : Libère la mémoire allouée par `getaddrinfo`.

# Bibliothèques et En-têtes

Pour utiliser `getaddrinfo` et les fonctions associées, vous devez inclure les en-têtes suivants :
- **<sys/types.h>** : Définit des types de données utilisés dans les appels système.
- **<sys/socket.h>** : Contient les définitions de structures et de constantes pour les opérations sur les sockets.
- **<netdb.h>** : Contient les définitions des structures et des fonctions pour la résolution des noms de domaine.
- **<unistd.h>** : Contient les définitions des fonctions de base des appels système, comme `close`.
- **<cstring.h>** : Pour les fonctions de manipulation des chaînes de caractères.

# Ressources
- [[z_struct addrinfo]]