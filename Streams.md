Usage of the streams object:
```js
// Set `accessToken` cookie for vm-stream
document.cookie = `paperspace-jwt=${accessToken}`;
...
const vmStreamNode = document.querySelector('.vmStreamNode');
const vmInfo = ...; // Retrieve info from https://paperspace.github.io/paperspace-node/#programmatic-access-via-paperspace-node
streams.createStream(vmStreamNode, vmInfo).then(function (stream) {
  stream.open();
 // Run `stream.destroy();` when done
});
```

Usage of streams.internalApi:
```js
const { streams } = paperspace-client-sdk

// Declare your open VM request handler
streams.internalApi.onOpenVmRequest = function openVmRequestHandler(vmInfo) {
  // a stream with vmInfo was requested to be opened
};
streams.internalApi.ready();
```


