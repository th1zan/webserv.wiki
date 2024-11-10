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

| **Server Block Keywords** | **Description**                             | **Example**                     | **Mandatory** | **Parser Verification**                                                                                         |
| ------------------------- | ------------------------------------------- | ------------------------------- | ------------- | ----------------------------------------------------------------------------------------------------------------|
| `server`                  | Server block.                               | `server { ... }`                | Yes           | Ensure the `server` block is properly opened with `{` and closed with `}`.                                      |
| `listen`                  | Port number to listen on.                   | `8080`                          | Yes           | Ensure the string is a valid **integer** (between 0 and 65535 for a port).                                      |
| `host`                    | Host name.                                  | `localhost`                     | Yes           | Ensure it is a valid **host name** (alphanumeric characters and `.`). Can also be a valid IP address.           |
| `root`                    | Root directory for the server.              | `/path/to/root/on/your/machine` | Yes           | Ensure the **path exists** and is accessible.                                                                  |
| `index`                   | Default index file.                         | `index.html`                    | Yes           | Ensure the specified file exists in the directory specified by `root`.                                          |
| `client_max_body_size`    | Maximum size of the client request body.    | `1M`                            | Yes           | Ensure the string is a valid **size** (a number followed by a unit like `K`, `M`, `G`).                        |
| `server_name`             | Server name.                                | `my_server`                     | Optional      | Ensure the server name is a valid string without special characters (except dashes and dots).                   |
| `error_page`              | Error page to return for 404 Not Found.     | `404.html`                      | Optional      | Ensure the file exists and is accessible.                                                                      |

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