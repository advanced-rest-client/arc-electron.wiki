This is a documentation for next release of ARC. 
It is not yet released in current stable version.

***

The Advanced REST Client application allows you to create a host rules that will be applied just before the connection is made to the remote machine. This may be familiar to you if you ever used `hosts` file on your operating system. This functionality almost works the same way but but with few additional upgrades described in this manual. 

Each rule is consistent of `from` and `to` URI. The rule to be applied to the URL has to contain ant string value in both fields. Otherwise it's ignored.
The `from` property is the host that you may enter in ARC's URL field. The URL value fill be replaced with value of `to` property of the rule.

In contrast to regular hosts file it allows you to defile URIs instead of hosts values only. Also, it accepts `*` symbol in `from` field which means it accepts any string.

Replaced value only affects connection host name when making the request. **It does not affect the `host` header sent to the server.** This way you can test virtual server configuration on your localhost without editing `hosts` file.

## Examples

### Host only mapping

From: `212.77.100.101`
To: `127.0.0.1`

This will result with translating the following URL `https://212.77.100.101/index.html` into `https://127.0.0.1/index.html`. 

### URI mapping

From: `http://domain.com/api`
To: `http://127.0.0.1:8081`

This will result with translating the following URL `http://domain.com/api/endpoint/?query=something` into `https://127.0.0.1:8081/endpoint/?query=something`.

### With asterisk

From: `http://212.77.100.101/*/`
To: `http://localhost/path/to/endpoint/`

This will result with translating the following URL `http://212.77.100.101/api/whathever/here/test?query=something` into `http://localhost/path/to/endpoint/test?query=something`.