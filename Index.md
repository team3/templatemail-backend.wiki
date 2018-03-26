1. Routes configuration
There should be a mapping for http url and some processor of incoming requests for these urls.
https://doc.akka.io/docs/akka-http/current/introduction.html
2. Controller/s which will be responsible for processing the incoming http requests and calls corresponding services.]
3. Services/Actors responsible for theirs specific logic.
There should be services for:
- user management
- mail template management

TDD