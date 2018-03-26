1. Routes configuration
There should be a mapping for http url and some processor of incoming requests for these urls.

`val route =
      path("hello") {
        get {
          complete(HttpEntity(ContentTypes.\`text/html(UTF-8)\`, "<h1>Say hello to akka-http</h1>"))
        }
      }

    val bindingFuture = Http().bindAndHandle(route, "localhost", 8080)`