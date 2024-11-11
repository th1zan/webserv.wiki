# Description
La fonction `getTime()` obtient l'heure actuelle et la retourne sous forme de chaîne de caractères formatée en "HH:MM:SS".

# Code

```cpp
#include <iostream>
#include <string>
#include <ctime>

std::string getTime()
{
    time_t now = time(0);
    struct tm tstruct;
    char buf[9];

    tstruct = *localtime(&now);
    strftime(buf, sizeof(buf), "%H:%M:%S", &tstruct);
    return buf;
}
```

# Explications


3. **Obtention de l'heure actuelle** :
    ```cpp
    time_t now = time(0);
    ```
    - `time_t now` : Déclare une variable `now` de type `time_t` pour stocker l'heure actuelle.
    - `time(0)` : Appelle la fonction `time` pour obtenir l'heure actuelle en secondes depuis l'époque (epoch) et la stocke dans `now`.

4. **Déclaration de la structure `tm` et du buffer** :
    ```cpp
    struct tm tstruct;
    char buf[9];
    ```
    - `struct tm tstruct` : Déclare une variable `tstruct` de type `struct tm` pour stocker les informations de temps décomposées.
    - `char buf[9]` : Déclare un buffer de 9 caractères pour stocker la chaîne formatée. La taille 9 est choisie pour stocker "HH:MM:SS" plus le caractère nul `'\0'`.

5. **Conversion de l'heure en temps local** :
    ```cpp
    tstruct = *localtime(&now);
    ```
    - `localtime(&now)` : Convertit l'heure `now` en temps local et retourne un pointeur vers une structure `tm`.
    - `*localtime(&now)` : Déréférence le pointeur pour obtenir la structure `tm` et l'assigne à `tstruct`.

6. **Formatage de l'heure** :
    ```cpp
    strftime(buf, sizeof(buf), "%H:%M:%S", &tstruct);
    ```
    - `strftime(buf, sizeof(buf), "%H:%M:%S", &tstruct)` : Formate l'heure en utilisant la structure `tm` et stocke le résultat dans `buf`.
        - `buf` : Le buffer où la chaîne formatée sera stockée.
        - `sizeof(buf)` : La taille du buffer.
        - `"%H:%M:%S"` : Le format de la chaîne (heure:minute:seconde).
        - `&tstruct` : Un pointeur vers la structure `tm` contenant l'heure locale.

7. **Retourner la chaîne formatée** :
    ```cpp
    return buf;
    ```
    - Convertit le buffer `buf` en une chaîne de caractères C++ (`std::string`) et la retourne.

# structure `tm` 
 `tm` est définie dans la bibliothèque standard C++ (dans `<ctime>`).

#### Variables de la structure `tm` :
- `int tm_sec` : secondes (0-60)
- `int tm_min` : minutes (0-59)
- `int tm_hour` : heures (0-23)
- `int tm_mday` : jour du mois (1-31)
- `int tm_mon` : mois (0-11, janvier = 0)
- `int tm_year` : années depuis 1900
- `int tm_wday` : jour de la semaine (0-6, dimanche = 0)
- `int tm_yday` : jour de l'année (0-365)
- `int tm_isdst` : indicateur d'heure d'été (positive si applicable, 0 sinon, négative si indéterminée)

# fonction `time()`
- **Prototype** : `time_t time(time_t *t);`
- **Utilisation** : Renvoie l'heure actuelle en secondes depuis l'époque (epoch). Si `t` n'est pas null, l'heure est également stockée dans `*t`.

# fonction `strftime()`
- **Prototype** : `size_t strftime(char *str, size_t maxsize, const char *format, const struct tm *timeptr);`
- **Utilisation** : Formate les informations de temps pointées par `timeptr` selon le format spécifié et stocke le résultat dans `str`.
# Fonction `localtime()`

- **Prototype** : `struct tm* localtime(const time_t* timer);`
- **Utilisation** : Convertit l'heure spécifiée par `timer` en temps local et retourne un pointeur vers une structure `tm` contenant les informations décomposées de l'heure locale.