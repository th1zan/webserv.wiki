
```c
struct pollfd {
    int fd;         // Descripteur de fichier (socket dans notre cas)
    short events;   // Événements à surveiller (lecture, écriture, etc.)
    short revents;  // Événements qui se sont effectivement produits
};
```

### Description des Variables :
- **`fd`** : Le descripteur de fichier (généralement un socket en réseau).
- **`events`** : Spécifie les événements à surveiller, comme :
  - `POLLIN` : Prêt à lire des données.
  - `POLLOUT` : Prêt à écrire des données.
  - `POLLERR` : Une erreur s'est produite.
- `revents`  Rempli par la fonction `poll()` après détection des événements, ce champ indique les événements réels qui se sont produits.