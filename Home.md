# How to use Mochiweb and its websocket functionality?

## How does the realtime stickynotes app work?

The original application by Beebole requires all to refresh the browser to see the changes.
It uses AJAX with HTTP get or post requests. I always wanted to add real time pushes to it, and
it felt natural to use web sockets for that rather than the Comet' long poll approach.

## The plan

1. [start the mochiweb server](https://github.com/sunneach/realtime-stickynotes/wiki/start-the-mochiweb-web-server)
2. [initiate a websocket connection to mochiweb on the browser](https://github.com/sunneach/realtime-stickynotes/wiki/initiate_ws)
3. [analyze the incoming request on the server](https://github.com/sunneach/realtime-stickynotes/wiki/analyze_request)
4. [initiate websocket session](https://github.com/sunneach/realtime-stickynotes/wiki/initiate_ws_session)
5. [serve static files](https://github.com/sunneach/realtime-stickynotes/wiki/serve_static)
6. [serve websocket request]([serve static files](https://github.com/sunneach/realtime-stickynotes/wiki/serve_ws_request))


