# Sample App
A sample Harvester app written in jQuery is available at [[https://github.com/songbird175/harvester-sampleapp]], or as a live demo [here](https://songbird175.github.io/harvester-sampleapp/controller.html).

Because all interactions between your app and the Harvester gateway happen over the REST API, you are welcome to write your app in any language or framework of your choice, and make requests either from client software or from a backend server.

# Authentication Flow
In order to authenticate to the gateway, all requests must contain an Authorization header conforming to the HTTP Basic Auth spec, with the username set to the public name of the specific Harvester you are messaging, and the password set to the most recently printed “harvester token” from that harvester. Experienced users will know how to obtain tokens; new users may need to be prompted to “press the button on the Harvester to obtain a token”.

# API
API documentation is available [here](Gateway-API).

# Common usages of URIs
Because the Harvester API allows displaying arbitrary URIs on the screen, several different use patterns are available in writing Harvester apps:

- Displaying static images, videos, or text by hosting them on the internet, then providing their URL to the Harvester API
- Displaying simple static or dynamically generated content without hosting it by encoding it as a [Data URI](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/Data_URIs)
- Displaying dynamically updating content through client-side AJAX running in the page loaded by the Harvester
- Running code on the Harvester to trigger future actions (such as printing) by sending the harvester name and token with your URI, and making future Harvester API requests from the client page itself

Each of these patterns can be useful in different contexts, and sophisticated apps will likely end up making use of Javascript running on the Harvester to enable high-performance dynamic content and trigger actions.
