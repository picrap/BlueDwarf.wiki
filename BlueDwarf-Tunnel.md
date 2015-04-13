# Blue Dwarf Tunnel in a nutshell
(or everywhere else you want to put it).

## What is it

The Blue Dwarf tunnel is a simple wrapper to tunnel proxy servers. Its initial purpose was to get out of corporate proxy servers (the ones who decide what's best for you to watch).
It can be also used for anonymization, to preserve freedom of speech in countries where such things are not appreciated by authorities.

## How to use it

```csharp
using BlueDwarf.Net.Proxy.Client;

// ...

var client = new TunnelProxyClient();
var route = client.CreateRoute(new ProxyServer("http=10.0.0.1:8080")) // this is an example
using(var socket = route.Connect(new DnsEndPoint("http://mysite.com", 80)))
{
   // now your socket is secure
}
```

## Further documentation

