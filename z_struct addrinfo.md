```table-of-contents
```
# Contexte
1. **Entrée du Nom de Domaine** :  
    On commence par entrer un nom de domaine (par exemple, "[www.example.com"](http://www.example.com%22/)) et un service (par exemple, "http").
    
2. **Résolution du Nom de Domaine** :  
    La fonction `getaddrinfo` utilise le DNS pour convertir ce nom de domaine en une ou plusieurs adresses IP. Cela peut inclure des adresses IPv4 et/ou IPv6.
    
3. **Stockage des Adresses IP** :  
    Les adresses IP obtenues sont stockées dans une liste chaînée de structures `addrinfo`. Chaque structure contient des informations sur l'adresse IP, ainsi que des préférences pour la configuration des sockets.
    
4. **Configuration des Sockets** :  
    Les informations de chaque structure `addrinfo` peuvent être utilisées pour configurer un socket. Un socket est un point de communication entre deux ordinateurs. Chaque ordinateur doit avoir un socket configuré pour pouvoir communiquer.
    
5. **Affichage et Utilisation des Adresses** :  
    Le programme parcourt chaque adresse IP obtenue, convertit l'adresse en une chaîne de caractères lisible et l'affiche. Ces adresses peuvent ensuite être utilisées pour établir des connexions réseau.

# Utilité de `addrinfo`

La structure `addrinfo` est utilisée par la fonction `getaddrinfo` pour stocker les informations de résolution de noms d'hôtes et de services. 

Elle contient plusieurs champs qui décrivent les adresses de réseau et les types de sockets.

# Définition de la structure `addrinfo`
Voici la définition typique de la structure `addrinfo` :

```c
struct addrinfo {
    int              ai_flags;      // Options de la requête
    int              ai_family;     // Famille d'adresse (AF_INET, AF_INET6, etc.)
    int              ai_socktype;   // Type de socket (SOCK_STREAM, SOCK_DGRAM, etc.)
    int              ai_protocol;   // Protocole (IPPROTO_TCP, IPPROTO_UDP, etc.)
    size_t           ai_addrlen;    // Longueur de l'adresse
    struct sockaddr *ai_addr;       // Adresse de socket
    char            *ai_canonname;  // Nom canonique complet
    struct addrinfo *ai_next;       // Pointeur vers la prochaine structure addrinfo
};
```

### Description des champs

- **`ai_flags`** :
  - Type : `int`
  - Description : Options de la requête, définies par des constantes comme `AI_PASSIVE`, `AI_CANONNAME`, etc.
  - Exemple : `AI_PASSIVE` pour indiquer que l'adresse IP doit être utilisable par `bind`.

- **`ai_family`** :
  - Type : `int`
  - Description : Famille d'adresse. Peut être `AF_INET` pour IPv4, `AF_INET6` pour IPv6, ou `AF_UNSPEC` pour indiquer qu'on accepte les deux.
  - Exemple : `AF_INET` pour IPv4.

- **`ai_socktype`** :
  - Type : `int`
  - Description : Type de socket. Peut être `SOCK_STREAM` pour TCP, `SOCK_DGRAM` pour UDP, etc.
  - Exemple : `SOCK_STREAM` pour une socket de type stream (TCP).

- **`ai_protocol`** :
  - Type : `int`
  - Description : Protocole à utiliser. Peut être `IPPROTO_TCP`, `IPPROTO_UDP`, ou `0` pour laisser le système choisir.
  - Exemple : `IPPROTO_TCP` pour utiliser le protocole TCP.

- **`ai_addrlen`** :
  - Type : `size_t`
  - Description : Longueur de l'adresse pointée par `ai_addr`.
  - Exemple : La longueur de la structure `sockaddr_in` pour IPv4.

- **`ai_addr`** :
  - Type : `struct sockaddr *`
  - Description : Pointeur vers une structure contenant l'adresse de socket.
  - Exemple : Une structure `sockaddr_in` pour IPv4 ou `sockaddr_in6` pour IPv6.

- **`ai_canonname`** :
  - Type : `char *`
  - Description : Pointeur vers une chaîne de caractères contenant le nom canonique complet de l'hôte.
  - Exemple : "www.example.com"

- **`ai_next`** :
  - Type : `struct addrinfo *`
  - Description : Pointeur vers la prochaine structure `addrinfo` dans la liste. Permet de chaîner plusieurs résultats.
  - Exemple : Pointeur vers la prochaine adresse résolue si plusieurs adresses correspondent.

# Exemple d'utilisation de la structure `addrinfo`

```cpp
#include <sys/types.h>
#include <sys/socket.h>
#include <netdb.h>
#include <unistd.h>
#include <cstring>
#include <stdexcept>
#include <iostream>

void resolveHostname(const char *hostname, const char *service) {
    struct addrinfo hints, *res, *p;
    std::memset(&hints, 0, sizeof(hints));
    hints.ai_family = AF_UNSPEC;      // IPv4 ou IPv6
    hints.ai_socktype = SOCK_STREAM;  // Socket de type stream (TCP)

    int status = getaddrinfo(hostname, service, &hints, &res);
    if (status != 0) {
        throw std::runtime_error("getaddrinfo error: " + std::string(gai_strerror(status)));
    }

    // Parcourir les résultats
    for (p = res; p != nullptr; p = p->ai_next) {
        char ipstr[INET6_ADDRSTRLEN];
        void *addr;
        const char *ipver;

        // Obtenir le pointeur vers l'adresse (IPv4 ou IPv6)
        if (p->ai_family == AF_INET) { // IPv4
            struct sockaddr_in *ipv4 = (struct sockaddr_in *)p->ai_addr;
            addr = &(ipv4->sin_addr);
            ipver = "IPv4";
        } else { // IPv6
            struct sockaddr_in6 *ipv6 = (struct sockaddr_in6 *)p->ai_addr;
            addr = &(ipv6->sin_addr);
            ipver = "IPv6";
        }

        // Convertir l'adresse IP en chaîne de caractères
        inet_ntop(p->ai_family, addr, ipstr, sizeof(ipstr));
        std::cout << "  " << ipver << ": " << ipstr << std::endl;
    }

    // Libérer la mémoire allouée par getaddrinfo
    freeaddrinfo(res);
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


