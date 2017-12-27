# Configure varnish
#### environment -- CentOS Linux release 7.4.1708
Assume we have 2 servers with distributed minio connected, and 4 disks on each server, which makes an 8 server distributed minio.
Server 1:
http://10.0.2.12, with disk minio_(A/B/C/D) on /home/minio/
Server 2:
http://10.0.2.13, with disk minio_(A/B/C/D) on /home/minio/
Server 3:
http://10.0.2.14, with disk minio_(A/B/C/D) on /home/minio/ 
Servers have **port 9000** on for minio.

Briefly introducing Varnish, it is a caching HTTP reverse proxy. It recieves request from the client and tries to answer them from the cache. If Varnish cannot answer the request from the cache it will forward the request to the backend, fetch the response, store it in the cache and deliver to the client.
```
recieve client request from listening port...
if ( able to answer from cache ) 
    deliver to client
else 
    forward to backend, fetch and store to cache, deliver to client.
```
We mainly configure Varnish through **the VCL file**, which is configured by VCL Language.
##### -f VCL file
Specifies which VCL file to configure. The default file runned in CentOS **/etc/varnish/default.vcl**
# VCL Syntax
##### Important objects
`req` : the request object
`bereq` : the backend request project, based on `req`
`resp` : the HTTP response
`beresp` : the backend response
`obj` : object stored in chache, read **only**
##### return() keywords
`fail`
Intended for fatal errors, for which only minimal error handling is possible.
`pipe`
Client and backend starts connection and stayed unaltered until connection ends. Simply turns into a TCP proxy.
`pass`
Request is passed to backend and returned to client, but is not entered into cache.
`restart`
Restarts the transaction. For a restart, all modifications to req attributes **are preserved** except for req.restarts and req.xid, which need to change by design.
##### Backend server
Declare a backend server.
```VCL
backend server1 {
    .host="10.0.2.12";
    .port="9000";
}
```
##### vcl_recv
With multiple backend servers you may specify `vcl_recv` where to send.
```VCL
sub vcl_recv {
    if ( req.http.User-agent ~ /mobile/ ) {
        set req.backend_hint=server1;
    }
    else {
        set req.backend_hint=server2;
    }
}
```
##### Directors
For **load balancing**, group multiple backends into a **director(group)** to increase performance. (need to import VMOD, Varnish module)

This does a [Round-robin method](https://en.wikipedia.org/wiki/Round-robin_scheduling) among the three servers.
```VCL
import directors;
backend server 1 { .host=10.0.2.12; }
backend server 2 { .host=10.0.2.13; }
backend server 3 { .host=10.0.2.14; }
sub vcl_init {
    new bar=directors.round_robin();
    bar.add_server(server1);
    bar.add_server(server2);
    bar.add_server(server3);
}
sub vcl_recv {
    set req.backend_hint=bar.backend();
}
```
To put more weight on some of the VM, we can use random to implement it, since Varnish doen't have a `weighted` variant. For the below code, `bar` will roll a 10-sided dice, 1-4 returns server1, 5-7 returns server2, 8-10 returns server3.
```VCL
sub vcl_init {
    new bar=directors.random();
    bar.add_server(server1,4);
    bar.add_server(server2,3);
    bar.add_server(server3,3);
}
```
##### Access Control Lists (ACL)
Declare and initialize a named access control list which can later be used to match client addresses.
```VCL
acl server1 {
    "10.0.2.12/24";
}
if ( client.ip ~ server1 ) {
    return (pipe);
}
```
##### Health checks
Set up `.probe`. The below will check `10.0.2.12` every 5 second, then timeout 1 second. If 5 out of 3 checks succeed then server 1 would be considered healthy.
```VCL
backend server1 {
    .host=10.0.2.12;
    .probe={
        .url="/";
        .timeout=1s;
        .interval=5s;
        .window=5;
        .threshold=3;
    }
}
```


