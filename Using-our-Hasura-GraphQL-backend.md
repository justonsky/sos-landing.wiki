# Summer of Shipping Showcase
[Hasura](https://hasura.io/) is a tool which automatically generates GraphQL APIs from a database. For this project, we've deployed the Hasura GraphQL engine connected to a PostgreSQL database on Heroku.

To make requests to our GraphQL API, you can make your requests to this endpoint: https://sos-showcase.herokuapp.com/v1/graphql

You will need to provide the following headers:
* `content-type` set to `application/json`
* `x-hasura-admin-secret` set to `<check your messages or ask if you don't know>`

Additionally, you can interact with our API via the Hasura console at the following link: https://sos-showcase.herokuapp.com/console/

The Hasura console has a great interface and provides a GraphiQL environment to explore and test requests with. You can access it with the same admin secret used to send requests with.

