### Setup a project with a previous wiki article

In `root.controller.Index` add a say `ws` method like this:
```java
  @WebSocket
  public String ws(String frame) {
    return frame.toUpperCase();
  }
```

As you can see: `@WebSocket` will mark this method as WebSocket handler. Also a different thing here is that it has to return.

You'll see `WebSocket` mapping when you start the server as this:
```
   * Websocket: /:index/ws mapped on: root.controller.index.ws
```

By calling `broadcast(string)` you can broadcast a message to all open channels:
```java
  @View("")
  public void sendWS(String text) {
    echo(text);
    broadcast(text);
  }
```
`GET /:index/sendWS/asd`:
Will broadcast "asd" to all active channels.
