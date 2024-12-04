
# Intro
- Flag: `CPPFLAGS = -Wall -Wextra -Werror -pedantic -std=c++98 -g`
- Memory leaks `leaks --atExit -- ./webserv`

# Attachments
[subject.pdf](https://github.com/rphlr/42-Subjects/)
[tester](https://github.com/rphlr/42-Subjects/)
[ubuntu_cgi_tester](https://github.com/rphlr/42-Subjects/)
[cgi_tester](https://github.com/rphlr/42-Subjects/)
[ubuntu_tester](https://github.com/rphlr/42-Subjects/)

# Mandatory Part

## Check the code and ask questions

### - Launch the installation of siege with homebrew.
```
brew install siege
```

### - Ask explanations about the basics of an HTTP server.

*An HTTP server listens for requests on a network address and serves responses, typically over the HTTP/HTTPS protocols. It handles incoming requests, processes them, and sends back the appropriate resources or data, such as HTML files or images.*


### - Ask what function the group used for I/O Multiplexing.
 
*The group used the `poll()` function for I/O Multiplexing. It allows monitoring multiple file descriptors to see if any of them are ready for I/O operations, which is essential for handling multiple client connections simultaneously in a web server.*

*Alternative: `epoll()` only for Linux, `select()` is more older and handle fewer file descriptors.*

### - Ask for an explanation of how does select() (or equivalent) work.

*`select()` works by monitoring sets of file descriptors to see if they are ready for reading, writing, or have error conditions pending. It blocks until one of the descriptors is ready or a timeout occurs, allowing efficient management of multiple connections by determining which can perform non-blocking I/O operations.*

### - Ask if they use only one select() (or equivalent) and how they've managed the server to accept and the client to read/write.

Only one poll() is used in the code. It is in this [function on Service_2_launch.cpp](https://github.com/th1zan/webserv/blob/366080140757a2ca3e06d277a3c866e1621b5397/src/Service_2_launch.cpp#L35): 
```cpp
/**
 * The function _initPollingVector() uses poll() to survey file descriptors
 * without blocking the main process and throws an error if the poll operation
 * fails.
 */
void Service::_initPollingVector() {
  // poll() is used to survey file descriptors (=sockets) without blocking the
  // main process. It sends a signal when a socket is ready to read, listen or
  // get an error
  if (poll(this->_pollingFdVector.data(), this->_pollingFdVector.size(),
           POLL_TIME_OUT) < 0 &&
      g_shutdown == false)
    throw std::runtime_error(ERR_POLL_FAIL + std::string(std::strerror(errno)));
}

The implemented logic is here: 


```

**---Add Link to diagram Overview - Setup - Launch - Polling Manager---**

### - The select() (or equivalent) should be in the main loop and should check file descriptors for read and write AT THE SAME TIME. If not, the grade is 0 and the evaluation process ends now.

- **---Add Link to the page "Service_2_Launch.cpp---"**
- **---Add Link to diagram Overview - Setup - Launch - Polling Manager---**

*The implementation uses `poll()` for I/O Multiplexing within the `Service::launch` main loop. It initializes and monitors a vector of socket file descriptors to check readiness for both reading (POLLIN) and writing (POLLOUT) simultaneously. The `_pollingManager` function iterates over each socket, handles errors, and performs actions based on the socket's mode: accepting connections for server sockets, reading data for client sockets ready for reading, and sending data for sockets ready to write. This ensures efficient handling of multiple connections in compliance with the evaluation criteria.*

*Link to the main loop on  [function pollingManager on Service_2_launch.cpp](https://github.com/th1zan/webserv/blob/366080140757a2ca3e06d277a3c866e1621b5397/src/Service_2_launch.cpp#L22):* 

```cpp
/**
 * The `launch` function continuously initializes and polls a list of sockets
 * until a shutdown signal is received.
 */
void Service::launch() {
  while (g_shutdown == false) {
    // init the list (table) of polling sockets
    this->_initPollingVector();

    // loop on each socket of the list to check if there is a signal (something
    // to read, send, error). Note: each Service (aka Server bloc) has a socket
    this->_pollingManager();
  }
}

/**
 * The function _initPollingVector() uses poll() to survey file descriptors
 * without blocking the main process and throws an error if the poll operation
 * fails.
 */
void Service::_initPollingVector() {
  // poll() is used to survey file descriptors (=sockets) without blocking the
  // main process. It sends a signal when a socket is ready to read, listen or
  // get an error
  if (poll(this->_pollingFdVector.data(), this->_pollingFdVector.size(),
           POLL_TIME_OUT) < 0 &&
      g_shutdown == false)
    throw std::runtime_error(ERR_POLL_FAIL + std::string(std::strerror(errno)));
}

/**
 * The function `_pollingManager` iterates through a vector of socket file
 * descriptors, resets temporary service information, retrieves launch
 * information, handles errors, and performs actions based on the socket mode
 * (POLLIN or POLLOUT).
 */
void Service::_pollingManager() {
  // Loop on each socket in the polling vector containign the socket's fd
  for (size_t i = 0; i < this->_pollingFdVector.size(); i++) {
    this->_resetTmpServiceInfo();
    this->_getLaunchInfo(i);

    // Handle errors first
    if (this->_hasBadRequest())
      continue;

    // Check if there's data to read (POLLIN) or data to send (POLLOUT)
    if (this->_tmpServiceInfo.mode & POLLIN) {
      if (this->_isServerSocket()) // If SERVER's socket, accept connection
      {
        this->_acceptConnection();
      } else // If CLIENT's socket, read data
      {
        this->_readDataFromClient();
      }
    } else if (this->_tmpServiceInfo.mode &
               POLLOUT) // Ready to send data (POLLOUT)
    {
      this->_sendDataToClient();
    }
  }
}
```


### - There should be only one read or one write per client per select() (or equivalent). Ask the group to show you the code from the select() (or equivalent) to the read and write of a client.

*The `revc()` function (aka `read`) is only in `readDataFromClient()` called from the `_pollingManager()` see above.* 
*The polling manager inspect all the sockets to check if there is a "notification". Then find the object related to the socket (`_tmpServiceInfo`) , it can be a Server or a Client. Then it read or write. So there is one call to read or write per Client.*

*Link to the main loop on  [function pollingManager on Service_2_launch.cpp](https://github.com/th1zan/webserv/blob/366080140757a2ca3e06d277a3c866e1621b5397/src/Service_2_launch.cpp#L147):* 


```cpp
/**
 * The function `_readDataFromClient` reads data from a client socket into the
 * buffer and appends it to a vector, with an option to close the connection if
 * no data is received.
 */
void Service::_readDataFromClient() {
  char buffer[BUFFER_SIZE] = {0};

  // the buffer is filled with the content passing to the listeningSocketFd then
  // the content is "read" with recv()
  int bytes =
      recv(this->_tmpServiceInfo.listeningSocketFd, buffer, BUFFER_SIZE, 0);

  if (bytes > 0) {
    this->_clientVector.at(this->_tmpServiceInfo.clientID)
        .appendRequest(buffer, bytes);
  } else
    this->_closeConnection(EMPTY_MSG);
}
```


```cpp
/**
 * @brief Close connection and delete socket's file descriptor
 */
void Service::_closeConnection(std::string const &msg) {
  close(this->_tmpServiceInfo.listeningSocketFd);
  this->_pollingFdVector.erase(this->_pollingFdVector.begin() +
                               this->_tmpServiceInfo.pollID);
  this->_clientVector.erase(this->_clientVector.begin() +
                            this->_tmpServiceInfo.clientID);
  if (!msg.empty())
    printInfo(msg, RED);
}
```

### - Search for all read/recv/write/send on a socket and check that, if an error is returned, the client is removed.
### - Search for all read/recv/write/send and check if the returned value is correctly checked (checking only -1 or 0 values is not enough, both should be checked).
### - If errno is checked after read/recv/write/send, the grade is 0 and the evaluation process ends now.

*For the 3 last question:
- see the `readData()` (with `recv()`) and on : [Service_2_launch.cpp](https://github.com/th1zan/webserv/blob/366080140757a2ca3e06d277a3c866e1621b5397/src/Service_2_launch.cpp#L156)

```cpp
/**
 * @brief Reads data from a client socket into the buffer.
 */
void Service::_readDataFromClient()
{
	char	buffer[BUFFER_SIZE] = {0};
	//the buffer is filled with the content passing to the listeningSocketFd then the content is "read" with recv()
	int		bytes = recv(this->_tmpServiceInfo.listeningSocketFd, buffer, BUFFER_SIZE, 0);
	if (bytes > 0){
		this->_clientVector.at(this->_tmpServiceInfo.clientID).appendRequest(buffer, bytes);
	}
	else
		this->_closeConnection(EMPTY_MSG);
}
```

- see the `sendResponse()` , `sendRedirectResponse()`, `sendCGIResponse()` functions (with `send()`) and the `closeConnection()` function) on : [Client_Response.cpp](https://github.com/th1zan/webserv/blob/dev/src/Client_Response.cpp)

```cpp
void Client::sendResponse(int statusCode, const std::string &statusMessage, const std::string &body)
{
    std::ostringstream response;
    response << "HTTP/1.1 " << statusCode << " " << statusMessage << "\r\n";
    response << "Content-Length: " << body.size() << "\r\n\r\n" << body;
    //send(_socket, response.str().c_str(), response.str().size(), 0);

    ssize_t bytesSent = send(_socket, response.str().c_str(), response.str().size(), 0);
    if (bytesSent < 0) {
        throw std::runtime_error("Send failed in sendRedirectResponse");
    }
}
```
### - Writing or reading ANY file descriptor without going through the select() (or equivalent) is strictly FORBIDDEN.

*Not possible because of the loop (poll() <-> pollManager()).* 
### - The project must compile without any re-link issue. If not, use the 'Invalid compilation' flag.
### - If any point is unclear or is not correct, the evaluation stops.

## Configuration

In the configuration file, check whether you can do the following and  
test the result:

### - Search for the HTTP response status codes list on the internet. During this evaluation, if any status codes is wrong, don't give any related points.
https://developer.mozilla.org/en-US/docs/Web/HTTP/Status


> [!NOTE] local DNS to set
>Don't forget to modify the `etc/hosts` file
>`$ 127.0.0.1 example.com black, green`

> [!NOTE]
> 1. The service first checks the port in the HTTP request. 
> 2. It then matches this port to the corresponding server block with the same port. 
> 3. Next, the service checks the server name and compares it to the server blocks to find the correct match. 
> 4. If a match is found, it uses that server block. 
> 5. If no match is found, it defaults to using the first server block associated with the correct port.
### - Setup multiple servers with different ports.

- *use configuration file: `multi_hosts_ports.conf`*
- *curl request:*

```
curl --resolve white:8080:127.0.0.1 white:8080;         
```

```
curl --resolve example.com:8081:127.0.0.1 example.com:8081
```

### - Setup multiple servers with different hostnames (use something like: curl --resolve example.com:80:127.0.0.1 http://example.com/.

- *use configuration file: `same_hosts_ports.conf`*
- *curl request:*


```
curl --resolve black:8080:127.0.0.1 black:8080;   
```

```
curl --resolve green:8080:127.0.0.1 green:8080;   
```


### - Setup default error page (try to change the error 404).

	-  *use configuration file: `default.conf`*
```
curl --resolve green:8080:127.0.0.1 green:8080/balbal;   
```


### - Limit the client body (use: curl -X POST -H "Content-Type: plain/text" --data "BODY IS HERE write something shorter or longer than body limit").
	- *TODO*
### - Setup routes in a server to different directories.
	- *TODO*
### - Setup a default file to search for if you ask for a directory.
	- *TODO*
### - Setup a list of methods accepted for a certain route (e.g., try to delete something with and without permission).
	- *TODO*



## Basic checks
*TODO*

Using telnet, curl, prepared files, demonstrate that the following  
features work properly:

### - GET, POST and DELETE requests should work.
### - UNKNOWN requests should not result in a crash.
### - For every test you should receive the appropriate status code.
### - Upload some file to the server and get it back.


## Check CGI
*TODO*
Pay attention to the following:

### - The server is working fine using a CGI.
### - The CGI should be run in the correct directory for relative path file access.
### - With the help of the students you should check that everything is working properly. You have to test the CGI with the "GET" and "POST" methods.
### - You need to test with files containing errors to see if the error handling works properly. You can use a script containing an infinite loop or an error; you are free to do whatever tests you want within the limits of acceptability that remain at your discretion. The group being evaluated should help you with this.

The server should never crash and an error should be visible in case of a problem.


## Check with a browser
*TODO* *(not really necessary)*
### - Use the reference browser of the team. Open the network part of it, and try to connect to the server using it.
### - Look at the request header and response header.
### - It should be compatible to serve a fully static website.
### - Try a wrong URL on the server.
### - Try to list a directory.
### - Try a redirected URL.
### - Try anything you want to.

## Port issues

### - In the configuration file setup *multiple ports* and use different websites. Use the browser to ensure that the configuration works as expected and shows the right website.
	- *use configuration file: `multi_hosts_ports.conf*
	- *use a browser to go on different sites*

### - In the configuration, try to setup the same port multiple times. It should not work.
	- *use configuration file: `same_host_multi_ports.conf*

### - Launch multiple servers at the same time with different configurations but with common ports. Does it work? If it does, ask why the server should work if one of the configurations isn't functional. Keep going.

- *The `bind()` function binds a socket to an IP address and port (e.g., 127.0.0.1:80). It is not possible to have two sockets with the same IP and port pair because the `bind()` call will fail for the second server attempting to use the same combination.*
    
- *However, it is possible to have multiple server names (virtual hosts) on the same port with the same IP address. This is commonly done using the HTTP Host header to differentiate between the virtual hosts.*
    
- *It is not possible to run multiple servers on the exact same IP and port combination if they are separate processes, as each process would need to bind to the port, and only one can succeed.*
    
- *On localhost, where we are typically limited to one IP address (127.0.0.1), it becomes challenging to simulate multiple servers on the same port unless using virtual hosting within a single server process. This requires configuring the server to recognize different server names (or hostnames) and route requests accordingly.*


## Siege & stress test


> [!IMPORTANT] 
> Use only `./webserv`  without configuration file (actually`default.conf`) and on `localhost:8080/about.html`to test with Siege (if not, the availability decrease and it's not an empty page)


### - Use Siege to run some stress tests.

```bash
# Run Siege with 50 concurrent users for 1 minute
siege -c50 -t1M http://localhost:8080/
```

### - Availability should be above 99.5% for a simple GET on an empty page with a siege -b on that page.

```bash
# Run Siege in benchmark mode to test availability
siege -b -c50 -t1M http://localhost:8080/
# Check Siege's output for availability percentage, ensuring it's above 99.5%
```

### - Verify there is no memory leak (Monitor the process memory usage. It should not go up indefinitely).

```bash
# Use top or htop to monitor memory usage dynamically
top -p $(pgrep your_server_binary)

# Or use Valgrind for a more detailed analysis (Linux)
valgrind --leak-check=full ./your_server_binary

# On macOS, alternatively use leaks
leaks --atExit -- ./webserv
```

### - Check if there is no hanging connection.

1. *Identify the Process ID (PID) of Your Server:*
   - *Use the following command to get the PID:*
     ```bash
     pgrep webserv
     ```
   - *Replace `webserv` with the actual name of your server process.*

2. *List All TCP Connections:*
   - *Use `lsof` to see all TCP connections:*
     ```bash
     lsof -iTCP -nP
     ```

3. *Filter Connections for Your Server:*
   - *Use the PID obtained in step 1 to filter connections specific to your server:*
     ```bash
     lsof -iTCP -nP | grep <PID>
     ```
   - *Replace `<PID>` with the actual PID number.*

4. *Analyze the Output:*
   - *Look for an unusually high number of connections associated with your server. While `lsof` does not show TCP states, a higher-than-expected number of connections could indicate hanging connections.*

### - You should be able to use siege indefinitely without having to restart the server (take a look at siege -b).

```bash
# Run Siege in benchmark mode for an extended period to test server stability
siege -b -c50 -t10M http://localhost:8080/
# Observe if the server remains stable without restarts
```



