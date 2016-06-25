### Setup a project with a previous wiki article
After setting everything up go to Main class and add:
```
  .webSocket("/:index/ws")
```

In `root.controller.Index` add a `ws` method like this:
```
  @WebSocket
  public String ws(String frame) {
    return frame.toUpperCase();
  }
```

As you can see: `@WebSocket` will mark this method as WebSocket handler. Also a different thing here is that it has to return.