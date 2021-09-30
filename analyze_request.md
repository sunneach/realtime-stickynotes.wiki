# Analyze request

The handler just extracts the request method and passes further the `GET` requests only:
```erlang

http_handler(Request) -> 
    RequestMethod = mochiweb_request:get(method, Request),
    process_request(RequestMethod, Request).

process_request('GET', Request) ->
    IsWebsocketRequest = is_a_websocket_request(Request),
    handle_request(IsWebsocketRequest, Request).
```

The decision to qualify the request as a websocket session start is
based on the HTTP header `Upgrade`: 

if the Upgrade value exists and is equal to `websocket`, than we have a new 
websocket session and will pass the request to the route, 
otherwise we are expected to serve a static file:

```erlang
is_a_websocket_request(Request) ->
    Upgrade = mochiweb_request:get_header_value("Upgrade", Request),
    Upgrade =/= undefined
        andalso string:to_lower(Upgrade) =:= "websocket".

handle_request(?WEBSOCKET_REQUEST, Request) ->
    route(Request);
handle_request(?REGULAR_REQUEST, Request) ->
    serve_file(Request).    
```