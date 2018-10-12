Welcome to the ElytronAuthWebApp references wiki!

* https://developer.jboss.org/thread/242878

> The equivalent concept is an HttpHandler.  You then need to create a ServletExtension that adds your custom handler to the handler chain.  You then need to create a WEB-INF/classes/META-INF/services/io.undertow.servlet.ServletExtension file to your war so that WildFly/Undertow can load your custom extension during deployment.  There's a detailed example of this here:
http://undertow.io/documentation/servlet/using-non-blocking-handlers-with-servlet.html

* http://undertow.io/undertow-docs/undertow-docs-1.2.0/#servlet-extensions