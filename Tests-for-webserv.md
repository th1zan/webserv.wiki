# Webserv Test Commands

## 1. Basic GET Requests

### Test 1: Retrieve the root page

#### Description
This test ensures that the root page (`index.html`) is accessible via a GET request.

#### Command
```bash
curl -v -X GET http://localhost:8080/
```

#### Expected Output
* Status Code: 200 OK
* Body: Content of index.html.

### Test 2: Retrieve a file from the `upload` directory

#### Description
This test ensures that a file (`sample.txt`) can be retrieved from the `upload` directory via a GET request.

#### Command
```bash
curl -v -X GET http://localhost:8080/upload/sample.txt
```

#### Expected Output
* Status Code: 200 OK
* Body: Content of `sample.txt`.

### Test 3: Retrieve a file that does not exist

#### Description
This test ensures that the server returns the correct error code and response when trying to retrieve a non-existent file.

#### Command
```bash
curl -v -X GET http://localhost:8080/upload/nonexistent.txt
```

#### Expected Output
* Status Code: 404 Not Found
* Body: `<h1>404 Not Found</h1>` or equivalent error page.

---

### Test 4: Retrieve a directory listing - (if "autoindex on;" in .conf file)

#### Description
This test ensures that the server correctly provides a directory listing (or denies access) when a directory is accessed.

#### Command
```bash
curl -v -X GET http://localhost:8080/upload/
```

#### Expected Output
* If directory listing is **enabled**:
  - **Status Code:** 200 OK
  - **Body:** HTML list of files in the `upload` directory.

* If directory listing is **disabled**:
  - **Status Code:** 403 Forbidden
  - **Body:** `<h1>403 Forbidden</h1>` or equivalent error page.

---

### Test 5: Retrieve with invalid URL characters

#### Description
This test ensures that the server correctly handles invalid characters in the URL.

#### Command
```bash
curl -v -X GET "http://localhost:8080/upload/invalid|file.txt"
```

#### Expected Output
* Status Code: 400 Bad Request
* Body: `<h1>400 Bad Request</h1>` or equivalent error page.

---

### Test 6: Retrieve with query parameters

#### Description
This test ensures that the server can handle `GET` requests with query parameters.

#### Command
```bash
curl -v -X GET "http://localhost:8080/upload/sample.txt?key=value"
```

#### Expected Output
* Status Code: 200 OK
* Body: Content of `sample.txt` (ignoring the query parameters unless processed by the server).