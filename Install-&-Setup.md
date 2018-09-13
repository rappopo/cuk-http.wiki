To install this package, invoke this command inside your Rappopo CUK app directory:

```
$ npm install --save @rappopo/cuk-http
```

By default, the following configuration apply:

```
{
  "common": {
    "server": {
      "ip": "0.0.0.0",
      "port": 3000
    },
    "middlewareOpts": {
      "queryString": "extended",
      "upload": {
        "dest": "<data-dir>/tmp/upload"
      }
    },
    "minifier": {
      "enabled": false,
      "opts": {
        ... minifier options ...
      }
    },
    "printError": true,
  },
  "cuks": {
    "log": true,
    "task": {
      "clearUploadDir": {
        "maxAge": "24h",
        "exclude": []
      }
    }
  }
}
```

