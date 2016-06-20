# Temporarily blocking abusive traffic


## Introduction

To stop brute-force login attempts
the system temporarily adds absuing IP addresses
to a block list on the web server firewall.
This blocking process is composed of the following parts:

1. A mechanism for reporting connecting IP addresses related to a system request.
2. A daemon collecting and analyzing system wide access information.
3. An interface to block IP addresses in web server firewall.


## Report connecting IP addresses

Every function in the system is ultimately performed by a Backend process.
Consequently, the Backend is the best place to report who is accessing,
or is trying to access a certain function,
such as logging in.

Because of the different kinds of services
that access the Backend cluster,
and the specifics of the network topology,
there isn't a single, straightforward way
to determine the source of a request:

* A login request from a back office user
  is an HTTP POST request from the client browser
  to the backend function `loginoffice`.
  It arrives at the apache server,
  is forwarded to the haproxy server
  which in turn forwards it
  to an available Backend.

* A login request from a member on the site
  is an HTTP POST request from the client browser
  to the site function `loginfragment` (right? double-check).
  The request is delivered to an available site process
  via apache and haproxy.
  The site then sends a request to the backend function `loginweb`;
  *that* request arrives at an available Backend
  via haproxy.

* more examples:
	* External system → apache → [haproxy →] WS → [haproxy →] Backend
    * FileQueueDaemon → [haproxy →] WS → [haproxy →] Backend
    * FileQueueDaemon → [haproxy →] BatchPayment → [haproxy →] Backend
    * Batch → [haproxy →] Backend

Thus,
to determine the originating address of a request
it is not enough for a Backend to look at
the source address of the connection
that the request is delivered over.
Intermediate proxies (apache, haproxy)
and services (BoplatsSite, BoplatsWS, BatchPayment, etc)
appends connection info to the request
by means of the `X-Forwarded-For` header field.
With this additional information,
and a specification of *trusted* sources,
it is possible to determine the true source of the request.


### Delegate analysis to separate daemon

In order to keep the Backend process as simple as possible
and not overburden it with functionality,
the job of determining the source IP address of a request
is delegated to the `BruteForceGuardDaemon` (more in the next section).
What's left for the Backend to do
is to summarize the connection information
and send it to the daemon.

A summary contains

* the remote IP address of the connection,
* the contents the X-Forwarded-For request header (a list if IP addresses),
* the name of the backend function
  (initially `loginweb`, `loginoffice`, `loginservice` and `logout`),
* the type of request (currently `login` and `logout`) ?
* type specific context information,
  e.g., the user supplied login name if type is `login`

The summary is encoded
and broadcast over BNet.


## Collect and analyse access information

The special purpose daemon `BruteForceGuardDaemon`
gathers information on failed and successful login attempts,
identifies patterns of abuse
and, when a brute force attack is determined to originate from a specific IP address,
blocks that address in the firewall.

A single instance of the daemon is run on one of the app servers.
This means there's a single point of failure for the service.


## Block IP addresses in the firewall

IP addresses that are deemed abusive
are added to an `ipset` list
used by `iptables` to block connections.
The block list is configured
to automatically delete entries after a timeout.


### Add addresses via HTTP

IP addresses can be blocked by using an HTTP service.

* reachable by application servers: `http://websrv/brute/block/1.2.3.4`
* explicitly unblocked: `http://websrv/brute/unblock/1.2.3.4`


### Manual maintenance and underlying iptables and ipset commands

To make manual maintenance of the block list easier
perhaps wrap the following ipset related commands
in custom scripts.
E.g., commands like `brutes block 1.2.3.4`, `brutes list`, etc,
seems easier to work with than using the full commands
as shown below.

```bash
# Create (and then destroy) an ipset named 'brutes'
# with timeout support and default timeout of 100 seconds.

ipset create brutes hash:ip timeout 100
ipset destroy brutes

# Make use of the set in the firewall, and list the firewall rules

iptables -A INPUT -m set --set brutes src -j DROP
iptables -n -L

# Add and delete 1.2.3.4 to/from the set

ipset -exist add brutes 1.2.3.4
ipset -exist add brutes 1.2.3.4 timeout 600 # custom timeout
ipset -exist del brutes 1.2.3.4

# Test if 1.2.3.4 is listed.

ipset test brutes 1.2.3.4
```

On CentOS, `ipset` is easily installed with `yum install ipset`.


### Notes and todo

* reinstate block list after reboot?
* limit to protocols?
* whitelist internal nets and addresses?
* prepare for ipv6, i.e., maybe `http://websrv/brute/block/ipv6/1234::5678` => blocks `1234::5678/64`?
