## Exposed Library

A few [koa](https://github.com/koajs/koa) based libraries and instances are made available to use throughout application:

- `Koa`: instantiated with `require('koa')` ([more](https://github.com/koajs/koa))
- `app`: instantiated with `new Koa()`
- `koaMount`: instantiated with `require('koa-mount')` ([more](https://github.com/koajs/mount))
- `koaCompose`: instantiated with `require('koa-compose')` ([more](https://github.com/koajs/compose))
- `koaBodyParser`: instantiated with `require('koa-bodyparser')` ([more](https://github.com/koajs/bodyparser))
- `minifier`: instantiated with `require('html-minifier')` ([more](https://github.com/kangax/html-minifier))

Usage example:

```js
module.exports = function(cuk) {
  const { Koa, app, koaMount, koaCompose, koaBodyParser } = cuk.pkg.http.lib
  
  app.use(...)
  ...
}
```

## Minifier

CUK HTTP allows you to minify/compress output automatically. You just need to enable it through [its setting](Install-&-Setup).