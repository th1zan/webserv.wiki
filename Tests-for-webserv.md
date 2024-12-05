# Webserv Test Commands

## 1. GET Requests

**Test 1: Retrieve the root page**


This test ensures that the root page (`index.html`) is accessible via a GET request.


```bash
curl -v -X GET http://localhost:8080/
```
Test in browser: 

[http://localhost:8080/](http://localhost:8080/)

Expected Output
* Status Code: 200 OK
* Body: Content of index.html.

---


**Test 2: Retrieve a file from the `upload` directory**


This test ensures that a file (`sample.txt`) can be retrieved from the `upload` directory via a GET request.


```bash
curl -v -X GET http://localhost:8080/upload/sample.txt
```
Test in browser: 

[http://localhost:8080/upload/sample.txt](http://localhost:8080/upload/sample.txt)

Expected Output
* Status Code: 200 OK
* Body: Content of `sample.txt`.

---


**Test 3: Retrieve a file that does not exist**

This test ensures that the server returns the correct error code and response when trying to retrieve a non-existent file.


```bash
curl -v -X GET http://localhost:8080/upload/nonexistent.txt
```
Test in browser: 
[http://localhost:8080/upload/nonexistent.txt](http://localhost:8080/upload/nonexistent.txt)

Expected Output
* Status Code: 404 Not Found
* Body: `<h1>404 Not Found</h1>` or equivalent error page.

---


**Test 4: Retrieve a directory listing - (if "autoindex on;" in .conf file)**


This test ensures that the server correctly provides a directory listing (or denies access) when a directory is accessed.

Autoindex on:
```bash
curl -v -X GET http://localhost:8080/upload/
```
Autoindex off:
```bash
curl -v -X GET http://localhost:8080/uploadlibrary/
```
Test in browser: 

[http://localhost:8080/upload/](http://localhost:8080/upload/)

[http://localhost:8080/uploadlibrary/](http://localhost:8080/uploadlibrary/)

Expected Output
* If directory listing is **enabled**:
  - **Status Code:** 200 OK
  - **Body:** HTML list of files in the `upload` directory.

* If directory listing is **disabled**:
  - **Status Code:** 403 Forbidden
  - **Body:** `<h1>403 Forbidden</h1>` or equivalent error page.

---

**Test 5: Retrieve with invalid URL characters**


This test ensures that the server correctly handles invalid characters in the URL.

**Test in the Browser:**

Enter the URL with invalid characters (e.g., http://localhost:8080/upload/invalid^file.txt).

* Browsers automatically encode invalid characters like ^ into %5E.

**Test Using curl:**

```bash
curl -v -X GET "http://localhost:8080/upload/invalid|file.txt"
```

Expected Output
* Status Code: 400 Bad Request
* Body: `<h1>400 Bad Request</h1>` or equivalent error page.
* In browser 404 Not Found is not a correct output, it should be 400 Bad Request
---

**Test 6: Retrieve with query parameters**


This test ensures that the server can handle `GET` requests with query parameters.


```bash
curl -v -X GET "http://localhost:8080/upload/sample.txt?key=value"
```
Test in browser:

[http://localhost:8080/upload/sample.txt?key=value](http://localhost:8080/upload/sample.txt?key=value)]

Expected Output
* Status Code: 200 OK
* Body: Content of `sample.txt` (ignoring the query parameters unless processed by the server).

---

**Test 7: Redirect Handling in GET Requests**

This test ensures that the server correctly handles redirects when a **GET** request is made to a resource that triggers a redirection.

Steps to Test
```bash
curl -v -X GET http://localhost:8080/redirect 
```

Test in browser: 
[http://localhost:8080/redirect](http://localhost:8080/redirect)

Expected Output
**Status Code:** `301 Moved Permanently` or `302 Found` (depending on your configuration).

We have an issue to address here, will write in issues...

---

## 2. POST Requests

**Test : Valid POST with No Payload**


This test ensures the server handles a POST request with an empty body.

```bash
curl -v -X POST http://localhost:8080/upload/testfile.txt -d ""
```

Expected Output:
* Status Code: 200 OK
* Content-Length: 0
* File uploaded successfully

---
**Test : Valid POST with Small Payload**


This test ensures the server can handle a POST request with a small payload.

```bash
curl -v -X POST http://localhost:8080/upload/testfile.txt -d "test=data"
```

Expected Output:
* Status Code: 200 OK
* Body: File uploaded successfully

---
**Test : Valid POST with File Upload**


This test ensures that the server correctly uploads a file via POST.
.txt
```bash
curl -v -X POST http://localhost:8080/upload/testfile.txt \
-H "Content-Type: text/plain" \
--data-binary "This is a simple plain text content."
```
.pdf (Disabled the Expect: 100-continue Header)
```bash
curl -v -X POST http://localhost:8080/upload/sample.pdf \
-H "Content-Type: application/pdf" \
-H "Expect:" \
--data-binary @webSites/main/uploadlibrary/sample.pdf
```


Expected Output:
* Status Code: 200 OK
* Body: File uploaded successfully


---
**Test: Single File Multipart Upload**


This test ensures that the server can handle a multipart form-data upload for a single file.

```bash
curl -v -X POST http://localhost:8080/upload/single_file.txt \
-H "Content-Type: multipart/form-data; boundary=----WebKitFormBoundary" \
--data-binary $'------WebKitFormBoundary\r\nContent-Disposition: form-data; name="file"; filename="single_file.txt"\r\nContent-Type: text/plain\r\n\r\nSingle file content.\r\n------WebKitFormBoundary--'
```

Expected Output

Request Headers:

* Content-Type: multipart/form-data; boundary=----WebKitFormBoundary
* Content-Length: 175


Expected Output:
* Status Code: 200 OK
* Body: Multipart file uploaded successfully
* File single_file.txt in upload/ with content:"Single file content."

---

**Test: Multiple File Multipart Upload**


This test ensures that the server can handle a multipart form-data upload for multiple files.

```bash
curl -v -X POST http://localhost:8080/upload/multiple_files \
-H "Content-Type: multipart/form-data; boundary=----WebKitFormBoundary" \
--data-binary $'------WebKitFormBoundary\r\nContent-Disposition: form-data; name="file1"; filename="file1.txt"\r\nContent-Type: text/plain\r\n\r\nContent of file 1.\r\n------WebKitFormBoundary\r\nContent-Disposition: form-data; name="file2"; filename="file2.json"\r\nContent-Type: application/json\r\n\r\n{"key": "value"}\r\n------WebKitFormBoundary--'
```

Expected Output

Request Headers:

* Content-Type: multipart/form-data; boundary=----WebKitFormBoundary
* Content-Length: 315


Expected Output:
* Status Code: 200 OK
* Body: Multipart file uploaded successfully
* File Uploads:

	1.	File: file1.txt in the /upload/ directory.
	•	Content: "Content of file 1."
	•	Content-Type: text/plain

	2.	File: file2.json in the /upload/ directory.
	•	Content: {"key": "value"}
	•	Content-Type: application/json

---
**Test: Multipart Upload with Invalid Boundary**


This test ensures that the server correctly returns a 400 Bad Request when the multipart form-data boundary in the request does not match the expected boundary.

```bash
curl -v -X POST http://localhost:8080/upload/invalid_boundary_test \
-H "Content-Type: multipart/form-data; boundary=INVALIDBOUNDARY" \
--data-binary $'------INVALIDBOUNDARY\r\nContent-Disposition: form-data; name="file"; filename="test.txt"\r\nContent-Type: text/plain\r\n\r\nInvalid boundary content.\r\n------INVALIDBOUNDARY--'
```

Expected Output

Request Headers:

* Content-Type: multipart/form-data; boundary=INVALIDBOUNDARY
* Content-Length: 175


Expected Output:
* Status Code: 400 Bad Request
* Body: 400 Bad Request

---
---
**Test : Invalid POST with Missing Content-Length**


This test ensures the server returns the correct error when Content-Length is missing in a POST request.
```bash
curl -v -X POST http://localhost:8080/upload/testfile.txt -H "Content-Length: "
```

Expected Output:
* Status Code: 411 Length Required
* Body: 


---

## 3. DELETE Requests

**Test 1: Valid DELETE Request for Existing File**


This test ensures that the server successfully deletes a file that exists in the upload directory.
1.	Setup:
Create a test file in the upload directory.
```bash
mkdir webSites/main/upload/
touch webSites/main/upload/testfile.txt
```
2.	Test Command:
```bash
curl -v -X DELETE http://localhost:8080/upload/testfile.txt
```

3.	Expected Output:
* Status Code: 200 OK
* Body: File Deleted

---

**Test 2: Invalid DELETE Request for Nonexistent File**


This test ensures that the server correctly handles a DELETE request for a file that does not exist.

1.	Test Command:
```bash
curl -v -X DELETE http://localhost:8080/upload/nonexistentfile.txt
```

2.	Expected Output:
* Status Code: 404 Not Found
* Body: 404 Not Found error page

---

**Test 3: Invalid DELETE Request to Root Directory**


This test ensures that the server denies DELETE requests for restricted paths such as the root directory.

1.	Test Command:
```bash
curl -v -X DELETE http://localhost:8080/
```

2.	Expected Output:
* Status Code: 403 Forbidden
* Body: 403 Forbidden page

---

**Test 4: Invalid DELETE Request for Directory where DELETE method is not allowed**


This test ensures that the server correctly denies DELETE request for a file in a directory for which DELETE method is not allowed. 

1.	Test Command:
```bash
curl -v -X DELETE http://localhost:8080/uploadlibrary/sample.txt
```

2.	Expected Output:
* Status Code: 405 Method Not Allowed.
* Body: 405 Method Not Allowed. Allowed methods: GET

---
## 4. INVALID Requests

**Test 1: Test: Invalid HTTP Method**


This test ensures that the server correctly handles unsupported HTTP methods by returning an appropriate error response.

1.	Test Command:
```bash
curl -v -X INVALID http://localhost:8080/
```

2.	Expected Output:
* Status Code: 501 Not Implemented
* Body:  501 Not Implemented error page.

---

**Test 2: Invalid HTTP Version**


This test ensures that the server correctly returns a 505 HTTP Version Not Supported response when a request is made using an unsupported HTTP version (e.g., HTTP/1.0).

1.	Test Command:
```bash
curl -v --http1.0 http://localhost:8080/
```

2.	Expected Output:
* Status Code: 505 HTTP Version Not Supported
* Body:  Oops! Something went wrong.

---
## 5. Test CGI

**Tests for CGI Script Functionality**


1 This test ensures the server can handle a CGI script via GET with query parameters.


Test: Age Calculator with GET

```bash
curl -v "http://localhost:8080/cgi/age_calculator.py?year_of_birth=1990"
```

Test: BMI Calculator with GET
```bash
curl -v "http://localhost:8080/cgi/bmi.py?weight=51&height=167"
```

2 This test ensures the server can handle a CGI script via POST with form data.

Test: Age Calculator with POST
```bash
curl -v -X POST -H "Content-Type: application/x-www-form-urlencoded" \
--data "year_of_birth=1990" \
http://localhost:8080/cgi/age_calculator.py
```

Test: BMI Calculator with POST
```bash
curl -v -X POST -H "Content-Type: application/x-www-form-urlencoded" \
--data "weight=51&height=167" \
http://localhost:8080/cgi/bmi.py
```

Expected Output:
* Status Code: 200 OK
* Body:  The calculated age based on the year of birth.
* Body:  The calculated BMI based on the weight and height.

---

# Many Connections Test with a Python script 
**1.	Ensure Dependencies Are Installed:**
* The script uses Python and the requests library. Install requests if you don’t already have it:

```bash
pip install requests
```
**2.	Start Your Web Server:**
* Make sure your webserv is running and listening on a specific port (e.g., localhost:8080).

**3.	Navigate to the Folder Containing the Script:**
* If the script is in tests/, navigate to the folder:

```bash
cd tests
```
**4.	Basic Usage:**
* The script requires two arguments: the server URL and the number of clients to simulate.
* For example, to simulate 200 clients connecting to http://localhost:8080, run:

```bash
python3 manyConnections.py http://localhost:8080 200
```
**Expected Output:**
* The script will create multiple threads, each making a GET request to the server.
* For each request, it will output the response status code and the time taken.
* Example:

```bash
Thread 0: Response code: 200, Time taken: 0.0234 seconds
Thread 1: Response code: 200, Time taken: 0.0198 seconds
...
Total time taken: 0.2345 seconds
```