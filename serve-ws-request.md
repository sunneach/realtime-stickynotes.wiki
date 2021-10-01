The new websocket message lands on our callback we provided [before](https://github.com/sunneach/realtime-stickynotes/wiki/initiate-ws-session):
```erlang
ws_request_handler(Request,_,_) ->
    {Mod,Server,ReplyChannel} = client_keeper:get(),
    process_messages(Request,Mod,Server,ReplyChannel).
```
the websocket request can have multiple messages, so we process them all one by one in this clause:
```erlang
process_messages(Request,Mod,Server,ReplyChannel) ->
    Result = Mod:user_action(Request,Server),
    % ?DEBUG(Result),
    {Action,Answer} = Result,
    % ?DEBUG([Action,Answer]),
    make_reply(Answer =:= record_deleted,Mod,Server,ReplyChannel,
               Action,Answer).
```
since our client has only the _note_handler_ module requested,
so the `Mod` for now will be equal to the `note_handler`:
```javascript
// the application.js:
  const ws = new WebSocket('ws://localhost:' 
     + port + '/websocket/note_handler');
```
We want the client to be informed on the result of his action. `ReplyChannel` is used just for that.

If we dropped a note into the trash bin on the client web page,
we want to let everybody know about the remaining set of notes.

```erlang
make_reply(?RECORD_DELETED,Mod,Server,ReplyChannel,_Action,_Answer) ->
                Mod:reply(ok,ReplyChannel),
                broadcast(true, Mod, Server);
```
All other client actions, like create or update note we want to broadcast.
The only exception is when the client browser explicitly asks for the current set of notes.
Since there were no changes - there is nothing to tell everybody:
```erlang
make_reply(?RECORD_NOT_DELETED,Mod,Server,ReplyChannel,Action,Answer) ->
                Mod:reply(Answer,ReplyChannel),
                broadcast(Action =/= read_all,Mod,Server).
```
####  [ Previous page ](https://github.com/sunneach/realtime-stickynotes/wiki/serve-static-files)&nbsp; &nbsp; &nbsp;       [Home](https://github.com/sunneach/realtime-stickynotes/wiki/home) &nbsp; &nbsp; &nbsp; 