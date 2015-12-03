Goji is already compatible with a great many third-party libraries that are themselves compatible with `net/http`, however some library authors have gone out of their way to include Goji compatibility specifically, perhaps by integrating more tightly with Goji's `web.C` or by providing a custom pattern type. A few such libraries are listed below:

* [httpauth](https://github.com/goji/httpauth) – HTTP Basic Authentication middleware for Go web services. Compatible with Goji, Gorilla, Gin & net/http (amongst many others).
* [goji/csrf](https://github.com/goji/csrf) – Cross Site Forgery Protection (CSRF) middleware for Goji with signed cookies. Leverages Goji's `web.C` request context and avoids a global map.
* [Middleware to set a few common security options](https://github.com/unrolled/secure)
* [Example Gzip Middleware](https://github.com/elcct/defaultproject/blob/master/system/gzip.go)
* [Gzip Middleware package](https://github.com/lidashuang/goji_gzip)
* [nosurf](https://github.com/justinas/nosurf) (CSRF Protection) that has a [simple example on using it with Goji](https://github.com/justinas/nosurf/blob/master/examples/goji.go).
* [gorilla/handlers](https://github.com/gorilla/handlers) — a small collection of logging and gzip middleware.
* [keengo](https://github.com/philpearl/keengo) - a middleware that logs requests/responses to keen.io.
* [context](https://github.com/goji/context) — a middleware that integrates Goji with `go.net`'s [`context.Context`](http://blog.golang.org/context)
* [tt_goji_middleware](https://github.com/philpearl/tt_goji_middleware) - a collection of middleware including rate limiting via redis, sessions (with redis, postgres and memory backends), logging, simple caching headers, reporting errors to sentry, and, because everyone does it, gzip.
* [tt_goji_oauth](https://github.com/philpearl/tt_goji_oauth) - add login with OAUTH to your Goji app - currently "login with Github" only.
* [cors](https://github.com/rs/cors) - a simple middleware to add CORS support to you API with a simple [Goji integration example](https://github.com/rs/cors/blob/master/examples/goji/server.go).
* [cji](https://github.com/pressly/cji) - an inline middleware chain for Goji web apps.
* [reverse](https://github.com/alehano/reverse) - URL reverse package.
* [balaur](https://github.com/sendyhalim/balaur) - An app container for goji (manage independent mini apps)
* [sessions](https://github.com/ymichael/sessions) - Simple server-side sessions for Goji
* [Minify middleware](https://github.com/jeevatkm/middleware) - HTML, Inline CSS & JS minification [simple example on using it with Goji](https://github.com/jeevatkm/middleware/blob/master/examples/goji.go)
* [recover](https://github.com/dre1080/recover) - HTTP recovery middleware
* [deferpanic middleware](https://github.com/deferpanic/deferclient) - DeferPanic middlware with an [example](https://deferpanic.com/help/exception-handling/goji)
* [negotiator](https://github.com/jchannon/negotiator) - HTTP Content Negotiation
* [permissions2](https://github.com/xyproto/permissions2) - Handle users, login states and permissions

--- 

If you'd like to develop a library or integration for Goji and would like an ever-so-slightly blessed repository to put your work in, send [Carl](https://github.com/zenazn) an email—ideally with some kind of design document or code or other "proof of work"—and he can create you a repository in the official [Goji contrib organization](https://github.com/goji).