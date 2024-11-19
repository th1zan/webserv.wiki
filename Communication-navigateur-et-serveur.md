## Configuration du Serveur

1. **Initialisation avec le Fichier de Configuration :**
   - Le serveur s'initialise avec un fichier de configuration définissant les directives (liste non exhaustive):
     - `server_name` pour identifier le serveur virtuel.
     - `listen` pour spécifier le port d'écoute du socket et l'hôte du serveur virtuel  (ex: `lisen 127.0.0.1:8080`, ou plus souvent simplement `listen 8080`).
     - `location` pour gérer des requêtes liées à des emplacement spécifiques sur le serveur.

2. **Exemple de Configuration :**
   ```plaintext
   server {
       server_name monsite.com monblog.ch;
       listen localhost:8080;
       root path/to/htmlandotherfile/;
       index index.html;
       location /help {
           ...
       }
       location /upload {
           ...
       }
   }
   ```

3. **Création du Serveur Virtuel :**
   - Chaque bloc `server` dans du fichier de configuration crée un serveur virtuel, représenté dans le cadre du projet *webserv* par une instance de la classe `Server`.
   - Cette instance génère une structure `serviceInfo` qui contient la plupart des informations de connexions de ce serveur virtuel. Elle **associe le socket d'écoute à un port spécifique** via la fonction `listen()`.
   - Dans le cadre du projet *webserv*, la struct `serviceInfo` sera reprise pour stocker les informations de chaque Client du serveur.
   - La structure `serviceInfo` utilise `addrinfo` pour associer le socket du serveur virtuel à son adresse IP, son port et son nom d'hôte.

```
struct serviceInfo
{
	addrinfo	parameters;
	addrinfo	*address;
	std::string	host;
	std::string	port;
	int			listeningSocketFd; //to listen - for server
	int			clientID; 
	int			serverID;
	int			connectionSocketFd; //to connect - for client
	int			pollID;
	short		mode;
	bool		launch;
};
```

4. **Utilisation de `addrinfo`:**
 - La struct `addrinfo` est définie dans `<sys/socket.h>` . Elle stocke des informations sur les adresses réseau pour la configuration et la gestion des connexions de sockets. 
- La structure `addrinfo` contient des informations sur comment établir une connexion réseau, mais **elle ne stocke pas le descripteur de fichier lui-même ni le port séparément**
- Le serveur virtuel utilise la fonction `getaddrinfo()` pour configurer le socket d'écoute. `getaddrinfo()` convertit le nom d'hôte et le port spécifiés dans la directive `listen` en une adresse IP et remplit la structure `addrinfo` pour configurer un socket.
   
   ```plaintext
   struct addrinfo {
       int ai_flags;        // options
       int ai_family;       // famille d'adresse (IPv4, IPv6)
       int ai_socktype;     // type de socket (SOCK_STREAM, etc.)
       int ai_protocol;     // protocole (IPPROTO_TCP, etc.)
       size_t ai_addrlen;   // taille de l'adresse
       struct sockaddr *ai_addr; // adresse du socket
       char *ai_canonname;  // nom canonique
       struct addrinfo *ai_next; // pointeur vers la structure suivante
   };
   ```

## Résolution de l'URL en IP par le navigateur du Client

1. **Entrée de l'URL :** 
   - Dans le navigateur, on saisit l'adresse du site, par exemple, `www.monsite.com`.
   - On peut aussi entrer directement une adresse IP.

2. **Résolution DNS :** 
   - Le navigateur interroge un DNS pour traduire l'URL en une IP, permettant de localiser le serveur.
   - Un serveur DNS local est consulté en premier. Le DNS local est configuré par le fichier `/etc/hosts`. Ainsi pour rediriger un nom de domaine vers une IP locale, comme `localhost` ou `monsitelocal.com`, on modifie le fichier `/etc/hosts`.
   - Ce fichier `hosts`redirige en interne un nom de domaine vers une adresse IP, **mais pas vers un port spécifique** .

3. **Connexion au Serveur :** 
 - Une fois l'adresse IP obtenue, le navigateur établit une connexion TCP avec le serveur à cette adresse IP et sur le port approprié (**par défaut,** 80 pour HTTP et 443 pour HTTPS).
 - Mais on peut spécifier un port dans l'URL, par exemple, `monsite.com:8080`.

4. **Envoi de la Requête HTTP :**
   - Après que la connexion est établie, le navigateur envoie une requête HTTP à travers cette connexion.
   - La requête HTTP inclut plusieurs en-têtes, dont l'en-tête `Host`, qui contient le nom de domaine original que l'utilisateur a saisi. Cet en-tête est crucial pour les serveurs qui hébergent plusieurs sites (serveurs virtuels), car il leur permet de savoir quel site servir.


```mermaid
flowchart TD
    A[Entrée de l'URL] -->|Saisie de l'adresse| B[Résolution DNS]
    A -->|Adresse IP directe| D[Connexion au Serveur]
    
    B -->|Interrogation DNS| C[Serveur DNS local]
    C -->|Résolution de l'URL en IP| D
    
    D -->|Connexion TCP établie| E[Envoi de la Requête HTTP]
    
    E -->|Requête avec en-têtes| F[Serveur Web]
    F -->|Utilisation de l'en-tête Host| G[Serveur Virtuel]
    
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style D fill:#bbf,stroke:#333,stroke-width:2px
    style E fill:#f96,stroke:#333,stroke-width:2px
```

## Traitement de la Requête HTTP par le Serveur

1. **Identification du Serveur Virtuel, utilisation de `server_name` :** 
    - Le serveur reçoit une requête HTTP sur le port spécifié par le client.
	- Un socket d'écoute a été configuré et est lié à ce port pour accepter les connexions entrantes.
	- Lorsqu'une requête HTTP est reçue, le serveur lit l'en-tête `Host` pour déterminer le `hostname` demandé par le client.
	- Comme le serveur physique peut héberger plusieurs serveurs virtuels, il compare ce `hostname` avec les `server_name` des serveurs virtuels configurés.
	- Si le `hostname` correspond à un `server_name`, la requête est traitée par le serveur virtuel correspondant. Le Client est redirigé vers le bon serveur virtuel. Note: dans le cadre du projet *webserv* , les informations de connexion de l'instance Client sont modifiées avec les références du bon serveur.
    - Si aucune correspondance n'est trouvée, le serveur applique un comportement par défaut, tel que servir une erreur 404 ou une page d'accueil par défaut.

2. **Application des Directives `location` :**
   - Le chemin de la requête, ici `/index.html`, est examiné.
   - Les règles définies dans `location` sont appliquées si la requête correspond.

6. **Détermination du Répertoire :**
   - Le serveur utilise `root` pour déterminer le répertoire de base des fichiers.
   - Le chemin de la requête est concaténé avec `root` pour localiser le fichier.
   - Si le chemin est un répertoire, `index` détermine le fichier par défaut.

7. **Envoi de la Réponse HTTP :**
   - Le serveur lit le fichier et le renvoie sous forme de réponse HTTP.
   - La réponse contient le code de statut, les en-têtes, et le corps de la réponse.

8. **Interprétation par le Navigateur :**
   - Le navigateur reçoit la réponse et affiche le contenu.
   - Pour des ressources comme des images ou fichiers CSS, d'autres requêtes sont effectuées.

9. **Chargement Complet :**
   - Le processus continue jusqu'à ce que toutes les ressources nécessaires soient chargées.
   - Chaque directive du serveur joue un rôle crucial dans le traitement et la réponse aux requêtes HTTP.




### Synthèse du Processus

- **Adresse dans le Navigateur :** Vous saisissez une URL qui inclut un nom de domaine.
- **Résolution DNS :** Le DNS traduit le nom de domaine en une adresse IP (éventuellement en utilisant un fichier `/etc/hosts` local pour la résolution).
- **Connexion via Socket :** La connexion au serveur s'établit via une paire de l'adresse IP et du port.
- **Requête HTTP :** La requête est envoyée au serveur, qui utilise les en-têtes, notamment `Host`, pour déterminer quel contenu servir.