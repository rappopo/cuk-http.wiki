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
    "task": {
      "clearUploadDir": {
        "maxAge": "24h",
        "exclude": []
      }
    }
  }
}
```

To change it to suite your app, do these:

- Go to your data directory. Defaults to `<app-dir>/data`, unless you put something else in `DDIR` flag at start
- `$ mkdir -p config/http.json`
- Edit that file, copy the above config and change it as you want it
- Save and restart CUK

Configuration properties:

- `common`: where all settings related to the main features reside
  - `server`: server settings
    - `ip`: IP address to bind to. Defaults to `0.0.0.0` (bind to all available IPs)
    - `port`: used port. Defaults to `3000`
  - `middlewareOpts`: settings related to the [built-in middlewares](Middleware)
    - `queryString`: query string mode. Defaults to `extended`. Other values incl.: `simple`, `strict`. [Click here](https://github.com/koajs/qs) for more
    - `upload`: setting for upload middleware
      - `dest`: destination directory. Defaults to `<data-dir>/tmp/upload`
  - `minifier`: [minifier](Features#minifier) settings
    - `enabled`: whether to enable this feature or not. Defaults: `false`
    - `opts`: [minifier options](https://github.com/kangax/html-minifier#options-quick-reference)
- `cuks`: where all settings related to other packages reside
  - `task`: settings for [CUK Task](https://github.com/rappopo/cuk-task)
    - `clearUploadDir`: remove old uploaded files. [More](Task#httpclearuploaddir)
      - `maxAge`: how long is a file considered to be old enough to trash
      - `exclude`: exclude files or directories related to the upload directory above. Exclude anything that match `<excluded/dir/file>*`