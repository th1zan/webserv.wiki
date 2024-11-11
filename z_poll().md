```table-of-contents
```

# Introduction à `poll()`

`poll()` est une fonction clé en C/C++ utilisée pour surveiller plusieurs descripteurs de fichiers simultanément. Elle est très utile dans le contexte des serveurs web ou des programmes réseau, car elle permet de gérer plusieurs connexions clientes sans bloquer le processus principal. En surveillant les sockets et en déclenchant des événements lorsqu'ils sont prêts à lire, écrire, ou s'ils rencontrent des erreurs, `poll()` assure une gestion efficace des I/O.

# Fonctionnement de `poll()` dans un Serveur Web

Dans un serveur web, `poll()` est utilisé pour gérer à la fois le **socket d'écoute du serveur** (celui qui accepte les nouvelles connexions) et les **sockets clients** (ceux utilisés pour communiquer avec les clients connectés).

1. **Socket d'écoute** : Le serveur crée un socket d'écoute et le lie à une adresse IP et à un port. Ce socket est ajouté à la liste des descripteurs de fichiers surveillés par `poll()`.

2. **Socket client** : Lorsque `poll()` détecte une tentative de connexion client sur le socket d'écoute, le serveur accepte la connexion via `accept()`. Cela génère un nouveau socket client, qui est lui aussi ajouté à la liste des descripteurs surveillés.

3. **Surveillance des événements** : Chaque fois que `poll()` est appelé, il vérifie si les sockets (serveur et clients) sont prêts à effectuer une opération (lecture, écriture ou fermeture). Le serveur peut alors :
   - Lire les requêtes clients.
   - Envoyer des réponses.
   - Fermer les connexions en cas d'erreur ou de fin de communication.
# Multiplexage d'I/O et Avantages

L'utilisation de `poll()` permet d'implémenter le **multiplexage d'I/O**, qui consiste à gérer plusieurs flux d'entrée/sortie (comme des sockets) simultanément sans que le serveur ne soit bloqué sur un seul flux.
#### Avantages :
- **Gestion efficace des ressources** : Le serveur peut gérer de nombreuses connexions sans avoir besoin d'un thread ou d'un processus par client.
- **Éviter le blocage** : Avec `poll()`, le serveur ne bloque pas en attente d'une connexion ou d'une lecture sur un seul socket. Il peut surveiller plusieurs sockets et traiter ceux qui sont prêts.
- **Flexibilité** : Le serveur peut surveiller à la fois les connexions entrantes, les requêtes clientes, et les erreurs, tout en ajustant dynamiquement le nombre de clients gérés.

# Principe de Fonctionnement

`poll()` prend en entrée un tableau de structures `pollfd` qui représente chaque descripteur de fichier à surveiller. Chaque descripteur peut être un fichier, un socket, ou un autre flux I/O.

## Prototype de poll()

```c
int poll(struct pollfd *fds, nfds_t nfds, int timeout);
```

## Variables d'Entrée

- `struct pollfd *fds` : Un pointeur vers un tableau de structures `pollfd`. Chaque structure représente un descripteur de fichier à surveiller.
- `nfds_t nfds` : Le nombre total de descripteurs de fichiers dans le tableau `fds`.
- `int timeout` : 
  - Le temps d'attente maximum en millisecondes.
  - `0` : Retourne immédiatement après l'examen des descripteurs de fichiers.
  - `-1` : Attend indéfiniment jusqu'à ce qu'un événement se produise.

## Valeur de Retour

- `int` : Le nombre de descripteurs de fichiers pour lesquels des événements ont été détectés.
- `0` : Si le délai spécifié par `timeout` a expiré sans qu'aucun événement ne soit détecté.
- `-1` : En cas d'erreur, et `errno` est défini pour indiquer l'erreur.

## Structure `pollfd`
![[z_struct pollfd]]

## Exemple simplifié d'utilisation de `poll()`

### Étapes Clés

1. **Initialisation du serveur** : Un socket d'écoute est créé et ajouté à la liste des descripteurs surveillés par `poll()`.
2. **Boucle d'écoute principale** : La fonction `poll()` est appelée dans une boucle infinie pour détecter les événements.
3. **Gestion des événements** :
   - Si une connexion entrante est détectée (événement `POLLIN` sur le socket serveur), elle est acceptée et un nouveau socket client est créé.
   - Si des données sont prêtes à être lues sur un socket client, elles sont lues et traitées.
   - Si un socket est fermé ou en erreur, il est retiré de la liste.

```c
#include <poll.h>
#include <unistd.h>  // pour close()

#define MAX_CLIENTS 100

int server_fd;       // Socket d'écoute du serveur
struct pollfd fds[MAX_CLIENTS];  // Tableau pour stocker les sockets

// Initialisation du serveur
server_fd = socket(AF_INET, SOCK_STREAM, 0);  // Création du socket serveur
// bind(), listen() pour configurer l'adresse et commencer à écouter

// Initialisation du tableau pollfd
fds[0].fd = server_fd;
fds[0].events = POLLIN;  // Surveiller les connexions entrantes

for (int i = 1; i < MAX_CLIENTS; i++) {
    fds[i].fd = -1;  // Initialiser à -1 pour indiquer des emplacements vides
}

while (1) {
    int poll_count = poll(fds, MAX_CLIENTS, -1);  // Attendre des événements

    // Vérifier si une connexion client est en attente
    if (fds[0].revents & POLLIN) {
        int new_client = accept(server_fd, NULL, NULL);
        // Ajouter le nouveau client à la liste
        for (int i = 1; i < MAX_CLIENTS; i++) {
            if (fds[i].fd == -1) {
                fds[i].fd = new_client;
                fds[i].events = POLLIN;  // Surveiller les données entrantes
                break;
            }
        }
    }

    // Gérer les sockets clients
    for (int i = 1; i < MAX_CLIENTS; i++) {
        if (fds[i].fd != -1 && fds[i].revents & POLLIN) {
            char buffer[1024];
            int bytes_read = read(fds[i].fd, buffer, sizeof(buffer));
            if (bytes_read <= 0) {
                // Erreur ou déconnexion, fermer le socket
                close(fds[i].fd);
                fds[i].fd = -1;
            } else {
                // Traiter les données lues (ex : répondre à la requête)
            }
        }
    }
}
```


# Ressources:
- https://github.com/waltergcc/42-webserv?tab=readme-ov-file#13-how-the-poll-is-working