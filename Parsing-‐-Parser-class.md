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
see [[List of directives and verifications]]

# Description of the Parser class

1. **Start of parsing**: 
   - Call to the `_checkLocationParam()` function, which triggers two sub-functions:

2. **_checkLocationParam()**
   - Calls `_checkLocDirName()`
   - Calls `_checkLocDirValue()`

3. **_checkLocDirName()**
   - Iterates over each `Location` in `_tempLocationMapVector`.
   - Checks that each `Location` does not contain forbidden parameters (`LISTEN`, `HOST`, `ROOT_LOC`, etc.).
   - If a forbidden parameter is found, throws an exception.

4. **_checkLocDirValue()**
   - For each `Location` in `_tempLocationMapVector`:
     - For each key/value pair:
       - Depending on the key, calls the corresponding verification function:
         - `LOCATION` → `_checkLocation()`
         - `ALLOW_M` → `_checkAllowM()`
         - `TRY` → `_checkTry()`
         - `RETURN` → `_checkReturn()`
         - `AUTOID` → `_checkAutoID()`
         - `ROOT_LOC` → `_checkRootLoc()`
         - `UPLOAD` → `_checkUpload()`
         - `CGI_P` → `_checkCgiP()`
         - `CGI_E` → `_checkCgiE()`

5. **Specific verification functions**
   - `_checkLocation(dirValue)`: Verifies the format of `location` and removes trailing spaces or braces.
   - `_checkAllowM(dirValue)`: Removes the trailing `;` and checks if the methods are allowed.
   - `_checkTry(dirValue)`: Checks if the file `dirValue` exists in the `root` path.
   - `_checkReturn(dirValue)`: Removes the trailing `;` and verifies if the path is correct.
   - `_checkAutoID(dirValue)`: Removes the trailing `;` and ensures the value is either "on" or "off".
   - `_checkRootLoc(dirValue)`: Removes the trailing `;` and verifies that `dirValue` is a valid directory.
   - `_checkUpload(dirValue)`: Removes the trailing `;` and checks that `dirValue` is a directory with write permissions.
   - `_checkCgiP(dirValue)`: Verifies that `dirValue` is a directory and contains at least one executable file.
   - `_checkCgiE(dirValue)`: Removes the trailing `;` and checks that the extension is in the list of supported extensions.

6. **End of parsing**

# Logigramme

```mermaid
graph LR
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

