# GraphQL Conventions

... unless you know better one!

# Conventions

Following slightly modified conventions defined by the following references:

* https://atheros.ai/blog/graphql-best-practices-for-graphql-schema-design
* https://www.apollographql.com/docs/apollo-server/schema/schema
* https://docs.aws.amazon.com/appsync/latest/devguide/designing-your-schema.html#advanced-relations-and-pagination

### Example

```
# Types
type Planet {
    id: ID!
    createdAt: DateTime!
    updatedAt: DateTime
    name: String!
    description: String
    type: PlanetTypeEnum
}

# Queries
input ByIdInput  {
    id: ID!
}

type Query {
  planet(input: ByIdInput) {
    name, description, ...
  }
}

# Mutations
input CreatePlanetInput {
    name: String!
    galaxy: {
        id: ID!
    }
    description: String
}
type Mutation {
    createPlanet(input: CreatePlanetInput!): CreateMutationResponse!
}
```

## Naming Conventions

### General Naming

* Verbosity in naming is always preferred. No acronyms, abbreviations, etc.
* **Field names** should use `camelCase`. Many GraphQL clients are written in JavaScript, Java, Kotlin, or Swift, all of which recommend `camelCase` for variable names.
    * Field names should **NOT** include name of type, as that already defined by type
        * `type Planet { ..., type: PlanetTypeEnum }`** vs **`type Planet { ..., planetType: PlanetTypeEnum }`
* **Type names** should use `PascalCase`. This matches how classes are defined in the languages mentioned above.
* **Enum names** should use `PascalCase`.
* **Enum values** should use `ALL_CAPS`, because they are similar to constants.
* **Namespace: **Common types should have namespace to prevent future collision
    * `ReportMessage` **vs** `Message`

## General Conventions

* **Lists: **All lists should be [non-nullable for both list and items.](https://graphql.org/learn/schema/#lists-and-non-null) Unless have very good reason not to be, which is uncommon.
    * `fieldName: [item!]!` **vs **`fieldName: [item]`

## Queries

Follow [Query-driven schema design](https://www.apollographql.com/docs/apollo-server/schema/schema/#query-driven-schema-design)conventions, this allows optimal benefits from Graph and future scalability of schema

1. **Naming: **Queries use **nouns**, not verbs
    1. `post` **vs** `getPost`
    2. `posts` **vs** `listPosts`
2. **Single Context: **Queries should be **single context**, if more than 1 context you should create edge from inside parent context
    > If you have 2 nouns in your query name, that is indicator follow wrong convention
    1. `user { posts }` **vs **`userPosts`
3. **Input Object**: Use single input object types for **ALL** queries

```
# GOOD
query {
  post(input: { id: 123 }}) {...}
  
  user {
    name
    email
    manager {
        alias
        email
    }
  }
}

# BAD
query {
  post(id: 123) { ... }
  
  user {
    alias
    email
  }
  userManager {
     alias
     email
  }
}
```

## Mutations

Follow a combination of [designing mutations](https://www.apollographql.com/docs/apollo-server/schema/schema/#designing-mutations) and [designing graphql mutations](https://www.apollographql.com/blog/designing-graphql-mutations-e09de826ed97) guidelines.


1. **Naming.** Name your mutations verb first. Then the object, or “noun,” if applicable. Use camelCase.
    1. `createPost`, `updatePost`, etc
2. **Specificity. **Make mutations as *specific* as possible. Mutations should represent semantic actions that might be taken by the user whenever possible.
3. **Input object. **Use a single, required, unique, input object type as an argument for easier mutation execution on the client.
4. **Unique payload type. **Use a unique payload type for each mutation and add the mutation’s output as a field to that payload type.
5. **Nesting. **Use nesting to your advantage wherever it makes sense.

ALL mutations must have a **input** argument as first arguments. Additional arguments can be provided for things such as filtering, but they should also follow same single input type based convention.

> This is the key to preventing breaking changes in schema, avoid versioning, and make it more future proof



```
# GOOD
mutation {
  createPost(input: {
    title: "Hello"
    customer: {
      id: 4
      comment: "Was awesome"
    }
  }) { ... }
  updatePost(input: {
    id: 4
    customer: {
      comment: "More awesome than expected"
    }
  }) { ... }
}

# BAD
mutation {
    createPerson(title: "Hello", customerId: 4, customerComment: "Was awesome") {...}
    updatePost(id: 4, customerComment: "More awesome than expected")
}
```

### Why?

Imagine we add a new input field `description` to the `createPost` mutation. This would require refactoring all resolvers and client code in every reference. By enforcing single **input** argument, we only need to update the input type and client code that builds the input.

### Mutation Payload

Mutations [follow common response/payload structure](https://www.apollographql.com/docs/apollo-server/schema/schema/#structuring-mutation-responses) and include all modified entities in response.


```
interface MutationResponse {
  code: String!
  success: Boolean!
  message: String!
}

type UpdateUserEmailMutationResponse implements MutationResponse {
  code: String!
  success: Boolean!
  message: String!
  
  user: User #Specific to mutation
}
```

* `code` is a string that represents the status of the data transfer. Think of it like an HTTP status code.
* `success` is a boolean that indicates whether the mutation was successful. This allows a coarse check by the client to know if there were failures.
* `message` is a human-readable string that describes the result of the mutation. It is intended to be used in the UI of the product.
* `user` is added by the implementing type `UpdateUserEmailMutationResponse` to return the newly updated user to the client.

## Pagination

We following the general [AppSync pagination](https://docs.aws.amazon.com/appsync/latest/devguide/designing-your-schema.html#advanced-relations-and-pagination) recommended approach of tokenization, but with additional convention around defining the input to match above conventions.

```

# Common Pagination Entities

input PaginationInput {
    limit: Int
    nextToken: String
}

interface PaginationResponse {
    nextToken: String
}

# Pagination Example

type Todo {
    id: ID!
    name: String
    ...
}

type TodoConnection implements PaginationResponse {
    todos: [Todo]
}

type Query {
    todo(input: ByIdInput, pagination: PaginationInput): TodoConnection
}
```


