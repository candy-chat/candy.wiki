# HTTP Proxy Configuration

## Apache

	AddDefaultCharset UTF-8
	Options +MultiViews
	RewriteEngine On
	RewriteRule http-bind/ http://yourhost.com:5280/http-bind/ [P]

* **Requirements:** mod_rewrite, mod_proxy, mod_proxy_http
* **Documentation:** http://httpd.apache.org/docs/2.2/rewrite/flags.html#flag_p

## nginx

	location /http-bind/ {
		proxy_pass  http://yourhost.com:5280/http-bind/;
		proxy_buffering off;
		tcp_nodelay on;
	}

* **Requirements:** http_proxy_module
* **Documentation:** http://wiki.nginx.org/HttpProxyModule

## lighttpd

	proxy.server = (
		"http-bind/" =>
			( (
				"host" => "127.0.0.1",
				"port" => 5280
			) )
	)

* **Requirements:** mod_proxy
* **Documentation:** http://redmine.lighttpd.net/wiki/1/Docs:ModProxy

## Node.js

Write a simple HTTP proxy for node.js. Check out [candy-node](https://github.com/pstadler/candy-node) for a complete solution.

```Javascript
var fs = require('fs'),
	http = require('http');
	
http.createServer(function(request, response) {	

	if(request.url === '/http-bind/') {
		var proxy_request = http.request({
			host: 'yourhost.com',
			port: 5280,
			path: '/http-bind/',
			method: request.method
		});
		
		proxy_request.on('response', function(proxy_response) {
			proxy_response.on('data', function(chunk) {
				response.write(chunk, 'binary');
			});			
			proxy_request.on('end', function() {
				response.end();
			});
			response.writeHead(proxy_response.statusCode, proxy_response.headers);
		});
		
		request.on('data', function(chunk) {
			proxy_request.write(chunk, 'binary');
		});
		request.on('end', function() {
			proxy_request.end();
		});
	}
	
}).listen(80);
```

## IIS
_You know how to do it in IIS? Please update the Page, we would appreciate that_