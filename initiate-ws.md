The following javascript code is responsible for websocket initialization.

In the file `application.js`, the following parses the port number out of the connected URL:

```javascript

... snip

var _port = window.location.href.split('/')[2].split(':')[1];
port = (_port == undefined) ? 80 :_port;

... snip
```

Then the found value (we have set it to 5001 ininially) is used for websocket connection:

```javascript
    const ws = new WebSocket('ws://localhost:' 
     + port + '/websocket/note_handler');
```

Also the callbacks are defined

* `ws.onopen`,
* `ws.onclose`,
* and `ws.onmessage` 

to handle corresponding events.

To send a text 'hello' using this websocket, we use

```javascript
    ws.send('hello');
```


#### [ Previous page ](https://github.com/sunneach/realtime-stickynotes/wiki/start-the-mochiweb-web-server) &nbsp; &nbsp; &nbsp;       [Home](https://github.com/sunneach/realtime-stickynotes/wiki/home) &nbsp; &nbsp; &nbsp;      [ Next page ](https://github.com/sunneach/realtime-stickynotes/wiki/analyze-request)