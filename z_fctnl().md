La fonction `fcntl()` est utilisée en C pour manipuler les descripteurs de fichier. Elle est définie dans l'en-tête `<fcntl.h>`. 
# `fcntl` - Manipule les descripteurs de fichier

## Synopsis

```c
#include <fcntl.h>

int fcntl(int fd, int cmd, ... /* int arg */ );
```

## Description

La fonction `fcntl()` effectue diverses opérations sur un descripteur de fichier. L'opération à effectuer est spécifiée par `cmd`. Les opérations possibles sont déterminées par la valeur de `cmd` et peuvent nécessiter un argument supplémentaire `arg`.

### Paramètres

- `fd` : Le descripteur de fichier sur lequel effectuer l'opération.

- `cmd` : La commande spécifiant l'opération à effectuer. Voici quelques commandes courantes :

  - `F_DUPFD` : Duplique le descripteur de fichier `fd`. Le nouvel descripteur est renvoyé et sera le plus petit entier supérieur ou égal à `arg`. Le nouvel descripteur partage l'offset de fichier avec l'original.

  - `F_GETFD` : Obtient le drapeau du descripteur de fichier. Ces drapeaux sont généralement `FD_CLOEXEC`.

  - `F_SETFD` : Définit le drapeau du descripteur de fichier avec la valeur `arg`.

  - `F_GETFL` : Obtient les drapeaux du fichier associés au descripteur `fd`. Ces drapeaux incluent les modes d'accès et les drapeaux d'option tels que `O_NONBLOCK`.

  - `F_SETFL` : Définit les drapeaux du fichier avec la valeur `arg`.

  - `F_GETLK`, `F_SETLK`, `F_SETLKW` : Manipule les verrous de fichier. Utilise une structure `flock` pour décrire le verrou.

### Valeur de retour

- En cas de succès, la valeur renvoyée dépend de `cmd`. Par exemple, `F_DUPFD` renvoie le nouveau descripteur de fichier.
- En cas d'échec, -1 est renvoyé, et `errno` est défini pour indiquer l'erreur.

### Erreurs

La fonction `fcntl()` peut échouer pour diverses raisons, y compris, mais sans s'y limiter :

- `EBADF` : `fd` n'est pas un descripteur de fichier valide.
- `EINTR` : L'appel a été interrompu par un signal.
- `EINVAL` : `cmd` ou `arg` n'est pas valide.

## Exemples

Voici un exemple d'utilisation de `fcntl()` pour définir un descripteur de fichier en mode non-bloquant :

```c
#include <fcntl.h>
#include <unistd.h>
#include <stdio.h>

int set_nonblocking(int fd) {
    int flags = fcntl(fd, F_GETFL, 0);
    if (flags == -1) {
        perror("fcntl");
        return -1;
    }
    return fcntl(fd, F_SETFL, flags | O_NONBLOCK);
}
```

## Voir aussi

- `open(2)`
- `close(2)`
- `dup(2)`
- `ioctl(2)`