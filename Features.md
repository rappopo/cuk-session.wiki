## Session Variable

CUK Session provides session variable support through [koa-session](https://github.com/koajs/session). You can than set/get variables in ctx.session property anytime anywhere within your route/middleware:

```js
...
app.use(async (ctx, next) => {
  ctx.session.name = 'James Bond'
  console.log(ctx.session.name)
})
...
```

<a name="storage"></a>By default, session use cookie as its storage. CUK Session provides a very easy way to use ANY CUK Model as session's external storage:

- First set `useModel` to `true` in `session.json` as outlined [here](Install-&-Setup)
- Second, if you've already setup [a common database connector](https://github.com/rappopo/cuk-model/wiki/Connector) and you want to use it also for session's connector, just put your connector name in `session.json` like this:
  ```js
  ...
    },
    { 
      "cuks": {
        "connector": {
          "default": "app:<connector-name>"
        }
      }
    }
  }
  ```
- If you instead want to use a dedicated connector for this, than:
  - make sure you do `$ npm install --save @rappopo/dab-<dabtype>` first
  - then change default connector above to similar like this:
    ```js
    ...
    "connector": {
      "default": {
        "dab": "@rappopo/dab-<dabtype>",
        "opts": { ... }
      }
    }
    ```

## Flash Variable

Flash variable (based on [koa-flash-simple](https://github.com/ifraixedes/node-koa-flash-simple) with minor modifications) provides you a special variable that only last for the next request. After that, variable is disposed. Very useful to provide message to the user that he/she "Successfully logged in", for instance.

Flash variable use session variable internally, with its key is configured in `session.json`. You can change it to something else if it necessary.

To set/get flash variables:

```js
...
app.use(async (ctx, next) => {
  ctx.flash.set({
    message: 'Your secret PIN is: 1234'
    from: 'supersecretagent'
  })
  let message = ctx.flash.message
  let from = ctx.flash.from
  // or as a whole: let flashVar = ctx.flash.get()
  ...
})
```

If you install [CUK View](https://github.com/rappopo/cuk-view/wiki), flash variables are also available in views and can be called like this:

> <p>From: {{ ctx.flash.from }}</p> <p>Message: {{ ctx.flash.message }}</p>

