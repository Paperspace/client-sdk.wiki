Usage of the streams object:
```js
const { streams } = require('@paperspace/client-sdk/');

const vmStreamNode = document.querySelector('.vmStreamNode'); // This could also be an iframe, if you want more control!
const vmInfo = {
  accessToken, // Make a request to your server to retrieve an accessToken using paperspace-node: https://paperspace.github.io/paperspace-node/resourceDelegations.html#.create
  machineId // Make a request to your server to retrieve machineId using paperspace-node: https://paperspace.github.io/paperspace-node/machines.html#.list
};
streams.createStream(vmStreamNode, vmInfo).then(function (stream) {
  stream.open();
 // Run `stream.destroy();` when done
});
```

Usage of streams.internalApi:
```js
const { streams } = require('@paperspace/client-sdk/');

// Declare your open VM request handler
streams.internalApi.onOpenVmRequest = function openVmRequestHandler(vmInfo) {
  // a stream with vmInfo was requested to be opened
};
streams.internalApi.ready();
```


