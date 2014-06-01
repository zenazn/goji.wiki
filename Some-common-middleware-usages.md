## Secure

Go middleware that implements a few quick security wins.

https://github.com/unrolled/secure

```go
secureMiddleware := secure.New(secure.Options{
	AllowedHosts:          []string{"127.0.0.1", "ssl.example.com"},
	SSLRedirect:           true,
	SSLHost:               "ssl.example.com",
	SSLProxyHeaders:       map[string]string{"X-Forwarded-Proto": "https"},
	STSSeconds:            315360000,
	STSIncludeSubdomains:  true,
	FrameDeny:             true,
	ContentTypeNosniff:    true,
	BrowserXssFilter:      true,
	ContentSecurityPolicy: "default-src 'self'",
	IsDevelopment:         true,
})
	
goji.Use(secureMiddleware.Handler)
```