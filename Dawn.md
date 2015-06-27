Dawn is a node.js application using express and React. It is structured with the Flux architecture.

Dawn uses very few of express's server side features - the server is mostly there to render and server the Dawn client and to act as a middleman for Dawn Client and Griff.

# Dawn Client

You can find the source of Dawn Client in `app/client/`.

`client.js` is the entrypoint from which the application loads. It tells React to bind to the markup sent by the server.

`routes.coffee` uses react-router to route the application. This means it load the React components that comprise the page.

The folders `actions/`, `components/`, `dispatcher/`, and `stores/` correspond to components in the Flux architecture. `constants/` and `utils/` contain constants and utility modules, respectively.