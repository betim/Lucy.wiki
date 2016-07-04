Here is how it works:

[![-](https://img.youtube.com/vi/2rqAoEja_xo/0.jpg)](https://www.youtube.com/watch?v=2rqAoEja_xo)

Here is the code:
```java
public class Index extends HttpController {
  @WebSocket
  public String ws(String message) {
    return this.toString() + " " + message.toUpperCase();
  }
  
  @View("")
  public void sendWS(String text) {
    echo(text);
    broadcast(text);
  }
}
```

```javascript
...
socket = new WebSocket("ws://0.0.0.0:8080/:index/ws");
...
```