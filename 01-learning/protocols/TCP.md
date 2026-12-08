## TCPMUX (TCP Port Service Multiplexer)
Multiplexing service that may be accessed with a network protocol to contact any one of a number of available TCP services of a host on a single, well-known port number.

### How it works
A host may connect to a server that supports the TCPMUX protocol on **TCP port 1**.

> Port 1 is the first assigned port in the entire Internet port registry.
> While port 0 is reserved as a wildcard, a placeholder the OS uses when you say "give me any available port," port 1 is the first door that was deliberately given a name and a purpose.
> It runs TCPMUX, the TCP Port Service Multiplexer, a protocol that lets a client connect to a single port and ask for any service by name.
> The idea was simple: instead of memorising that FTP lives on port 21 and SMTP lives on port 25, you could connect to port 1, type the name of the service you wanted, and the server would either connect you or tell you no. (Sources: connected.app)

The host then sends a name of the service required, followed by a pair of carriage return and line feed characters (CRLF).
The server replies with a '+' or '-' character and an optional message, followed by CRLF.
In case of a positive reply ('+'), the protocol or service requested is started, otherwise the connection is closed.

### Security risks
Enabling TCPMUX on a server enables an attacker to easily find out the services running on the host, either by using the "HELP" command or by requesting a large number of services.

This has the same effect as port scannning the host for available services iteratively.
Because TCPMUX allows someone to use any service only by accessing port number 1, the protocol makes it difficult to apply traditional port-based firewall rules that block access from certain or all hosts to specific services.

(Sources: Wikipedia)