---
description: Goes through a given react file(s) to clean up in the opinion given here.
argument-hint: [react file paths]
---

# Clean React Code Command

Given the files referenced by $ARGUMENTS, refactor and clean with the following rules:

- The main exported component should be at the top of the file.
- Subcomponents should be defined below the main component, and in the order
  they are used.
- If the top level component has a very large forehead (that is, a lot of logic
  and computation defined before the return and render of the markup),
  then extract related logic into custom hooks defined below all component
  definitions. If the hook is very large, consider moving it to a separate file.
- If a hook or piece of logic is generic, and you see that it is more of a utility,
  consider moving it to a utilities file. This is usually in the `lib` or `utils`
  folder in the same project.
- Clean up types. We don't want to use `any`, you can rather state to the user
  that you don't know the type here. Also try not to cast - unless it makes
  absolute sense. More about types later.

## Forms

We usually work with tanstack forms. Refactor and clean with the following rules:

- Ensure that the app form is used, because the project likely has a composition
  around tanstack forms.
- When default valuies are used, ensure that they are typed properly.
  This is done by moving the default values to a separate constant
  and inferring the type from the schema there:

  ```js
  const schema = z.object({
    name: z.string().min(2, "Name must be at least 2 characters"),
    age: z.number().min(0, "Age must be a positive number"),
  });
  ...

  const defaultValues: z.infer<typeof schema> = {
    name: "",
    age: 0,
  };

  const form = useAppForm({
    schema,
    defaultValues,
  });
  ```

## Convex

If the project uses Convex, refactor and clean with the following rules:

- Types from convex should be used wherever possible.
  This means you import Doc from convex with the right table name.
