The following [helpers](https://github.com/rappopo/cuk/wiki/Helpers) are available:

## helper('http:middleware')(name)

Get named middleware.

#### Arguments

- `name`: middleware name in `<pkgId>:<name>` format. *Required*

#### Returns

Returns named middleware or throws Error

## helper('http:composeMiddleware')(item)

Combine many types of middlewares and composed through [koa-compose](https://github.com/koajs/compose) to allow to use in an app route

#### Arguments

- `item`: mixed types
  - `function`: function middleware goes straight to koa-compose
  - `string`: chopped, if possible, into multiple items first and then piped each one through `helper('http:middleware')` above to get its function middleware, then goes to koa-compose
  - `array`: check each items for its type, find its function middleware, then composed

#### Returns

Returns an array of middleware that is safe to use in an app route 