---
name: convex
description: Skill to write clean and maintainable convex code. Use when working with the convex/ directory.
---

# Convex

## Folder structure

When working with convex, you will usually be working in the `convex/` directory.
It will have a schema.ts file that defines the database schema, and each table
can have a corresponding backend file with the same name in a .ts where convex
queries and mutations are defined.

## Writing queries and mutations

- We can write wrapper queries for specific interactions and use cases. These
  queries can wrap general functions that do queries and mutations.
  Example:

  ```ts
    const filterTodosForPageX = query("filterTodos",
      args: {filter: string},
      handler: (ctx, args) => {
      return await getTodosByFilter(ctx, filter);
    });

    const getTodosByFilter = async (ctx: QueryContext, filter: string) => {
      // general shared function that does the query
    }
  ```

- Use the schema as the base for validators where you can:

  ```ts
    import schema from "./schema";
    import { v } from 'convex/values'

    const todoValidator = schema.tables.todos.validator;

    // pick what you need from the schema
    todoValidator.pick({title: true, completed: true});

    // Omit what you don't need
    todoValidator.omit({createdAt: true});

    // extend with custom fields, often used to include the 
    // system fields that the validator omits by default
    todoValidator.extend({
      id: v.id('todos'),
    });


  ```
  Do the same for inputs to mutations and queries.

## Rules

- When working on a convex server file for a model,
  top level exports should be on the top, and all helper
  functions should be defined below in the order they are used.

## Querying

### With tanstack start/router/query

- Use `useQuery`(from convex) in general to fetch data. But know that this is
  client side data fetching, which we don't mind. We will have to implement
  loading states and error states in the UI with this. This is great on a
  per component basis, if components are fetching their own data.
- There is no need for prop drilling, we can use the same query in multiple
  components. Convex will optimize/cache the data fetching.
- For top level pages that need data before rendering, where we don't want to
  show loading states, we can use `useSuspenseQuery(convexQuery(...,{}))` to
  fetch data before rendering.
