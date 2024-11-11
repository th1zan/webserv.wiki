`std::signal` permet de définir un gestionnaire de signal pour un processus. Un signal est un mécanisme utilisé pour notifier un processus qu'un événement particulier s'est produit.

```cpp
#include <csignal>

void (*signal(int sig, void (*handler)(int)))(int);
```

## Paramètres
- `sig` : Le signal à capturer. Il s'agit d'un entier qui identifie le signal. Par exemple, `SIGINT` représente l'interruption du programme (comme lorsque l'utilisateur appuie sur Ctrl+C), et `SIGTERM` représente une demande de terminaison.
- `handler` : Pointeur vers la fonction gestionnaire de signal. Cette fonction sera appelée lorsque le signal spécifié est reçu. La fonction gestionnaire doit prendre un entier en paramètre, qui sera le signal reçu.

## `SIG_IGN`
`SIG_IGN` est une constante qui représente une action spéciale pour ignorer un signal. Lorsque vous passez `SIG_IGN` comme gestionnaire de signal à la fonction `std::signal`, cela indique que le signal spécifié doit être ignoré par le programme.

## `SIGPIPE`
`SIGPIPE` est une constante représentant un type de signal. Ce signal est envoyé à un processus lorsqu'il essaie d'écrire sur un pipe (ou un socket) pour lequel il n'y a plus de lecteur. Par exemple, si un processus écrit sur un pipe et que l'autre extrémité du pipe est fermée, le processus reçoit un signal `SIGPIPE`.

## Valeur de retour
La fonction `std::signal` renvoie un pointeur vers la précédente fonction gestionnaire de signal pour le signal spécifié, ou `SIG_ERR` en cas d'erreur.

# Utilisation

```cpp
#include <iostream>
#include <csignal>
#include <unistd.h> // Pour sleep()

// Gestionnaire de signal
void signalHandler(int signum) {
    std::cout << "Signal (" << signum << ") reçu.\n";
    // On peut effectuer des opérations de nettoyage ici
    exit(signum);
}

int main() {
    // Ignorer le signal SIGPIPE
    std::signal(SIGPIPE, SIG_IGN);

    // Attacher le gestionnaire de signal au signal SIGINT
    std::signal(SIGINT, signalHandler);

    std::cout << "Appuyez sur Ctrl+C pour générer un signal SIGINT.\n";

    while(1) {
        std::cout << "En attente de signal...\n";
        sleep(1); // Dors pendant 1 seconde
    }

    return 0;
}
```


1. **Ignorer `SIGPIPE`** :
   ```cpp
   std::signal(SIGPIPE, SIG_IGN);
   ```
   Cette ligne indique au programme d'ignorer le signal `SIGPIPE`. Cela peut être utile dans des applications réseau où l'écriture sur un socket fermé ne doit pas interrompre le programme.

2. **Gestionnaire pour `SIGINT`** :
   ```cpp
   std::signal(SIGINT, signalHandler);
   ```
   Cette ligne définit un gestionnaire de signal pour `SIGINT`. Lorsque l'utilisateur appuie sur Ctrl+C, le signal `SIGINT` est envoyé au programme, et la fonction `signalHandler` est appelée.