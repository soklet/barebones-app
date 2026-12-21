<a href="https://www.soklet.com">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://cdn.soklet.com/soklet-gh-logo-dark-v2.png">
        <img alt="Soklet" src="https://cdn.soklet.com/soklet-gh-logo-light-v2.png" width="300" height="101">
    </picture>
</a>

## Soklet Barebones App

This single-file [Soklet](https://www.soklet.com) example uses the bundled [soklet-4.2.0.jar](soklet-4.2.0.jar) and JDK 21 or later.

### Source Code

The entire application is contained in [src/com/soklet/barebones/App.java](src/com/soklet/barebones/App.java), which is reproduced below.

```java
public class App {
  @GET("/")
  public String index() {
    return "Hello, world!";
  }

  @GET("/test-input")
  public Response testInput(@QueryParameter Integer input) {
    return Response.withStatusCode(200)
        .headers(Map.of("Content-Type", List.of("application/json; charset=UTF-8")))
        // A real application would not construct JSON in this manner
        .body("{\"input\": " + input + "}")
        .build();
  }

  public static void main(String[] args) throws Exception {
    int port = args.length == 0 ? 8080 : Integer.parseInt(args[0]);
    HttpServer server = HttpServer.withPort(port).host("127.0.0.1").build();
    Soklet soklet = Soklet.run(SokletConfig.withHttpServer(server).build());
    System.out.println("Soklet Barebones App started on port " + server.getBoundAddress().orElseThrow().getPort());
    soklet.awaitShutdown();
  }
}
```

### Building and Running

From the repository root, use the same JAR for compilation and startup.
The commands below use the bundled JAR by default.

```shell
SOKLET_JAR="${SOKLET_JAR:-soklet-4.2.0.jar}"
javac -parameters -processor com.soklet.SokletProcessor -cp "$SOKLET_JAR" -d build src/com/soklet/barebones/App.java
java -cp "${SOKLET_JAR}:build" com.soklet.barebones.App
```

In PowerShell, change the first line to select a different JAR.

```powershell
$SokletJar = "soklet-4.2.0.jar"
javac -parameters -processor com.soklet.SokletProcessor -cp $SokletJar -d build src/com/soklet/barebones/App.java
java -cp "$SokletJar;build" com.soklet.barebones.App
```

The app listens on `127.0.0.1:8080` by default. You can pass a port as an argument. Press Ctrl+C to stop it.

### Testing

The `>` lines show the request from curl's verbose trace. Each response shows the status, headers, and full body. The curl version and `Date` header will vary.

#### Happy Path

##### Request

```shell
curl --verbose --include --silent --show-error "http://127.0.0.1:8080/"
```

```text
> GET / HTTP/1.1
> Host: 127.0.0.1:8080
> User-Agent: curl/8.5.0
> Accept: */*
```

##### Response

```text
HTTP/1.1 200 OK
Content-Length: 13
Content-Type: text/plain; charset=UTF-8
Date: Mon, 07 Dec 2026 21:12:00 GMT

Hello, world!
```

#### Query Parameters

##### Request

```shell
curl --verbose --include --silent --show-error "http://127.0.0.1:8080/test-input?input=123"
```

```text
> GET /test-input?input=123 HTTP/1.1
> Host: 127.0.0.1:8080
> User-Agent: curl/8.5.0
> Accept: */*
```

##### Response

```text
HTTP/1.1 200 OK
Content-Length: 14
Content-Type: application/json; charset=UTF-8
Date: Mon, 07 Dec 2026 21:12:00 GMT

{"input": 123}
```

#### Bad Input

##### Request

```shell
curl --verbose --include --silent --show-error "http://127.0.0.1:8080/test-input?input=abc"
```

```text
> GET /test-input?input=abc HTTP/1.1
> Host: 127.0.0.1:8080
> User-Agent: curl/8.5.0
> Accept: */*
```

##### Response

```text
HTTP/1.1 400 Bad Request
Content-Length: 21
Content-Type: text/plain; charset=UTF-8
Date: Mon, 07 Dec 2026 21:12:00 GMT

HTTP 400: Bad Request
```

For a larger example with authentication and a database, see the [Toy Store App](https://www.soklet.com/docs/toystore-app).
