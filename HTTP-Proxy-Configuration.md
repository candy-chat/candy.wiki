# HTTP Proxy Configuration

## Apache

	AddDefaultCharset UTF-8
	Options +MultiViews
	RewriteEngine On
	RewriteRule http-bind/ http://yourhost.com:5280/http-bind/ [P]

## nginx

	location /http-bind/ {
		proxy_pass  http://yourhost.com:5280/http-bind/;
		proxy_buffering off;
		tcp_nodelay on;
	}

## lighttpd

	proxy.server = (
		"http-bind/" =>
			( (
				"host" => "127.0.0.1",
				"port" => 5280
			) )
	)