`serviceInfo` est un `struct` qui regroupe les informations liées à un service réseau (ex: serveur web, serveur mail, serveur de fichiers, base de donnée)

```cpp
struct serviceInfo {
    struct addrinfo parameters;   // 1. addrinfo parameters : voir [[struct addrinfo]]
    struct addrinfo *address;     // 2. addrinfo *address : Un pointeur vers une structure addrinfo
    std::string host;             // 3. std::string host : Le nom d'hôte, une adresse IP ou un nom de domaine
    std::string port;             // 4. std::string port : Le port sur lequel le service est censé écouter ou se connecter
    int socket;                   // 5. int socket : Le descripteur de fichier du socket utilisé pour la communication réseau
    int clientID;                 // 6. int clientID : Identifiant unique pour un client connecté à ce service
    int serverID;                 // 7. int serverID : Un identifiant unique pour le serveur
    int connectionSocket;         // 8. int connectionSocket : Un descripteur de fichier pour une connexion spécifique
    int pollID;                   // 9. int pollID : Identifiant pour la gestion des événements de réseau
    short mode;                   // 10. short mode : Flag
    bool launch;                  // 11. bool launch : Flag
};
```
### Compréhension de la Structure `serviceInfo`

La structure `serviceInfo` sert à stocker des informations temporaires sur le socket actuellement traité lors de chaque itération dans votre fonction `_pollingManager`. Voici comment cela fonctionne :

1. **Initialisation et Utilisation**:
   - À chaque itération dans `_pollingManager`, vous réinitialisez la structure temporaire avec `_resetTmpServiceInfo()` et la remplissez avec des données pertinentes via `_getLaunchInfo(i)`.
   - `_getLaunchInfo(i)` récupère les informations du socket situé à l'index `i` dans `this->_pollingFdVector` et met à jour `this->_tmpServiceInfo` avec ces données.

2. **Distinction Serveur/Client**:
   - **Socket Serveur** : Au début, vos sockets sont uniquement des sockets d'écoute (serveur). Lorsqu'un événement _POLLIN_ est détecté sur un socket de serveur, vous acceptez une connexion entrante et créez un nouveau socket client. Ce socket client est ensuite ajouté à `this->_pollingFdVector`.
   - **Socket Client** : Une fois qu'un client est connecté, le socket associé à ce client sera également surveillé. Lorsqu'un événement _POLLIN_ ou _POLLOUT_ est détecté sur un socket client, vous traitez les données en conséquence.

3. **Contenu de `serviceInfo`**:
   - **`listeningSocketFd`** : Utilisé principalement pour les sockets serveurs (d'écoute) pour accepter de nouvelles connexions.
   - **`clientID`** et **`connectionSocketFd`** : Plus pertinents pour les sockets clients, ceux-ci permettent de gérer la connexion spécifique d'un client.
   - **`mode`** : Contient les événements signalés (_POLLIN_, _POLLOUT_, etc.).

### Gestion des Sockets dans `_pollingManager`

1. **Initialisation**:
   - Pour chaque socket dans `this->_pollingFdVector`, vous initialisez `serviceInfo` avec les informations actuelles du socket.

2. **Traitement des Événements**:
   - **_POLLIN_** : Si c'est un socket serveur, acceptez la connexion et ajoutez le nouveau socket client. Si c'est un socket client, lisez les données.
   - **_POLLOUT_** : Si un socket client est prêt à envoyer des données, utilisez `_hasDataToSend()` pour gérer l'envoi.

### Transition Serveur-Client dans `serviceInfo`

- Lorsque vous acceptez une connexion client sur un socket serveur, vous créez un nouveau `serviceInfo` pour le socket client. Ce `serviceInfo` sera différent car il contiendra des informations spécifiques au client (comme `clientID` et `connectionSocketFd`).
  
- À chaque itération dans `_pollingManager`, `serviceInfo` est temporairement rempli avec les données appropriées du socket en cours de traitement, qu'il s'agisse d'un socket serveur ou client.

En résumé, `serviceInfo` agit comme un conteneur temporaire pour les informations pertinentes de chaque socket lors du parcours de `this->_pollingFdVector`. Vous commencez avec des sockets serveurs, mais au fur et à mesure que les clients se connectent, de nouveaux `serviceInfo` spécifiques aux clients sont créés pour gérer leurs connexions.