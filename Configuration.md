Configuration files are located in the `config` directory. `default.json` is used when `NODE_ENV` is not defined or where a matching environment configuration file does not exist.

### Setting Environment

If you'd like to have a different [configuration file](https://github.com/lorenwest/node-config/wiki/Configuration-Files#file-load-order/) a particular environment ("production", for example):

1. Set the environment at the command line: `export NODE_ENV=production`
2. Create a `config/production.json` file with variables from [`config/default.json`](https://github.com/dmhendricks/nodejs-simple-message-relay/blob/master/config/default.json) that you'd like to override. Example:

```json
{
    "server": {
        "address": "0.0.0.0"
    },
    "demo_page": false,
    "api_keys": [
        "abc123def",
        "tuv456xyz"
    ],
    "sockets": [
        "my-socket-name"
    ]
}
```

:warning: If `api_keys` is an empty array, validation will not occur and **_all message_** will be accepted (useful for local development and debugging, not recommended when publicly accessible).

:pushpin: See [restify-cors-middleware](https://github.com/Tabcorp/restify-cors-middleware#usage) for CORS configuration options.
