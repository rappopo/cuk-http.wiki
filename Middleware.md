## http:bodyParser([opts])

A wrapper of [koa-bodyparser](https://github.com/koajs/bodyparser) middleware

#### Arguments:

- `opts`: options [as described here](https://github.com/koajs/bodyparser#options), defaults as stated [here](Install-&-Setup). To override settings globally, just follow the steps described on that page. To override locally, see usage example down below

#### Returns:

Returns koa-bodyparser middleware

#### Usage Example:

```js
...
const { helper } = cuk.pkg.core.lib
const { app } = cuk.pkg.http.lib
const opts = { ... }
app.use(helper('http:middleware')('http:bodyParser')(opts)
...
```

## http:cors([opts])

## http:etag([opts])

## http:queryString([opts])

## http:responseTime()

## http:uploadAny([opts])

## http:uploadArray(fieldName[, maxCount[, opts]])

## http:uploadFields(fields[, opts])

## http:uploadNone([opts])

## http:uploadSingle(fieldName[, opts])
