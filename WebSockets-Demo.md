Here is how it functions:
![](http://i.imgur.com/iW9Zxmt.gifv)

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