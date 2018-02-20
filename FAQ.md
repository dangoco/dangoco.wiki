Here is the FAQ page.

## How can I use it if I don't have the required version of node.js?

The user may not have permission to change the node.js verison in the environment,so

just install a node.js use npm:

```shell
npm i npm && ./node_modules/.bin/npm i node@latest
```

Then run the client side or server side with the new node.js

```shell
./node_modules/.bin/node client.js ...args

./node_modules/.bin/node server.js ...args
```