As you may have seen, `sequelize-graphql` has a couple peer depencies.  
Here is a quick breakdown for the curious:

* [@sequelize-graphql/core](https://www.npmjs.com/package/@sequelize-graphql/core) is the main library (This is a scoped package as `sequelize-graphql` was already taken on npmjs).
* [sequelize](https://www.npmjs.com/package/sequelize) is one of the most known/robust Nodejs ORM.
* [graphql](https://www.npmjs.com/package/graphql) is a query language created by Facebook to build APIs. The library uses the code first approach.
* [dataloader](https://www.npmjs.com/package/dataloader) is a generic utility made by the GraphQL team to handle batching and caching.