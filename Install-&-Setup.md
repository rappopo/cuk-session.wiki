To install this package, invoke this command inside your Rappopo CUK app directory:

```
$ npm install --save @rappopo/cuk-http
```

By default, the following configuration apply:

```js
{
  "common": {
    "opts": {
      "key": "cuk:session",
      "maxAge": "24h",
      "overwrite": true,
      "httpOnly": true,
      "signed": true,
      "rolling": false,
      "renew": false
    },
    "flash": {
      "key": "flash"
    },
    "useModel": false
  },
  "cuks": {
    "model": {
      "connector": {
        "default": {
          "dab": "@rappopo/dab-memory",
          "opts": {}
        }
      }
    }
  }
}
```

To change it to suite your app, do these:

- Go to your data directory. Defaults to `<app-dir>/data`, unless you stated otherwise in `DDIR` flag at start
- `$ mkdir -p config/session.json`
- Edit that file, copy the above config and change it as you want it
- Save and restart CUK

Setting properties:

- `common`: where all settings related to the main features reside
  - `opts`: session settings according to [koa-session](https://github.com/koajs/session)
    - `key`: session key. Defaults to `cuk:session`
    - `maxAge`: cookie's expiration time. In unit of time format, defaults: `24h`
    - `overwrite`, `httpOnly`, `signed`, `rolling`, `renew`: [see here](https://github.com/koajs/session)
  - `useModel`: whether to use CUK Model for storage or not. Defaults to `false` which means using cookie storage
- `cuks`: where all settings related to other packages reside
  - `model`: only used if `useModel` above is `true`
    - `connector`: if `useModel` is `true`, this is the default connector to be used. A memory based storage with no persistance. To change to something else, please [read along here](https://github.com/rappopo/cuk-model/wiki/Connector)