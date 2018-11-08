# Todo 
#### Api
- [ ] notFoundController
- [ ] graphQl
- [ ] JWT auth

#### Webapp
- [ ] update event
- [ ] flow types

#### Global
- [ ] CI
- [ ] nginx


# Sources
#### backend
- https://hackernoon.com/setting-up-node-js-with-a-database-part-1-3f2461bdd77f
- https://steemit.com/graphql/@alien35/creating-a-scalable-api-using-node-graphql-mysql-and-knex
- https://github.com/robmclarty/knex-express-project-sample

#### frontend
- https://github.com/maprihoda/react-redux-crud

# Helpers
```sh
curl -X POST -H "Content-Type: application/json" -d '{"title":"new event"}' http://localhost:3003/api/events
```

# Workflow 
- create migration : $ knex migrate:make create_xxx_table
- create model & validation
- seed
- create routing
- create controller