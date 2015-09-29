### Hello World Tutorial -- With Maven
- File -> New Project -> Maven Project
![File -> New Project -> Maven Project](https://i.imgur.com/c2GMLZm.png)

- Edit `pom.xml` and add:
![](https://i.imgur.com/Ayq9Xvu.png)
```
  <dependencies>
	  <dependency>
		  <groupId>com.pr-ing</groupId>
		  <artifactId>lucy</artifactId>
		  <version>1.0</version>
		</dependency>
  </dependencies>
```

- Create an entry point for the app:
![](https://i.imgur.com/CKbP6Ez.png)
```java
package entry;

import com.pring.lucy.server.Server;

public class Main extends Server {
  public static void main(String[] args) throws Exception {
    new Main()
    // .database("jdbc:mysql://HOST:3306/DB", "U", "P")
    // .sessionAge(60)
    // .gzip()
    // .production()
    // .withoutCookies()
    // .staticLocation("/var/www")
    .port(8080)
    .serve();
  }
}
```

- Create the handler and view:
![](http://i.imgur.com/XixVD5j.png)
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
![](http://i.imgur.com/khuRKI7.png)
```html
Hello World
```

- Run Main.java as Java Application, and:
![Mrekullia](http://i.imgur.com/IhjAN5n.png)