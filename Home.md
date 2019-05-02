_Disclaimer: This project was completed for a Computer Networks course._

### Build a multi-threaded web proxy that supports a subset of functionalities.

**Client -> Web Proxy -> Web Server (Request)**

**Client <- Web Proxy <- Web Server (Response)**

The proxy server receives request from the client, forwards it to the web server and receives a response. It then sends this response back to the Client. The proxy server also performs caching along with being a forwarding agent. Due to caching the proxy server stores the fetched content in the local disk and provides the client this local copy in response to a request. The server however periodically checks for the newer version with the web server and if detects the change then retrieves the latest copy. 

This proxy server has been built accordingly for: 
* HTTP GET
* If-Modified-Since
* HTTP response codes 304, 400 & 501