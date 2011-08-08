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

## IIS
_You know how to do it in IIS? Please update the Page, we would appreciate that_