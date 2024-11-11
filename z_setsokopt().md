# Description
La fonction `setsockopt` configure les options d'une socket. Elle permet de définir divers comportements et propriétés de la socket, comme la réutilisation d'adresses, les délais, la taille des tampons, etc.
# Bibliothèques et En-têtes

La fonction `setsockopt` fait partie de l'API des sockets de Berkeley (BSD Sockets API), qui est utilisée pour la programmation réseau en C/C++. Pour utiliser `setsockopt` et d'autres fonctions de l'API des sockets voici les principales bibliothèques et en-têtes nécessaires :

- **<sys/types.h>** : Définit des types de données utilisés dans les appels système.
- **<sys/socket.h>** : Contient les définitions de structures et de constantes pour les opérations sur les sockets.
- **<netinet/in.h>** : Contient les définitions des structures pour les opérations de réseau, notamment les adresses IP.
- **<arpa/inet.h>** : Fournit des fonctions pour la manipulation des adresses IP.
- **<unistd.h>** : Contient les définitions des fonctions de base des appels système, comme `close`.
# Prototype
```c
int setsockopt(int socket, int level, int option_name, const void *option_value, socklen_t option_len);
```

# Paramètres
- **`socket`** : 
  - Type : `int`
  - Description : Le descripteur de fichier de la socket à configurer.

- **`level`** : 
  - Type : `int`
  - Description : Indique le niveau auquel l'option s'applique. Chaque niveau a ses options propres. Les niveaux courants incluent :
    - `SOL_SOCKET` : Options génériques de la socket.
    - `IPPROTO_IP` : Options spécifiques au protocole IP.
    - `IPPROTO_TCP` : Options spécifiques au protocole TCP.
    - `IPPROTO_IPV6` : Options spécifiques au protocole IPv6.

- **`option_name`** : 
  - Type : `int`
  - Description : Le nom de l'option à configurer. Par exemple, `SO_REUSEADDR` pour permettre la réutilisation de l'adresse.
  - voir [[SO_REUSEADDR - Réutiliser une adresse locale]]

- **`option_value`** : 
  - Type : `const void *`
  - Description : Un pointeur vers la valeur de l'option. La valeur dépend de l'option spécifique. Pour `SO_REUSEADDR`, c'est un pointeur vers un entier (par exemple, `int active = 1`).

- **`option_len`** : 
  - Type : `socklen_t`
  - Description : La taille de la valeur de l'option en octets. Pour un entier, c'est généralement `sizeof(int)`.

# Retour
- Retourne `0` en cas de succès.
- Retourne `-1` en cas d'échec, et `errno` est défini pour indiquer l'erreur.

# Exemple d'utilisation
Voici un exemple d'utilisation de `setsockopt` pour configurer une socket afin de réutiliser l'adresse locale :

```cpp
void configureSocketToReuseAddress(int socket) {
    int active = 1;

    if (setsockopt(socket, SOL_SOCKET, SO_REUSEADDR, &active, sizeof(int)) < 0) {
        throw std::runtime_error("Error setting socket options: " + std::string(std::strerror(errno)));
    }
}
```

# Explication de l'exemple
- **`socket`** : Le descripteur de fichier de la socket à configurer.
- **`SOL_SOCKET`** : Indique que l'option s'applique au niveau de la socket elle-même.
- **`SO_REUSEADDR`** : L'option spécifique permettant de réutiliser l'adresse.
- **`&active`** : Un pointeur vers la valeur de l'option (ici, `1` pour activer).
- **`sizeof(int)`** : La taille de la valeur de l'option.

Si `setsockopt` retourne une valeur inférieure à `0`, cela signifie que la configuration de l'option a échoué, et une exception est levée avec un message d'erreur détaillé.

# Erreurs possibles
- `EBADF` : Le descripteur de fichier n'est pas valide.
- `ENOTSOCK` : Le descripteur de fichier ne correspond pas à une socket.
- `ENOPROTOOPT` : L'option spécifiée n'est pas supportée au niveau indiqué.
- `EFAULT` : `option_value` pointe en dehors de l'espace d'adressage accessible.
