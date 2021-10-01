The realtime stickynotes app is responsible for three types of requests:

* static files (HTML, javascript, CSS, etc)
* websocket initialization
* the websocket request itself
** we are asking Mochiweb to extract the request method:
```erlang
http_handler(Request) -> 
    RequestMethod = mochiweb_request:get(method, Request),
    process_request(RequestMethod, Request).
```
** we are interested only in GET requests:
```erlang
process_request('GET', Request) ->
    IsWebsocketRequest = is_a_websocket_request(Request),
    handle_request(IsWebsocketRequest, Request).
```
 we need to know if the client starts a new websocket session:
* does the request have an Upgrade header?
* if it does - is its value equal to `websocket`?
```erlang
is_a_websocket_request(Request) ->
    Upgrade = mochiweb_request:get_header_value("Upgrade", Request),
    Upgrade =/= undefined
        andalso string:to_lower(Upgrade) =:= "websocket".
```
 our server can potentially serve different applications, so we provide a route:
```erlang
handle_request(?WEBSOCKET_REQUEST, Request) ->
    route(Request);
```
 to serve a file we call a dedicated function:
```erlang
handle_request(?REGULAR_REQUEST, Request) ->
    serve_file(Request).    
```
#### [ Previous page ](https://github.com/sunneach/realtime-stickynotes/wiki/initiate-ws) &nbsp; &nbsp; &nbsp;       [Home](https://github.com/sunneach/realtime-stickynotes/wiki/home) &nbsp; &nbsp; &nbsp;      [ Next page ](https://github.com/sunneach/realtime-stickynotes/wiki/initiate-ws-session)