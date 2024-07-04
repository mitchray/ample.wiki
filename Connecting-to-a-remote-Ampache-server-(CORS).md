In order to connect to a remote Ampache server, it must accept the following

* 'Authorization' header: Needed to login via Ampache API
* 'X-Requested-With' header: Set by the Tabulator table library
* 'Access-Control-Allow-Origin': Wildcard `*` or explicitly set to your connecting URL

Example Apache config:

```
Header set Access-Control-Allow-Headers "Authorization, X-Requested-With"
Header set Access-Control-Allow-Origin "*"
```