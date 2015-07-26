Welcome to the python_server wiki!

A minor status update on direction:

After the initial implementation of the server with the help of Python's BaseHTTPServer, the website has begun to grow, and with more pages comes more demands: namely, template code.

No reasonable website that has aspirations to scale up and be maintainable can get away without code re-use. [Server side includes](https://en.wikipedia.org/wiki/Server_Side_Includes) can be used to alleviate this problem. This feature is implemented in several main-line servers, and is causing us to consider switching to one. [Lighttpd](http://www.lighttpd.net/) looks like a good option.