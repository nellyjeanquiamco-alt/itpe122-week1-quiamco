# Part A - Trace a URL

## A1. DNS Lookup

Website: https://www.dorsu.edu.ph

Command used:

nslookup www.dorsu.edu.ph

Output:

text
Server:  UnKnown
Address:  fe80::1

Non-authoritative answer:
Name:    www.dorsu.edu.ph
Addresses:  2606:4700:3036::6815:1e68
           2606:4700:3036::ac43:acbf
           172.67.172.191
           104.21.30.104

## A2. Understanding the DNS Result

1. What does fe80::1 represent?

fe80::1 represents an IPv6 link-local unicast address with an interface identifier of 1, most commonly used as a default gateway on a local network segment.

2. Why does the result say "Non-authoritative answer"?

A "Non-authoritative answer" in nslookup means the DNS response came from a recursive resolver or cache, not directly from the domain's authoritative name server.

3. Why are there multiple IP addresses?

There are multiple IP addresses because networks assign separate addresses to different devices, local versus public connections, protocol versions (IPv4 and IPv6), and redundant servers to route traffic accurately and prevent bottlenecks.

## A3. URL Breakdown

1. Protocol: HTTPS

HTTPS (Hypertext Transfer Protocol Secure) is the encrypted version of HTTP that uses TLS (or its predecessor, SSL) to protect data exchanged between a web browser and a server over TCP port 443.

2. Subdomain: www

The www subdomain (such as www.example.com) is a standard subdomain prefix placed before a main domain name to serve web content. 

3. Domain Name: dorsu.edu.ph

The official domain name for Davao Oriental State University is dorsu.edu.ph. It uses the .edu.ph top-level domain reserved for recognized academic institutions in the Philippines.

4. Domain Extension: .edu

.edu is a sponsored top-level domain (sTLD) created in 1985 for educational institutions and administered by EDUCAUSE.

5. Country Code: .ph

The .ph country code is the internet top-level domain (ccTLD) for the Philippines.

## A4. How a URL Works

1. User enters the URL.

After a user enters a URL into a browser and presses Enter, the browser loads the webpage.

2. DNS Lookup.

A DNS lookup is the process of translating a human-readable domain name (like example.com) into a machine-readable IP address (like 192.0.2.1)—or vice versa in a reverse lookup—using the Domain Name System.

3. Establishing a Connection.

In networking, establishing a TCP connection uses a three-way handshake (SYN → SYN-ACK → ACK) to sync sequence numbers and confirm both devices are ready to exchange data.

4. Sending an HTTP Request.

Sending an HTTP request is how a client (such as a web browser or mobile app) asks a server to fetch data or perform an action. It is the foundational message in the web's request-response cycle.

5. Server Response.

A server response is the message a server sends back to a client after receiving and processing a request.

6. Rendering the Website.

Rendering a website is the process of turning HTML, CSS, and JavaScript code into a visual, interactive page in a user's browser.
www.dorsu.edu.ph