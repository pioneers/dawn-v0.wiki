Dawn App is a Node.js application written using Express (for the server) and React (for the client). 
It is structured with the Flux architecture.

We use very few of Express's server side features - the server is mostly there to render and serve the client and to act as a middleman for the client and the runtime.

# Client

You can find the source of the client in `app/client/`.

`client.js` is the entrypoint from which the application loads. It tells React to bind to the markup sent by the server.

`routes.coffee` uses react-router to route the application. This means it load the React components that comprise the page.

The folders `actions/`, `components/`, `dispatcher/`, and `stores/` correspond to components in the Flux architecture. `constants/` and `utils/` contain constants and utility modules, respectively.