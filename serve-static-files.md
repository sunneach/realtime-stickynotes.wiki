* we are asking Mochiweb for the resource path
* and looking for a local relative path, starting with our _priv/_ folder
* if the path is not specified - we use _index.html_ by default
```erlang
serve_file(Request) ->
    URIPath = mochiweb_request:get(path,Request),
    LocalFileName = extract_local_path(URIPath),
    mochiweb_request:serve_file(LocalFileName,"priv",Request).

extract_local_path("/") -> "index.html";
extract_local_path(URIPath) -> string:slice(URIPath,1).
```

[ Previous page ](https://github.com/sunneach/realtime-stickynotes/wiki/initiate-ws-session) &nbsp; &nbsp; &nbsp;       [Home](https://github.com/sunneach/realtime-stickynotes/wiki/home) &nbsp; &nbsp; &nbsp;      [ Next page ](https://github.com/sunneach/realtime-stickynotes/wiki/serve-ws-request)