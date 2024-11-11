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

**Start of Parsing:**
- The `_checkConfigs()` function is called to initiate the validation of server and location parameters. It internally calls two key functions:

1. **_checkConfigs()**
   - Calls `_checkServerParam()`
   - Calls `_checkLocationParam()`

## CheckServerParam

2. **_checkServerParam()**
   - Calls `_checkDirectiveName()`
   - Calls `_checkDirectiveValue()`

3. **_checkDirectiveName()**
   - Verifies that all mandatory server parameters (`LISTEN`, `HOST`, `ROOT_LOC`, etc.) are present in `_tempServerConfigMap`.
   - Checks for forbidden parameters (such as `ALLOW_M`, `AUTOID`, `CGI_E`) and throws an exception if any are found.

4. **_checkDirectiveValue()**
   - Validates each parameter's value in `_tempServerConfigMap`:
     - `ROOT_LOC`: Calls `_checkRoot()`: Ensures the root directory exists and is accessible.
     - `LISTEN`: Calls `_checkListen()` : Validates the port number is within the valid range (0-65535).
     - `HOST`: Calls `_checkHost()` : Confirms the host is either a valid hostname or IP address.
     - `INDEX`: Calls `_checkIndex()` : Ensures the specified index file exists in the root directory.
     - `MAX_SIZE`: Calls `_checkMaxSize()` : Validates that the size is positive and within the maximum allowable size.
     - `SERVER_N`: Calls `_checkServerN()` : Checks that the server name consists of valid characters.
     - `ERROR_P`: Calls `_checkErrorP()`: Confirms the existence of the specified error page file.

## CheckLocation

5. **_checkLocationParam()**
   - Calls `_checkLocDirName()`
   - Calls `_checkLocDirValue()`

6. **_checkLocDirName()**
   - Iterates over each `Location` in `_tempLocationMapVector`.
   - Checks that each `Location` does not contain forbidden parameters (`LISTEN`, `HOST`, `ROOT_LOC`, etc.).
   - If a forbidden parameter is found, throws an exception.

7. **_checkLocDirValue()**
   - For each `Location` in `_tempLocationMapVector`:
     - For each key/value pair:
       - Depending on the key, calls the corresponding verification function:
         - `LOCATION` → `_checkLocation()`: Verifies the format of `location` and removes trailing spaces or braces.
         - `ALLOW_M` → `_checkAllowM()`: Removes the trailing `;` and checks if the methods are allowed.
         - `TRY` → `_checkTry()`: Checks if the file `dirValue` exists in the `root` path.
         - `RETURN` → `_checkReturn()`: Removes the trailing `;` and verifies if the path is correct.
         - `AUTOID` → `_checkAutoID()`: Removes the trailing `;` and ensures the value is either "on" or "off".
         - `ROOT_LOC` → `_checkRootLoc()`: Removes the trailing `;` and verifies that `dirValue` is a valid directory.
         - `UPLOAD` → `_checkUpload()`: Removes the trailing `;` and checks that `dirValue` is a directory with write permissions.
         - `CGI_P` → `_checkCgiP()`: Verifies that `dirValue` is a directory and contains at least one executable file.
         - `CGI_E` → `_checkCgiE()`: Removes the trailing `;` and checks that the extension is in the list of supported extensions.

8. **End of parsing**


