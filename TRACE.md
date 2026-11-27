# URL Trace

## nslookup output
Name:    www.dorsu.edu.ph
Addresses:  2606:4700:3036::ac43:acbf
          2606:4700:3036::6815:1e68
          104.21.30.104
          172.67.172.191

The journey of a URL

1. The URL
My example is https://www.dorsu.edu.ph/. The protocol is https, the domain name is www.dorsu.edu.ph, and the path is / (the homepage).

2. DNS lookup
Computers find each other using IP addresses, not names. My browser asks a DNS server for the IP of www.dorsu.edu.ph, and the server answers with the addresses from nslookup, such as 104.21.30.104 (IPv4) and 2606:4700:3036::6815:1e68 (IPv6). It is like looking up a name in a phonebook to get the phone number.

3. Connection
The browser uses the IP address to connect to the server, usually on port 443 for HTTPS. The "S" means Secure: the browser and server set up encryption first, so nobody on the network can read or change the data, and the browser can check that the site is real.

4. HTTP request
Once connected, the browser sends a request: GET / HTTP/1.1. GET is the method, meaning "give me this page", and / is the path.

5. HTTP response
The server sends back a status code (200 OK means success), headers such as Content-Type: text/html, and the HTML code of the page.

6. Rendering
The browser reads the HTML and builds the DOM (the structure of the page). It reads the CSS and builds the CSSOM (the styles). It combines them to work out the layout (where everything goes), then paints the pixels on the screen. The HTML also points to CSS, JavaScript and image files, so the browser sends extra requests to download each one.

## Diagram
![My URL trace diagram](images/trace-diagram.png)

## Questions

1. Which computer is the client and which is the server?
The client is my computer with my browser. The server is the DORSU web server that stores the website.

2. What does the user see if the DNS lookup fails?
The page does not load, and the browser shows an error like "This site can't be reached" (DNS_PROBE_FINISHED_NXDOMAIN), because it cannot find the IP address.

3. What is the difference between 200, 301 and 404?
- 200 OK: the request worked and the page was sent. Example: I ask for my grades at the registrar and they give me the paper.
- 301 Moved Permanently: the page now lives at a new address, and the browser is sent there automatically. Example: a store moved, so a sign on the old door tells me the new address.
- 404 Not Found: the server works, but that page does not exist. Example: I ask for a file that is not in the cabinet.