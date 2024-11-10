# Overview

The configuration file is made up of `server` blocks.  
Each block can contain `location` blocks.  
Each line is a configuration parameter called a *directive* that can have one or more values.  
The parser retrieves the directives name and value(s) from the location and server blocks, then verifies them.  
Some directives are mandatory and will produce an error if they are missing.

```plaintext
server {
    directive1 value1;
    directive2 value2;

    location /path {
        directiveloc1 value1;
        directiveloc2 value2;
    }

    location .extension {
        directiveloc1 value1;
        directiveloc2 value2;
    }
}
server {
    ...
}
server {
    ...
}
```

# List of directives

## Server Block

| **Server Block Keywords** | **Description**                          | **Example**      | **Mandatory** | **Parser Verification**                                                                               |
| ------------------------- | ---------------------------------------- | ---------------- | ------------- | ----------------------------------------------------------------------------------------------------- |
| `server`                  | Server block.                            | `server { ... }` | Yes           | Ensure the `server` block is properly opened with `{` and closed with `}`.                            |
| `listen`                  | Port number to listen on.                | `8080`           | Yes           | Ensure the string is a valid **integer** (between 0 and 65535 for a port).                            |
| `host`                    | Host name.                               | `localhost`      | Yes           | Ensure it is a valid **host name** (alphanumeric characters and `.`). Can also be a valid IP address. |
| `root`                    | Root directory for the server.           | `/path/to/root`  | Yes           | Ensure the **path exists** and is accessible.                                                         |
| `index`                   | Default index file.                      | `index.html`     | Yes           | Ensure the specified file exists in the directory specified by `root`.                                |
| `client_max_body_size`    | Maximum size of the client request body. | `1M`             | Yes           | Ensure the string is a valid **size** (a number followed by a unit like `K`, `M`, `G`).               |
| `server_name`             | Server name.                             | `my_server`      | Optional      | Ensure the server name is a valid string without special characters (except dashes and dots).         |
| `error_page`              | Error page to return for 404 Not Found.  | `404.html`       | Optional      | Ensure the file exists and is accessible.                                                             |

## Location Block

| **Location Block Keywords** | **Description**                            | **Example**                     | **Mandatory** | **Parser Verification**                                                                                         |
| --------------------------- | ------------------------------------------ | ------------------------------- | ------------- | --------------------------------------------------------------------------------------------------------------- |
| `location`                  | URL path to match.                         | `/upload { ... }`               | Yes           | Ensure the path starts with `/` and the block is properly closed.                                               |
| `allow_methods`             | Allowed HTTP methods.                      | `GET POST DELETE`               | Optional      | Ensure the specified methods are **valid** (among `GET`, `POST`, `DELETE`, etc.).                               |
| `try_file`                  | File to try when a directory is requested. | `file.html`                     | Optional      | Ensure the file exists in the directory specified by `root`.                                                    |
| `return`                    | URL to redirect to.                        | `/index.html`                   | Optional      | Ensure the specified URL is valid (can be a relative or absolute URL).                                          |
| `autoindex`                 | Enable directory listing.                  | `on`                            | Optional      | Ensure the value is `on` or `off`.                                                                              |
| `root`                      | Root directory for the location.           | `/path/to/root/on/your/machine` | Optional      | Ensure the path is valid and accessible.                                                                        |
| `upload_to`                 | Directory to upload files to.              | `/path/to/upload/to`            | Optional      | Ensure the path exists and is writable.                                                                         |
| `cgi_path`                  | Path to the CGI scripts.                   | `/path/to/cgi/scripts`          | Optional      | Ensure the path contains CGI executables.                                                                       |
| `cgi_extension`             | File extension for CGI scripts.            | `.py`                           | Optional      | Ensure the extension starts with a dot (`.`) and is among the supported extensions.                             |

# Description of the Parser class

1. **Début du parsing** : 
   - Appel de la fonction `_checkLocationParam()`, qui déclenche deux sous-fonctions :
   
2. **_checkLocationParam()**
   - Appel de `_checkLocDirName()`
   - Appel de `_checkLocDirValue()`

3. **_checkLocDirName()**
   - Parcourt chaque `Location` dans `_tempLocationMapVector`.
   - Vérifie que chaque `Location` ne contient pas de paramètres interdits (`LISTEN`, `HOST`, `ROOT_LOC`, etc.).
   - Si un paramètre interdit est trouvé, lance une exception.

4. **_checkLocDirValue()**
   - Pour chaque `Location` dans `_tempLocationMapVector` :
     - Pour chaque paire clé/valeur :
       - Selon la clé, appelle la fonction de vérification correspondante :
         - `LOCATION` → `_checkLocation()`
         - `ALLOW_M` → `_checkAllowM()`
         - `TRY` → `_checkTry()`
         - `RETURN` → `_checkReturn()`
         - `AUTOID` → `_checkAutoID()`
         - `ROOT_LOC` → `_checkRootLoc()`
         - `UPLOAD` → `_checkUpload()`
         - `CGI_P` → `_checkCgiP()`
         - `CGI_E` → `_checkCgiE()`

5. **Fonctions de vérification spécifiques**
   - `_checkLocation(dirValue)` : Vérifie le format de `location` et supprime les espaces ou accolades en fin.
   - `_checkAllowM(dirValue)` : Supprime le `;` final et vérifie si les méthodes sont autorisées.
   - `_checkTry(dirValue)` : Vérifie si le fichier `dirValue` existe dans le chemin de `root`.
   - `_checkReturn(dirValue)` : Supprime le `;` final et vérifie si le chemin est correct.
   - `_checkAutoID(dirValue)` : Supprime le `;` final et vérifie que la valeur est soit "on" soit "off".
   - `_checkRootLoc(dirValue)` : Supprime le `;` final et vérifie que `dirValue` est un dossier valide.
   - `_checkUpload(dirValue)` : Supprime le `;` final et vérifie que `dirValue` est un dossier avec des permissions d’écriture.
   - `_checkCgiP(dirValue)` : Vérifie que `dirValue` est un dossier et contient au moins un fichier exécutable.
   - `_checkCgiE(dirValue)` : Supprime le `;` final et vérifie que l’extension est dans la liste des extensions supportées.

6. **Fin du parsing**


# Logigramme

```mermaid
graph TD
    A[Début] --> B[checkLocationParam]
    B --> C[checkLocDirName]
    B --> D[checkLocDirValue]

    C --> E[Parcourir tempLocationMapVector]
    E --> F[Verifier les paramètres interdits]
    F --> G[Si param interdit, lancer exception]
    G --> H[Fin]

    D --> I[Parcourir chaque Location]
    I --> J[Parcourir chaque paire clé/valeur]
    J --> K[Si clé = LOCATION, appeler checkLocation]
    J --> L[Si clé = ALLOW_M, appeler checkAllowM]
    J --> M[Si clé = TRY, appeler checkTry]
    J --> N[Si clé = RETURN, appeler checkReturn]
    J --> O[Si clé = AUTOID, appeler checkAutoID]
    J --> P[Si clé = ROOT_LOC, appeler checkRootLoc]
    J --> Q[Si clé = UPLOAD, appeler checkUpload]
    J --> R[Si clé = CGI_P, appeler checkCgiP]
    J --> S[Si clé = CGI_E, appeler checkCgiE]

    K --> T[checkLocation]
    L --> U[checkAllowM]
    M --> V[checkTry]
    N --> W[checkReturn]
    O --> X[checkAutoID]
    P --> Y[checkRootLoc]
    Q --> Z[checkUpload]
    R --> AA[checkCgiP]
    S --> AB[checkCgiE]

    T --> AC[Verifier format et supprimer espaces/accolades]
    U --> AD[Supprimer ; et vérifier méthodes autorisées]
    V --> AE[Verifier existence du fichier dans root]
    W --> AF[Supprimer ; et vérifier chemin correct]
    X --> AG[Supprimer ; et vérifier ON ou OFF]
    Y --> AH[Supprimer ; et vérifier dossier valide]
    Z --> AI[Supprimer ; et vérifier permissions d'écriture]
    AA --> AJ[Verifier dossier et fichiers exécutables]
    AB --> AK[Supprimer ; et vérifier extension valide]

    AC --> AL[Fin]
    AD --> AL
    AE --> AL
    AF --> AL
    AG --> AL
    AH --> AL
    AI --> AL
    AJ --> AL
    AK --> AL

    AL --> H[Fin]

```

