<a href="https://www.soklet.com">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://cdn.soklet.com/soklet-gh-logo-dark-v2.png">
        <img alt="Soklet" src="https://cdn.soklet.com/soklet-gh-logo-light-v2.png" width="300" height="101">
    </picture>
</a>

## Soklet Barebones App

This single-file [Soklet](https://www.soklet.com) example uses the bundled [soklet-4.1.0.jar](soklet-4.1.0.jar) and JDK 21 or later.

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

From the root of this repository, compile and start the app:

```shell
javac -parameters -processor com.soklet.SokletProcessor -cp soklet-4.1.0.jar -d build src/com/soklet/barebones/App.java
java -cp soklet-4.1.0.jar:build com.soklet.barebones.App
```

On Windows, use `java -cp "soklet-4.1.0.jar;build" com.soklet.barebones.App`.

The app listens on `127.0.0.1:8080` by default. You can pass a port as an argument. Press Ctrl+C to stop it.

### Testing

The examples show curl's verbose output. The curl version and `Date` header will vary.

#### Happy Path

##### Request

```shell
curl --verbose --silent --show-error "http://127.0.0.1:8080/"
```

##### Response

```text
*   Trying 127.0.0.1:8080...
* Connected to 127.0.0.1 (127.0.0.1) port 8080
> GET / HTTP/1.1
> Host: 127.0.0.1:8080
> User-Agent: curl/8.5.0
> Accept: */*
>
< HTTP/1.1 200 OK
< Content-Length: 13
< Content-Type: text/plain; charset=UTF-8
< Date: Mon, 07 Dec 2026 21:12:00 GMT
<
{ [13 bytes data]
* Connection #0 to host 127.0.0.1 left intact
Hello, world!
```

#### Query Parameters

##### Request

```shell
curl --verbose --silent --show-error "http://127.0.0.1:8080/test-input?input=123"
```

##### Response

```text
*   Trying 127.0.0.1:8080...
* Connected to 127.0.0.1 (127.0.0.1) port 8080
> GET /test-input?input=123 HTTP/1.1
> Host: 127.0.0.1:8080
> User-Agent: curl/8.5.0
> Accept: */*
>
< HTTP/1.1 200 OK
< Content-Length: 14
< Content-Type: application/json; charset=UTF-8
< Date: Mon, 07 Dec 2026 21:12:00 GMT
<
{ [14 bytes data]
* Connection #0 to host 127.0.0.1 left intact
{"input": 123}
```

#### Bad Input

##### Request

```shell
curl --verbose --silent --show-error "http://127.0.0.1:8080/test-input?input=abc"
```

##### Response

```text
*   Trying 127.0.0.1:8080...
* Connected to 127.0.0.1 (127.0.0.1) port 8080
> GET /test-input?input=abc HTTP/1.1
> Host: 127.0.0.1:8080
> User-Agent: curl/8.5.0
> Accept: */*
>
< HTTP/1.1 400 Bad Request
< Content-Length: 21
< Content-Type: text/plain; charset=UTF-8
< Date: Mon, 07 Dec 2026 21:12:00 GMT
<
{ [21 bytes data]
* Connection #0 to host 127.0.0.1 left intact
HTTP 400: Bad Request
```

For a larger example with authentication and a database, see the [Toy Store App](https://www.soklet.com/docs/toystore-app).
