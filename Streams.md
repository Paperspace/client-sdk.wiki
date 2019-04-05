Usage of the streams object:
```js
const vmStreamNode = document.querySelector('.vmStreamNode'); // This could also be an iframe, if you want more control!
const vmInfo = ...; // Retrieve info from https://paperspace.github.io/paperspace-node/#programmatic-access-via-paperspace-node
streams.createStream(vmStreamNode, vmInfo).then(function (stream) {
  stream.open();
 // Run `stream.destroy();` when done
});
```

Usage of streams.internalApi:
```js
import { streams } from '@paperspace/client-sdk'

// Declare your open VM request handler
streams.internalApi.onOpenVmRequest = function openVmRequestHandler(vmInfo) {
  // a stream with vmInfo was requested to be opened
};
streams.internalApi.ready();
```


