### Hello World Tutorial -- without Maven

Here's what to do if your not a Maven fan.

Create a new Java project in Eclipse.
File -> New -> Java Project -> Name of project (webapp1) -> Finish

Then, create first package named `entry`:
![](https://i.imgur.com/JwGdaPi.png)

Create `Main.class` like this:
![](https://i.imgur.com/3eiiY3P.png)

Create two more packages `root.controller` and `root.view`. Then create `Index.class` like this:
![](https://i.imgur.com/G3fC5Ge.png)
Add this:
```java
package root.controller;

import com.pring.lucy.server.HttpController;

public class Index extends HttpController {
  @Override
  public void index() throws Exception {
    echo("Hello World");
  }
}
```

Create `index.html` in `root.view` like this:
![](https://i.imgur.com/oUoh81C.png)

Go to Package Explorer and right click on `webapp1` then select Properties -> Java Build Path -> Libraries tab and add Lucy dependencies:
![](https://i.imgur.com/bIO9mNQ.png)
click OK.

Right click Main.java and select Run As -> Java Application.

You should see:
`Ready. Navigate to http://localhost:8080/`

Open your browser and sky is the limit! :)